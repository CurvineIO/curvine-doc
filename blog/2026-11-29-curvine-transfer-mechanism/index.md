---
title: "Curvine Transfer: how data moves between the cache and underlying storage"
description: "Curvine runs preload, read-path auto cache, and write-back through one Transfer service. It is embedded in the Master by default and can run standalone as several instances, with idempotent submits, lease-based scheduling, and a commit method chosen per target storage across S3, OSS, GCS, Azure Blob, COS, HDFS, and more."
authors: [david]
tags: [architecture]
image: ./cover.png
---

![Cover](./cover.png)

> The short version: every copy between the Curvine cache and underlying storage, whether preload, read-path auto cache, or write-back, now goes through one Transfer service. It runs inside the Master by default, so there is nothing extra to deploy. At larger scale it can run standalone, with several instances coordinating through leases in a shared database. Data never passes through the Transfer service itself, so adding Workers adds throughput.

<!-- truncate -->

Curvine is a distributed cache. Data ultimately lives in underlying storage such as object stores or HDFS (called UFS below), and Curvine keeps frequently used data closer to compute. A cache system moves data between itself and UFS all day. The common cases are:

- Loading a dataset into the cache before training starts (preload);
- Caching a UFS file in the background while an application reads it (auto cache);
- Writing data that landed in Curvine back to UFS (write-back).

These used to be implemented in different places. Preload was handled by a load-job engine inside the Master, and write-back took a separate path. As the number of use cases grew, retry, cancel, and progress queries were each implemented more than once, and their behavior drifted apart. So Curvine moved all of them into one service called Transfer. Today `cv load`, `cv export`, read-path auto cache, and the write-back triggered when the Master replays its metadata journal all go through Transfer.

This post walks through how Transfer is built and the trade-offs behind a few of its design choices.

## 1. Overall structure

![Curvine Transfer architecture](./01-architecture.png)

Transfer has three layers.

**Submitters.** The CLI, the Java SDK, client-side auto cache, and Master journal replay are all Transfer clients. Each describes "copy from here to there" as a `TransferCommand`, submits it, and then only polls for progress.

**Transfer service.** It splits one command into a set of runnable tasks and watches them until they finish. It has five parts:

- **TransferService**: handles submit, query, cancel, and retry requests;
- **Planner**: expands the source path into a file list and creates one Task per file;
- **Scheduler**: claims Jobs, dispatches Tasks to Workers, and handles timeouts and retries;
- **Store**: keeps the state of Jobs and Tasks;
- **Cluster metadata cache**: periodically pulls the mount table and the list of live Workers from the Master. Submit and scheduling read this local cache instead of asking the Master every time.

**Workers.** This is where data is actually read and written. A Worker receives a Task, reads from the source, writes to the target, and reports progress at regular intervals.

The Transfer service handles only metadata and scheduling. Data does not pass through it. Data goes from UFS through a Worker into Curvine block storage, or the other way for write-back. Whether a job moves 1 GB or 1 TB, the load on the Transfer service depends on the number of files and tasks, not on the amount of data.

## 2. How one job runs to completion

Take `cv load s3://bucket/dataset /dataset` as an example. A Job goes through these states in order.

**Submit (Pending).** Every request carries a `client_request_id`. If the caller doesn't set one, the client computes an MD5 of "kind + source path + target path + options" as the default. The Store deduplicates on (submitter, request id), so submitting the same request again returns the same Job. This matters for auto cache: if a hundred processes read the same file at once, only one cache task is created.

At submit time, Transfer also saves a snapshot of the current mount information into the Job record. If someone changes the mount configuration while the job is running, the running job keeps using the configuration it was submitted with.

**Planning.** After the Scheduler claims a Job, it hands the Job to the Planner. The Planner lists directories level by level from the source path and creates one Task per file.

For a load from UFS into Curvine, the Planner also lists the target directory and compares file by file. A file is skipped when the target copy is complete, the length matches, and the modification time on UFS hasn't changed. Loading the same directory a second time copies only what changed.

When listing UFS directories, at most 32 metadata requests run at once per UFS address (for example, per S3 bucket), so listing doesn't saturate the object store's list API. A single Job holds at most 100,000 files by default.

**Dispatching.** The Scheduler claims pending Tasks from the Store in batches of 1000, picks Workers round-robin, and sends up to 256 dispatches concurrently.

**Running.** Workers execute and report progress. The Scheduler keeps checking whether any Task has timed out, failed, or whether everything has finished.

**Finished.** A Job ends in one of four states:

- **Completed**: every file succeeded;
- **PartialSuccess**: some files failed, but the finished ones stay in the cache and are usable;
- **Failed**: no file succeeded;
- **Canceled**: canceled by the user.

Tasks have their own states: Pending, Running, Completed, Failed, Canceled, plus Stale, which means the Task hasn't reported in too long.

## 3. Scalability

### Two deployment modes, one codebase

By default, Transfer runs embedded in the Master process. There is no extra service to deploy. Transfer's RPC reuses the Master's port, and its logs go into `master.log`. Embedded mode uses the memory Store and keeps finished Jobs for 10 minutes.

When embedded, Transfer doesn't compete with the Master for threads. It has its own runtime, and the scheduling loop and metadata refresh run there instead of on the threads that serve Master requests. The scheduler starts only after the current Master is the leader and has caught up on the journal for its term. A newly elected leader that is still replaying the journal therefore never plans work against an incomplete namespace. On failover, the old scheduler stops completely before the new one starts, so only one scheduler is working at any moment.

When the task volume grows, or Job records need to be kept longer, switch to standalone mode:

```toml
[transfer]
mode = "standalone"
endpoints = ["transfer-01:9010", "transfer-02:9010"]
# Add the user name and password in standard PostgreSQL URI form
store_url = "postgresql://<pg-host>:5432/curvine_transfer?sslmode=require"
```

Standalone mode supports SQLite, MySQL, and PostgreSQL Stores, and keeps finished Jobs for 7 days by default. In both modes, the Planner, Scheduler, and TransferService are the same code. Only the Store implementation and the listening ports differ. Every Store implements the same `TransferStore` interface, so adding a new storage backend means implementing that interface.

### Multiple instances coordinate through leases

In standalone mode you can run several Transfer instances against one database. The instances don't talk to each other. They coordinate through leases in the database:

1. When an instance claims a Job, it writes itself as the owner, increments `lease_epoch`, and sets an expiry time, all in one transaction;
2. Every later change to a Job's or Task's state carries the `lease_epoch` the instance holds. If the value in the database doesn't match, another instance has taken over the Job, and the current instance stops working on it right away;
3. If an instance dies, its leases (120 seconds by default) expire, and another instance picks up the Job and continues.

### Workers scale out, with built-in backpressure

Execution capacity lives on the Workers, so adding Workers increases throughput. The Scheduler gets the live Worker list from the metadata cache, and a newly registered node is included in dispatch automatically.

Each Worker has two limits: the number of tasks running at once (`worker_max_concurrent_tasks`), and the total number of queued plus running tasks (`worker_max_queued_tasks`). When the queue is full, the Worker returns a retryable rejection and the Scheduler tries again later, so a backlog of tasks can't exhaust Worker memory.

Auto cache has a similar guard on the client side. When the client's queue of pending cache requests exceeds `client_pending_queue_size` (1024 by default), new cache requests are skipped and the foreground read keeps reading from UFS. When caching can't keep up, application reads don't slow down.

### Large files are copied in parallel parts

When loading a large file from UFS into Curvine, the Worker splits the file into block-aligned parts. Each part is copied by its own read/write stream in parallel and written to a temp file, which is renamed to the target once every part finishes. The number of parts is controlled by the mount properties `load_task.parallel_streams` and `load_task.min_bytes_per_stream`. A small file that fits in one block is not split.

### Pluggable task types

Recently merged code defines a task plugin interface, `JobPlugin`, and a registry, `JobRegistry`, on the Worker side. Each task type declares its kind, name, and resource class (network, remote, disk IO, or CPU), and parses its own task payload. Today Transfer supports two task kinds, Load and Export. New task types can be added to the Worker as plugins without changing the scheduling framework. The interface is in place; wiring it into scheduling and reporting is still in progress.

## 4. Compatibility across use cases

### Storage backends

Transfer reaches UFS through Curvine's unified file system layer. It currently supports:

- S3 and S3-compatible storage
- Alibaba Cloud OSS and OSS-HDFS
- Google Cloud Storage
- Azure Blob
- Tencent Cloud COS and COSN
- HDFS and WebHDFS
- Local files

Both source and target are URIs. `cv load s3://...` and `cv load hdfs://...` go through the same flow.

### Choosing the commit method by target storage

The hardest question when writing to a target is what happens if the write fails halfway. Transfer picks the commit method based on the target type.

**Curvine, or a UFS with atomic rename (such as HDFS).** Write a temp file first, then rename it to the final path. If the write fails midway, the file at the final path is untouched.

**Object stores (S3, OSS, GCS, Azure Blob, COS).** In these stores a rename is really a server-side copy of the whole object followed by a delete, which costs one more full copy. A single S3 CopyObject is also capped at 5 GiB, so files larger than that can't be committed by rename at all. For these targets Transfer writes directly to the final key, and the object becomes visible all at once when the multipart upload completes.

Skipping the rename means retries need another guarantee. Before uploading, Transfer writes extended attributes on the Curvine source file that record the job, run, task, and source and target paths. When journal replay retries the same write-back and finds that the target object was already written by this task, it reports completion right away. It doesn't upload again, and `overwrite=false` doesn't stall journal replay.

### Many kinds of submitters

- **CLI**: `cv load` and `cv export`; add `-w` to wait for completion;
- **Applications**: the Java SDK provides `submitLoadTransfer`, `submitExportTransfer`, `getTransferStatus`, `cancelTransfer`, and `retryTransfer`;
- **Read path**: on a mount with auto cache enabled, the client submits a Load task when it reads a UFS file, and caching finishes in the background;
- **Write path**: after data on an `fs_mode` mount is written into Curvine, the Master replays its metadata journal and submits an Export task through Transfer to write it back to UFS. The submitter identity on this path is fixed, and the request id stays the same after a Master restart, so no duplicate tasks are created.

Every Job records its submitter and tenant. `cv transfer list` can filter by tenant, and `cv transfer tenants` counts queued, running, succeeded, and failed jobs per tenant.

## 5. What happens when things go wrong

**A Worker dies or hangs.** A Task that hasn't reported for 60 seconds is marked Stale. The Scheduler first asks the Worker for the Task's actual state. If the Worker is temporarily unreachable, the Scheduler keeps the current attempt and doesn't redispatch yet. Once a retry is confirmed, the Task goes back to Pending and is dispatched again, up to 3 retries by default.

**Stale messages.** Every dispatch carries the Worker's session ID and the attempt number (attempt_id). A Worker gets a new session ID when it restarts, so tasks sent to the old session are rejected. A late report from an old attempt can't overwrite the progress of a newer one.

**Master failover.** In embedded mode, the new leader starts its own scheduler after catching up on the journal and continues the pending write-backs. Write-back tasks are driven by the journal, and the new leader resubmits them with the same request id, so nothing is written twice. The project's `ufs_replay_failover_test` starts 3 Masters, kills the leader, and checks exactly this. The embedded Store is in memory, so Job records on the old leader are not kept after failover. If Job records must remain queryable after failover, use standalone mode with a persistent Store.

**Cache evicted.** Auto cache uses a fixed request id, so submitting the same file again returns the earlier, already completed Job. If Transfer finds that the cache written by that Job is no longer valid (for example, the Worker holding it went offline), it reruns the Job once. Reruns have a cooldown, so the same file isn't triggered over and over.

## 6. Common commands

```bash
# On a mounted directory, load UFS data into Curvine and wait for completion
cv load s3://bucket/dataset /dataset -w

# Write data in Curvine back to the mounted UFS
cv export /dataset/output -w

# Inspect, follow, cancel, rerun
cv transfer list
cv transfer status <job_id>
cv transfer tasks <job_id>
cv transfer cancel <job_id>
cv transfer retry <job_id>

# Per-tenant statistics
cv transfer tenants
```

## 7. Closing

Transfer puts every data copy in Curvine through one flow: one state machine, one set of retry rules, one query interface. A small cluster uses embedded mode with no added operational cost. As scale grows, a few lines of configuration switch it to standalone mode, with several instances sharing one database. Next, the task plugin interface will be wired into scheduling and reporting, and more task types will plug into the same framework.

Curvine is open source. Try it and get involved: https://github.com/CurvineIO/curvine

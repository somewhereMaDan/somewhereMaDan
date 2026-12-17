# What happens between submission and execution?

[Profile](https://github.com/somewhereMaDan) · [spring-RCE](https://github.com/somewhereMaDan/spring-RCE) · [Runs API](https://github.com/somewhereMaDan/spring-RCE#runs-api)

A client submits a program and gets a job ID. It can disconnect, come back for the result, or request cancellation. The gateway and workers share state in Redis, so the HTTP connection can close before the program starts.

![Spring Boot queues submissions in Redis Streams. Six worker threads per worker service execute them in Docker.](execution.svg)

## Where did the time go?

Starting a fresh container gives each program a clean starting point. For short programs, startup can also take a significant share of the run. I tried keeping a C++ container ready for each worker thread. Python and Java still start fresh.

In the [comparison I recorded](https://github.com/somewhereMaDan/spring-RCE/commit/0fa888f499c0a1d21c93d08240fd8df05ee3be1e) at **five C++ jobs per second**, p95 latency went from **9 s to 2.5 s**. That’s about 72% lower for this workload. The [k6 script](https://github.com/somewhereMaDan/spring-RCE/blob/0fa888f499c0a1d21c93d08240fd8df05ee3be1e/k6/rate.js) submits at a fixed rate and records both the time the client waits and the execution time the worker reports.

My commit records the p95 comparison but doesn’t include raw results or specify which latency series it came from. The current [per-IP submission limit](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/nginx/nginx.conf#L17-L45) came later. Running the same load from one IP through today’s gateway can produce throttled requests, so those counts matter when comparing results.

## What can survive between runs?

Files and background processes can outlive the program that created them. I handle them separately.

- **Files.** Before compiling, the [C++ runner](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java#L88-L114) clears the temporary directories. I keep the bind-mounted directory itself in place because replacing it would leave Docker pointing to the old directory. The [reuse test](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/test-pool.sh#L67-L91) writes uniquely named files over 40 jobs and checks the directory counts.
- **Processes.** The worker [checks for extra processes](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/pool/WarmPool.java#L170-L176) after a run. It [replaces the container](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java#L299-L316) if the check fails, the run times out, or the user cancels. The check covers one specific failure mode. It does not establish complete isolation.

## What if a program never stops printing?

A child process can block if its output pipe fills up. I start [separate readers](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java#L269-L286) for standard output and standard error before waiting for the process to exit. Each reader keeps draining its pipe after it reaches the storage cap. The [buffer](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java#L373-L413) discards extra bytes and marks the output as truncated. That keeps the captured output bounded while letting the program finish.

## What if a worker disappears?

A worker can finish a job and die before acknowledging it. Another worker can [claim the pending entry](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/WorkerService.java#L199-L265) after 30 seconds of inactivity. That choice allows a job to run twice. It’s why I treat the queue as **at-least-once delivery** and cap retries for repeatedly abandoned jobs.

A planned shutdown is different. I [stop taking work and give all six threads a shared deadline](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/WorkerService.java#L273-L310) to finish. If each thread got its own 13-second wait, six blocked threads could stretch the join phase to 78 seconds. A single deadline keeps that budget at 13 seconds across the pool.

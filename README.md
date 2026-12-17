# Madan Mohan Kumar

I’m a backend engineer in Bengaluru. I build services with **Java and Spring Boot**. I’m especially interested in how they handle full queues, stalled workers, and cancelled jobs.

## [spring-RCE](https://github.com/somewhereMaDan/spring-RCE) · Code execution engine

I built an API that runs Python, Java, and C++ in Docker. Each submission gets a job ID so the client can check the result or request cancellation without holding a connection open.

[![A Spring Boot API queues jobs in Redis Streams. Six worker threads per service run them in Docker.](execution.svg)](https://github.com/somewhereMaDan/spring-RCE#architecture)

Python and Java start in fresh containers. For C++, I keep one container ready per worker thread to skip startup on each run. The worker replaces it after a timeout or cancellation.

[Worker code](https://github.com/somewhereMaDan/spring-RCE/blob/master/src/main/java/com/dev_madan/rce/service/WorkerService.java) · [Container lifecycle](https://github.com/somewhereMaDan/spring-RCE/blob/master/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java) · [k6 load test](https://github.com/somewhereMaDan/spring-RCE/blob/master/k6/rate.js) · [Run locally](https://github.com/somewhereMaDan/spring-RCE#run-locally)

## Other projects

- **[patient-care-mesh](https://github.com/somewhereMaDan/patient-care-mesh)** · Patient registration calls billing over gRPC and publishes a Kafka event for analytics.
- **[RAG_FastAPI](https://github.com/somewhereMaDan/RAG_FastAPI)** · A FastAPI app answers gardening questions using PDF passages retrieved from ChromaDB. It asks the model to cite each source.
- **[HangSquare](https://github.com/somewhereMaDan/HangSquare)** · A social app with real-time messaging and online presence built with Node.js and Socket.IO.

[LinkedIn](https://www.linkedin.com/in/madanmohankumar) · [LeetCode](https://leetcode.com/u/somewhereMaDan/)

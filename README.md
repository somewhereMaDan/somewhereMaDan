# Madan Mohan Kumar

I’m a backend engineer in Bengaluru. I build concurrent services in **Java and Spring Boot**. My favorite problems involve queues, process isolation, and finding out where the time goes under load.

## [spring-RCE](https://github.com/somewhereMaDan/spring-RCE) · Code execution engine

I built a service that runs Python, Java, and C++ in Docker. For C++, I keep one container ready per worker thread. In [my load test](https://github.com/somewhereMaDan/spring-RCE/commit/0fa888f499c0a1d21c93d08240fd8df05ee3be1e) at five jobs per second, that brought **p95 latency down from 9 s to 2.5 s** for 300 req/m.

[![C++ load test at 5 submissions per second. Fresh containers took 9 seconds at p95 and the warm pool took 2.5 seconds, about 72% lower.](latency.svg)](https://github.com/somewhereMaDan/spring-RCE/commit/0fa888f499c0a1d21c93d08240fd8df05ee3be1e)

**Can one submission see another’s files?** To check what survived container reuse, I wrote a [40-job test](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/test-pool.sh#L67-L91) that leaves unique files behind and looks for them on later runs.

- **Java concurrency** · I [drain stdout and stderr concurrently](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/DockerExecutorService.java#L373-L413) to prevent a full pipe from stalling execution. I keep up to 64 KiB per stream.
- **Failure recovery** · Workers [reclaim abandoned jobs](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/service/WorkerService.java#L199-L265) through **Redis Streams** and move them to a dead-letter stream after three unsuccessful deliveries.
- **Backpressure** · [Nginx](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/nginx/nginx.conf#L17-L45) limits submissions separately from status checks. A full queue triggers [HTTP 429 with a retry interval](https://github.com/somewhereMaDan/spring-RCE/blob/626b167579e4204b571ff156f4af8026c87c3556/src/main/java/com/dev_madan/rce/controller/ExecutionController.java#L34-L47).

[Read the engineering notes](https://github.com/somewhereMaDan/somewhereMaDan/blob/main/spring-RCE.md) · [Explore the k6 test](https://github.com/somewhereMaDan/spring-RCE/blob/0fa888f499c0a1d21c93d08240fd8df05ee3be1e/k6/rate.js) · [Run locally](https://github.com/somewhereMaDan/spring-RCE#run-locally)

## Beyond the execution engine

| Skill | Where I used it |
| --- | --- |
| **Microservices** | [Patient registration](https://github.com/somewhereMaDan/patient-care-mesh/blob/3eefe753aa960a6f26e5d9ea3796c6aedc53eb11/patient-service/src/main/java/com/pm/patientservice/service/PatientService.java#L42-L70) waits for billing over **gRPC** and publishes a **Kafka** event so analytics can run independently. |
| **Infrastructure** | [AWS CDK in Java](https://github.com/somewhereMaDan/patient-care-mesh/blob/3eefe753aa960a6f26e5d9ea3796c6aedc53eb11/LocalStack/src/main/java/com/pm/stack/LocalStack.java#L49-L102) defines a VPC, Fargate services, and PostgreSQL databases for **LocalStack**. |
| **SQL & APIs** | [One SQL query](https://github.com/somewhereMaDan/spring-testPlatform/blob/69511c5a1201ceed01ba8b2962bcd188284f5887/src/main/java/com/example/testplatform/Repository/TestRepository.java#L34-L52) fetches all questions and options for a test. [Spring Data JPA projections](https://github.com/somewhereMaDan/spring-testPlatform/blob/69511c5a1201ceed01ba8b2962bcd188284f5887/src/main/java/com/example/testplatform/service/UserService.java#L53-L109) feed a nested response for the [React client](https://github.com/somewhereMaDan/testPlatform-frontend). |
| **Python & AI** | In my [FastAPI project](https://github.com/somewhereMaDan/RAG_FastAPI), a [LangGraph workflow](https://github.com/somewhereMaDan/RAG_FastAPI/blob/0839a9b8679f8b1b6ef8397d7bc849a833c3d2a1/rag_agent.py#L28-L112) grades passages from **ChromaDB** and declines to answer when they’re irrelevant. |
| **Real-time messaging** | [HangSquare](https://github.com/somewhereMaDan/HangSquare/blob/8445126141601fd2a34649e3461e41e55657c3fa/server/controller/message.js#L24-L63) saves messages to **MongoDB** and uses **Node.js** and **Socket.IO** to deliver them to connected recipients. |

[LinkedIn](https://www.linkedin.com/in/madanmohankumar) · [LeetCode](https://leetcode.com/u/somewhereMaDan/) · [Algorithms in Java and C++](https://github.com/somewhereMaDan/leetCode-GFG)

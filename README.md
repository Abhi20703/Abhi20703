# Abhishek Swami

**Backend & Distributed Systems Developer | Go · Java · Python**
M.Sc. Computer Science · Pune, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat)](https://www.linkedin.com/in/abhishek-swami-573910357/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white)](mailto:abhishek.swami027@gmail.com)

## About Me

I build scalable, fault-tolerant systems and test how they behave when things go wrong. My work includes a Raft-replicated key-value store, an event-driven video streaming platform, and a load balancer written from scratch. I also have a background in data analysis and machine learning.

## Featured Projects

### [Raft Replicated Key-Value Store](https://github.com/Abhi20703/raft-kv-go)
A strongly consistent, replicated key-value store in Go with exactly-once client semantics, following Eli Bendersky's Raft series.
- Linearizability checked with Porcupine under random crashes, restarts and network partitions
- 20 consecutive fault-injection runs passed under the Go race detector

`Go` `Raft` `Distributed Systems`

### [StreamBox: Video Streaming Platform](https://github.com/Abhi20703/Video-Streaming-Platform)
An event-driven platform of four Spring Boot microservices connected through Apache Kafka.
- Automated FFmpeg transcoding to four HLS renditions (360p to 1080p) with adaptive bitrate playback
- Private S3 storage, signed URLs and Redis-cached playlist metadata

`Java` `Spring Boot` `Kafka` `MySQL` `Redis` `AWS S3` `Docker`

### [Go Load Balancer](https://github.com/Abhi20703/go-load-balancer)
A pluggable HTTP load balancer built using only the Go standard library.
- Five balancing strategies, including consistent hashing, with health checks and circuit breakers
- With one slow (300 ms) backend, least-connections reached about 15x the throughput of round-robin

`Go` `Concurrency` `Networking`

### [Secure Service Platform](https://github.com/Abhi20703/secure-service-platform)
An OAuth 2.0 / OpenID Connect platform using Keycloak, Spring Boot and React.
- JWT validation, role-based access control and mutual TLS between services
- 401/403 behavior verified by 14 security tests in GitHub Actions CI

`Java 21` `Spring Security` `Keycloak` `React`

## Tech Stack

| Area | Technologies |
|---|---|
| Languages | Go, Java, Python, SQL |
| Backend | Spring Boot, REST APIs, Microservices, FastAPI, React |
| Data & Messaging | MySQL, Redis, Apache Kafka, AWS S3 |
| Analytics & ML | Power BI, Exploratory Data Analysis, Feature Selection, Random Forest |
| Security | OAuth 2.0, OpenID Connect, JWT, PKCE, RBAC, mTLS, Keycloak |
| Tools | Git, Docker, Docker Compose, GitHub Actions, Maven, JUnit 5 |

## Experience

**AML Intern, Infosys Springboard** (Remote, Aug 2026 – Oct 2026)
- Built a Random Forest malware detection model on EMBER 2018 (93.5% binary accuracy)
- Developed a two-stage detection and family classification pipeline (94.25% family accuracy)
- Integrated the models with a FastAPI service as part of an agile team

## Certifications

- Oracle Cloud Infrastructure Certified Foundations Associate
- Oracle Cloud Infrastructure Certified AI Foundations Associate
- AWS AI Programmer
- AWS AI Practitioner Challenge (Udacity Nanodegree)
- AWS SimuLearn: Cloud Practitioner

## Currently Learning

Advanced SQL optimization · Statistical modeling · Machine learning

---

Open to software engineering opportunities. Feel free to explore my repositories or get in touch.

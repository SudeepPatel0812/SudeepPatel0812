<h1 align="center">Hi, I'm Sudeep 👋</h1>
 
<p align="center">
  <b>Backend engineer</b> · Event-driven systems · Kafka · Go · AWS<br/>
  📍 Pune, India
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Open_to-Remote_Backend_%26_Platform_Roles-2ea44f?style=for-the-badge" alt="Open to remote backend and platform roles"/>
  <img src="https://img.shields.io/badge/AWS_Certified-Solutions_Architect_Associate-FF9900?style=for-the-badge" alt="AWS Certified Solutions Architect Associate"/>
</p>
 
<p align="center">
  <a href="https://www.linkedin.com/in/sudeep-patel-8591aa181">
    <img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" height="40"/>
  </a>
</p>
 
---
 
### 🧑‍💻 About me
 
About five years of building event-driven systems: change data capture, Kafka pipelines, and the services around them. I like the unglamorous parts: retries, idempotency, and knowing quickly when something breaks.
 
🔭 Open to **remote backend and platform engineering roles** from February 2027.
 
---
 
### 🏗️ What I've built at work
 
- 🔄 **Change data capture into Kafka.** LSN-based CDC across 15–20 MSSQL tables, published to Kafka (Amazon MSK), with a consumer service I designed that routes, canonicalizes, and delivers 14+ event types to the company's central data hub.
- 🔐 **Auth0 → FusionAuth migration.** Primary engineer moving ~15,000 users: OAuth 2.0 / OpenID Connect hosted login and role-based access control.
- 💳 **Payment events into a data lake.** A Go + AWS SQS pipeline delivering ~100K events a day into S3, queried by the data team with Athena.
- 🚨 **Production on-call.** Incident triage with PagerDuty and Datadog, including a P0 global login outage.
 
---
 
### 🚀 Projects
 
| Project | What it does | Stack |
|---|---|---|
| 📬 [**webhook**](https://github.com/SudeepPatel0812/webhook) | Webhook delivery service. Transactional outbox into Kafka, idempotent fan-out, fair claiming with `FOR UPDATE SKIP LOCKED`, retries with exponential backoff and jitter, dead-letter queue, per-endpoint circuit breaker, and Prometheus/Grafana metrics. Burst-tested at 50k events. | Go · PostgreSQL · Kafka |
| 🤖 [**inference-gateway**](https://github.com/SudeepPatel0812/inference-gateway) | *(in progress)* A Go serving layer in front of local open-source LLMs: token streaming over Server-Sent Events with client-disconnect cancellation, built toward admission control, routing, and RAG. | Go · Ollama |
| 🎥 [**RAG**](https://github.com/SudeepPatel0812/RAG) | Ask questions about a YouTube video and get answers that cite the timestamp they came from. Time-window chunking, Pinecone, nomic-embed-text, LangChain, and a local model via Ollama. | Python · LangChain |
 
---
 
### 🛠️ Tech stack
 
<p align="left">
  <img src="https://skillicons.dev/icons?i=go,py,postgres,kafka,aws,kubernetes,docker,redis,mongodb,grafana,prometheus,php,git,linux&perline=7" alt="Go, Python, PostgreSQL, Kafka, AWS, Kubernetes, Docker, Redis, MongoDB, Grafana, Prometheus, PHP, Git, Linux"/>
</p>
 
```
Languages     Go · Python · SQL · PHP
Streaming     Apache Kafka (MSK) · AWS SQS · Kinesis Firehose
Data          PostgreSQL · MSSQL · MongoDB · Redis · pgvector
Cloud & ops   AWS · Kubernetes (EKS) · Helm · Docker · Prometheus · Grafana · Datadog
```
 

# Hi, I'm Bigya Tuladhar 👋

**Senior Full-Stack & Cloud Engineer — I build production AI and real-time systems for live enterprise events.**

8+ years architecting systems end to end. Currently at [Nova Dynamic Media](https://novaweb.live), where I own the AI platform and real-time infrastructure behind 50+ large-scale live productions.

[Portfolio](https://bigya.com.np) · [LinkedIn](https://linkedin.com/in/bigya-tuladhar) · bigyatuladhar07@gmail.com · 📍 Kathmandu, Nepal

---

## 🔨 Proof of work

**[serverless-orchestration-blueprint](https://github.com/HazeBigya/serverless-orchestration-blueprint)** — a production-grade, deployable reference for long-running, parallel, pollable job orchestration on AWS (Step Functions, Lambda, S3, DynamoDB). Extracted from the real event-streaming platform I run in production. Typed, tested, and solves the problems that actually bite: the 256KB state limit (S3 workspace-pointer pattern), API Gateway's 29s timeout (async trigger + poll), and bounded parallel fan-out with backpressure.

*Most of my work runs in private client codebases — this repo is the pattern I extracted to show how I build.*

---

## 🚀 What I've shipped

**🤖 Production GenAI on AWS Bedrock** — RAG platform with a vector knowledge base (S3 Vectors + Titan embeddings, hierarchical chunking) powering a live moderator copilot that answers audience questions grounded in real event content. Plus an agentic workflow: one LLM generates Athena/DynamoDB queries, a validator LLM drives a refine-retry loop, a reasoning model produces insights — guarded by read-only IAM and tenant-scoped filters.

**⚡ Reliability under real load** — When Bedrock throttling stalled the live copilot mid-event, I built cross-region inference failover with exponential backoff that pooled two regions' quotas — cutting throttling failures ~68% at peak. Systems that run live in front of thousands get no second chance.

**🎥 Real-time at scale** — Migrated live Q&A, polls, and presenter tools off AWS IoT Core onto AppSync + GraphQL subscriptions + DynamoDB across 50+ productions. Sub-second latency streaming via Amazon IVS over WebRTC, live transcription/translation, and HLS transcoding for 1,000+ videos via MediaConvert.

**💰 Cloud cost & infra** — Shifted the platform to serverless IaC (AWS CDK, Serverless Framework), migrated CI/CD from Jenkins to CodeBuild with multi-account cross-region deployments — cutting AWS spend ~40%.

---

## 🛠️ Stack

**AI:** AWS Bedrock · RAG · agentic workflows · vector DBs · embeddings · LLM integration (Claude, Amazon Nova)
**Languages:** TypeScript · Node.js · Python · PHP
**AWS:** Lambda · AppSync · Step Functions · DynamoDB · Kinesis · Glue/Athena · S3 · IVS · MediaConvert · KMS · CDK
**Frontend:** React · Next.js · Vue.js · Tailwind
**Data & DevOps:** PostgreSQL · Redis/Valkey · MongoDB · Docker · CodeBuild · CI/CD

---

💬 Open to senior Full-Stack / Cloud / AI roles — remote.

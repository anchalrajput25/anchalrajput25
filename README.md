<div align="center">

<img src="assets/header.svg" width="100%" alt="Anchal Singh Parihar, AI Engineer, building AI that knows when it is wrong."/>

<a href="https://www.linkedin.com/in/aanchalaug25/"><img src="https://img.shields.io/badge/LinkedIn-aanchalaug25-0b0f17?style=for-the-badge&logo=linkedin&logoColor=5eead4&labelColor=0b0f17" alt="LinkedIn"/></a>
<a href="mailto:aanchalaug25@gmail.com"><img src="https://img.shields.io/badge/Email-aanchalaug25@gmail.com-0b0f17?style=for-the-badge&logo=gmail&logoColor=fbbf24&labelColor=0b0f17" alt="Email"/></a>

</div>

## 👋 Who am I

> **Most AI demos end the moment the model answers. That's where my work begins.**

I'm **Anchal Singh Parihar**, an AI engineer who builds LLM systems end to end and makes them prove they work: an incident-response agent that checks its fix against live metrics and **undoes it if recovery fails**, a text-to-SQL analyst that **declines what it can't answer**, and research on whether a model's hidden states show **when a tool call actually helped**.

- 🛠️ **End to end:** I scope, build and ship AI products: LangGraph agents with tool calling, hybrid retrieval (BM25 + embeddings), FastAPI and PostgreSQL backends and Next.js frontends, packaged with Docker and Helm, deployed with Argo CD and tested in CI
- 🛡️ **Reliability built in:** read-only SQL gates, approval policies, evidence-cited LLM outputs, and benchmarks reported with sample sizes and confidence intervals
- 🔭 **Building now:** Rootvanta, an incident-response agent that investigates alerts across metrics, logs and traces, proposes a guarded fix and verifies the recovery
- 🎯 **Open to:** AI Engineer · GenAI Engineer · LLM Engineer · Backend Developer · Forward Deployed Engineer (FDE), internship or full-time
- 🎓 **Education:** B.Tech in Computer Science and Engineering, SRM University, Sonipat, Haryana · Class of 2027

## 🚀 Featured projects

<a href="https://insight-x-pied.vercel.app"><img src="assets/card-insightx.svg" width="100%" alt="InsightX: natural-language to SQL with hybrid table retrieval, an AST-based read-only safety gate and a trust score. 92.6% execution accuracy, 25 of 27, on a 108-table warehouse benchmark. Live demo."/></a>

**Problem:** text-to-SQL is risky when the model can pick the wrong table, write to the database or answer with numbers it made up.<br>
**Evidence:** execution accuracy 92.6% (25/27, 95% CI 76.6–97.9) on a 108-table warehouse and 75.5% on the Olist dataset · all destructive requests blocked (2/2 and 4/4) · all unanswerable questions declined (3/3 and 4/4) · 350 test functions.<br>
**Limits:** small golden sets with one run per model on free tiers. Weak on nested queries, ratios and `HAVING` on Olist. p95 latency 27–74 s.<br>
[Code](https://github.com/anchalrajput25/InsightX) · [Live demo](https://insight-x-pied.vercel.app) · [Benchmarks](https://github.com/anchalrajput25/InsightX#evaluation--benchmarks) · [Architecture](https://github.com/anchalrajput25/InsightX#system-architecture)

<a href="https://github.com/anchalrajput25/tool-utility-reliability"><img src="assets/card-research.svg" width="100%" alt="Research: do LLM hidden states show when a web-search tool call helped? Follow-up to Wu et al. 2026 on Llama-3.2-3B. Probe AUROC rose from 0.60 to 0.75 after the search result, n = 229."/></a>

**Question:** can a model's hidden states tell whether a web search actually helped it answer?<br>
**Evidence:** probe AUROC 0.60 before vs 0.75 after the search result (paired difference +0.15, 95% CI 0.06–0.24, n = 229). In 19% of forced searches (60/314) the model used a wrong argument name, so the tool returned an error.<br>
**Limits:** one model, one task and one search engine. An LLM judge was checked against a second model, not humans. Live search results drift over time.<br>
[Code](https://github.com/anchalrajput25/tool-utility-reliability) · [Report (PDF)](https://github.com/anchalrajput25/tool-utility-reliability/blob/main/report/Report_ToolUtility.pdf) · [Results](https://github.com/anchalrajput25/tool-utility-reliability/tree/main/results)

## 🏆 Achievements

<img src="assets/card-sih.svg" width="100%" alt="Smart India Hackathon 2025 finalist: Disaster Response Drone System (SIH25047). Role: AI/ML Engineer on YOLO-based perception, NavIC/GPS positioning, telemetry monitoring and a master-worker multi-drone architecture."/>

**Problem statement (SIH25047):** a drone-based system to deliver medical supplies and communication devices to remote or disaster-hit areas, such as floods or earthquakes. Theme: Robotics and Drones / Disaster Management.<br>
**Key requirements:** payload of at least 5 kg; AI for real-time navigation and obstacle avoidance; a companion mobile app for disaster teams to coordinate deliveries, track live status and watch video feeds; automated or semi-autonomous missions (ArduPilot, Mission Planner or QGroundControl) with manual override.<br>
**My role:** AI/ML Engineer. I worked on AI-driven perception, drone coordination and real-time operational intelligence for an offline-capable disaster-response system: YOLO-based object detection, NavIC/GPS positioning and telemetry-driven monitoring within a master–worker multi-drone architecture for coordinated mission dispatch.

## 🛠️ Tech stack

<img src="assets/tech-stack.svg" width="100%" alt="Technical skills. Programming and data: Python, SQL, NumPy, Pandas. Machine learning: Scikit-learn, EDA, model evaluation. Deep learning: ANN, CNN, RNN, LSTM, Transformers, PyTorch. Generative AI: LLMs, prompt engineering, Hugging Face, LLM API integration. RAG and retrieval: advanced RAG, hybrid search, reranking, embeddings, vector databases. AI frameworks: LangChain, LangGraph, AI agents, MCP. Backend and databases: FastAPI, REST APIs, PostgreSQL, SQLAlchemy, Chroma, Pinecone. LLM evaluation and reliability: LLM evaluation, guardrails, Langfuse. Tools and deployment: Git, GitHub, Docker, Streamlit."/>

## 🧭 How I build reliable AI systems

<img src="assets/principles.svg" width="100%" alt="How I build reliable AI systems. 01 Data and context engineering: data validation and preprocessing; retrieval, reranking and context relevance; grounding responses in reliable evidence. 02 Model and workflow orchestration: model selection and tool-calling workflows; structured outputs and schema validation; retries, fallbacks and state management. 03 Evaluation and failure analysis: golden datasets and task-level success metrics; LLM-as-a-judge with human validation; regression testing and systematic failure analysis. 04 Reliability, safety and control: prompt-injection defense and access boundaries; risk-based tool execution and permissioning; abstention, human approval and failure recovery. 05 Performance and cost engineering: latency and token-cost optimization; caching, batching and concurrency; load testing and quality-cost trade-offs. 06 Production observability and improvement: tracing across model, retrieval and tool calls; quality, latency and error monitoring; incident analysis and evaluation-set updates. Continuous improvement: production signals, failure analysis, regression evaluations, targeted fixes, re-validation."/>

## 🤝 Let's connect

I build AI systems that know when to act, when to verify, and when not to trust their own answers.

Building reliable AI products or exploring AI engineering opportunities? Let’s connect.

<a href="https://www.linkedin.com/in/aanchalaug25/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0b0f17?style=for-the-badge&logo=linkedin&logoColor=5eead4" alt="Connect on LinkedIn"/></a>
<a href="mailto:aanchalaug25@gmail.com"><img src="https://img.shields.io/badge/Send_an_email-0b0f17?style=for-the-badge&logo=gmail&logoColor=fbbf24" alt="Send an email"/></a>

# SentinelFlow Engine v2

An institutional-grade, autonomous cognitive risk and orchestration platform. 

## 🏗️ Architecture Overview
SentinelFlow is built to handle commercial credit and B2B underwriting triage through a structured 4-Layer pipeline (Financial Fundamentals, DSC, Compliance, and Fraud Defense). 

It features:
- **Cognitive Dual-Track Architecture (CDTA):** Blends fast intuitive processing with slow analytical reasoning.
- **Resilient Signal Execution:** Uses parallel DAG execution, bounded ring-buffer queuing, and circuit breakers.
- **Regulatory Governance:** OSFI E-23 compliant with deterministic financial guardrails.

## ⚙️ Tech Stack
- **Core:** Python, TypeScript
- **Infrastructure:** Docker, MCP (Model Context Protocol)
- **Data & AI:** LLM Orchestration, Vector Databases, SHA-256 audit trails

## 🚀 Getting Started
1. Clone the repository: `git clone https://github.com/JamesAB80/sentinelflow-engine-v2.git`
2. Navigate to the directory: `cd sentinel-engine-v2`
3. Start the local environment using Docker: `docker-compose up --build`
4. Access the dashboard at `http://localhost:3000`

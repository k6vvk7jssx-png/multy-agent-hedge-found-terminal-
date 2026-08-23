# Autonomous Multi-Agent Financial Due Diligence Terminal

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent-orange.svg)](https://crewai.com)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector--Vault-green.svg)](https://trychroma.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An institutional-grade, multi-agent financial intelligence terminal that automates due diligence, quantitative scraping, and fundamental equity research using autonomous LLM agents.

---

## 🤖 The 6-Sensor Agentic Pipeline

```
  Ticker / Equity
         │
         ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        DATA SENSING LAYER                              │
│                                                                        │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────┐  │
│  │  Quant Sensor  │  │  Legal Sensor  │  │     Quarterly Sensor     │  │
│  │ (Yahoo Finance)│  │  (SEC EDGAR)   │  │   (Financial Statements) │  │
│  └────────────────┘  └────────────────┘  └──────────────────────────┘  │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────────────────┐  │
│  │ Insider Sensor │  │ Alt-Data Sensor│  │    FreeSearch Bridge     │  │
│  │ (Form 4 Filings│  │  (Google News) │  │   (Zero-Cost MCP Web)    │  │
│  └────────────────┘  └────────────────┘  └──────────────────────────┘  │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   SUPERMEMORY VECTOR VAULT (ChromaDB)                  │
│       Local Embeddings (all-MiniLM-L6-v2) • Persistent Time Series     │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                     CREWAI ORCHESTRATION LAYER                         │
│   • Fundamental Equity Analyst       • Forensic Financial Auditor      │
│   • Quantitative Risk Manager        • Chief Investment Officer (CIO)  │
│                                                                        │
│               ➜ FINAL INSTITUTIONAL DUE DILIGENCE REPORT               │
└────────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Key Features

* **Multi-Sensor Data Collection:** Real-time metrics extraction from Yahoo Finance, SEC EDGAR regulatory filings, insider trading data, and news feeds.
* **SuperMemory Vector Store:** Persistent ChromaDB storage using local embeddings (`all-MiniLM-L6-v2`) for private, zero-API-cost retrieval.
* **Zero-Cost Web Search Bridge:** Replicates the Brave Search MCP interface using structured Google News RSS parsing.
* **Dynamic LLM Resolver:** Seamlessly switches between DeepSeek-V3/R1, OpenAI GPT-4o, and Anthropic Claude 3.5 Sonnet.

---

## 🛠️ Tech Stack

* **Language:** Python 3.10+
* **Agent Framework:** CrewAI
* **Vector Database:** ChromaDB
* **Data Sources:** `yfinance`, `beautifulsoup4`, SEC EDGAR API
* **Supported LLMs:** DeepSeek, OpenAI, Anthropic, Ollama

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/k6vvk7jssx-png/multy-agent-hedge-found-terminal-.git
cd multy-agent-hedge-found-terminal-

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env

# Run terminal analysis
python app.py
```

---

## 📄 License
Distributed under the MIT License.

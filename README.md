![Awesome Enterprise AI Data Agents Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-AI-Data-Agents/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-AI-Data-Agents/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-AI-Data-Agents?style=flat-square&color=gold" alt="Repo Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Foloow" /></a>
</p>

# 🚀 Awesome Enterprise AI Data Agents

> **The Definitive Curated Directory of Enterprise AI Data Agents, Autonomous BI Analysts, Multi-Agent Orchestration Frameworks, Enterprise RAG Platforms, and Text-to-SQL Systems.**  
> *Last updated: December 2026*

This repository tracks leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise AI Data Agents**. These systems empower organizations to build, deploy, and govern autonomous AI agents that query enterprise data warehouses via natural language (Text-to-SQL/Python), orchestrate multi-step tool-calling workflows across Slack/CRM/ERP systems, synthesize internal knowledge bases with strict RBAC permissions, and automate complex customer and employee operations.

**🔍 Key Categories Covered:**
- 🤖 **Autonomous Data & BI Agents** (Databricks AI/BI Genie, Palantir AIP, Wren AI, Vanna, PandasAI)
- 🔗 **Multi-Agent Orchestration Frameworks** (LangGraph, CrewAI, AutoGen/AG2, Agno, Mastra, PydanticAI)
- 📚 **Enterprise Knowledge Search & RAG Agents** (Glean, Dust.tt, Onyx/Danswer, Haystack, R2R, Mem0)
- ⚙️ **Visual Agent Builders & Workflow Automation** (n8n, Dify, Flowise, Salesforce Agentforce)
- 🛡️ **Sandboxed Code Execution & MCP Tooling** (E2B, Model Context Protocol Servers, LiteLLM)

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise AI Agents & Autonomous Data Platforms** market is estimated at **$10B–$15B+ in 2026**, projected to grow at a **35%–45% CAGR** as enterprises shift from passive copilots to governed, action-taking data and workflow agents.  
The sector is **moderately fragmented**: foundational data and CRM incumbents (Palantir, Databricks, Salesforce) dominate deeply integrated enterprise deployments, while fast-growing vertical specialists (Sierra AI, Glean, Decagon) and a vibrant open-source ecosystem (n8n, Dify, LangGraph, CrewAI) compete aggressively across orchestration, Text-to-SQL, and workplace search.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir AIP](https://palantir.com)** | Enterprise AI operating system binding LLMs and autonomous agents directly to organizational Ontologies, live ERP/operational data, and granular role-based security controls. | Enterprise contracts (no public list price; starter tiers via cloud marketplaces) | Interactive AIP Bootcamp pilot; Developer sandbox capped at 5 users & 50 Ontology object types | ~$490B–$500B market cap ($7.28B TTM rev) |
| **[Databricks AI/BI Genie](https://databricks.com)** | Conversational AI data analyst built on Unity Catalog that lets business teams ask natural-language questions over governed lakehouse tables, generating verified SQL, charts, and follow-up insights. | Starts at $0.07/DBU (Genie AI) + $0.22/DBU (SQL Serverless compute) | 150 free Genie DBUs/month per user; pay-as-you-go cloud trial with no upfront software fee | $236B valuation ($8B+ rev run-rate) |
| **[Salesforce Agentforce](https://salesforce.com)** | Low-code enterprise autonomous agent platform powered by the Atlas Reasoning Engine and Data Cloud to execute sales, service, marketing, and commerce actions securely. | Starts at $500 / 100k Flex Credits (~$0.10/action) or $2/conversation; $50/user/mo (Coworker) | 7-day free trial for standard tiers; Agentforce Builder in Foundations with capped Flex Credits | ~$125B–$200B+ market cap ($41.5B+ annual rev) |
| **[Sierra AI](https://sierra.ai)** | Enterprise conversational AI agent platform engineered for customer experience—combining deterministic business guardrails, real-time CRM/order system actions, and multi-model orchestration. | Outcome-based ~$1.50/resolved conversation + platform fee (enterprise annual contracts) | No free tier or self-serve trial; evaluation via custom enterprise demo & scoped pilot | $30B valuation ($400M+ ARR) |
| **[Glean](https://glean.com)** | Enterprise AI work assistant and permission-aware search platform connecting 100+ SaaS apps and data repositories to power grounded answers and custom departmental AI agents. | Starts at ~$25–$50/user/mo (100–250 seat minimum; ~$60k+ ACV) | No free tier or free trial; evaluation via paid POC (~$70k for 200+ seats) | $7.2B valuation ($300M–$380M+ ARR) |
| **[Decagon](https://decagon.ai)** | Generative AI customer support agent platform featuring Agent Operating Procedures (AOPs) to autonomously resolve complex inquiries across chat, email, and voice with full analytics. | ~$50,000/yr base platform fee + per-conversation/resolution rate (median ~$432,750/yr) | No free tier or self-serve trial; evaluation via custom enterprise demo & scoped POC | $4.5B valuation ($100M+ ARR) |
| **[LangGraph Platform (LangSmith)](https://langchain.com)** | Managed cloud runtime and observability suite for deploying stateful, cyclic, human-in-the-loop AI agents with persistent memory, streaming, and trace debugging. | Starts at $39/seat/mo (Plus tier: 10k traces/mo + 1 Small Agent Server included) | Free Developer tier: 1 seat, 5,000 traces/mo, 14-day retention (no managed Agent Server) | $3B valuation (LangChain) |
| **[Moveworks](https://moveworks.com)** | Agentic AI assistant for the workplace automating employee IT, HR, finance, and enterprise search workflows directly inside Slack and Microsoft Teams. | Starts at ~$150/employee/yr (total org headcount; median ~$130k/yr) | No free tier or self-serve trial; evaluation via enterprise sales POC | $2.85B acquisition by ServiceNow ($100M+ ARR) |
| **[Dust.tt](https://dust.tt)** | Enterprise platform for building custom AI assistants connected to company knowledge (Notion, Slack, Google Drive, GitHub) and structured databases with granular workspace permissions. | Starts at ~$24–$30/seat/mo (Pro plan: 8,000 credits/seat/mo, 1GB/user storage) | Free tier: one-time lifetime limit of 500 credits (no monthly refill) | $160M valuation (~$6M–$7M+ ARR) |
| **[CrewAI Enterprise](https://crewai.com)** | Multi-agent automation platform enabling enterprises to build, deploy, monitor, and trace collaborative role-based AI agent crews integrated with internal APIs and data sources. | Hosted Basic $0/mo; Enterprise custom annual contracts (~$60k–$120k+/yr est.) | Hosted Basic: 50 workflow executions/mo; Open-source MIT framework: unlimited self-hosted | ~$2.4M–$3.2M est. ARR ($18M+ raised) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation platform combining deterministic API triggers with LangChain AI agents, vector memory, and human-in-the-loop Slack/Teams approvals.

- **[AutoGPT (`Significant-Gravitas/AutoGPT`)](https://github.com/Significant-Gravitas/AutoGPT)** [![GitHub_Stars](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social&color=white)](https://github.com/Significant-Gravitas/AutoGPT/stargazers)  
  Open-source autonomous AI agent platform and visual workflow builder enabling continuous, goal-driven task execution, data retrieval, and tool orchestration.

- **[Dify (`langgenius/dify`)](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Comprehensive open-source LLM app development and agentic workflow platform featuring a visual canvas, RAG knowledge pipelines, custom API tools, and observability.

- **[Model Context Protocol Servers (`modelcontextprotocol/servers`)](https://github.com/modelcontextprotocol/servers)** [![GitHub_Stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)](https://github.com/modelcontextprotocol/servers/stargazers)  
  Open-source standard and reference server collection enabling AI agents to securely query PostgreSQL, SQLite, GitHub, Slack, Google Drive, and internal APIs.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Open-source enterprise BI and data exploration platform frequently paired with Text-to-SQL agents and MCP extensions for governed semantic metrics and dashboarding.

- **[Mem0 (`mem0ai/mem0`)](https://github.com/mem0ai/mem0)** [![GitHub_Stars](https://img.shields.io/github/stars/mem0ai/mem0?style=social&color=white)](https://github.com/mem0ai/mem0/stargazers)  
  Open-source universal memory layer for AI agents providing persistent user, session, and organizational memory across multi-step enterprise workflows.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source LLM gateway and proxy enabling enterprise AI agents to route, load-balance, and track spend across 100+ model providers with unified OpenAI-compatible APIs.

- **[CrewAI (`crewAIInc/crewAI`)](https://github.com/crewAIInc/crewAI)** [![GitHub_Stars](https://img.shields.io/github/stars/crewAIInc/crewAI?style=social&color=white)](https://github.com/crewAIInc/crewAI/stargazers)  
  Popular open-source Python framework for orchestrating role-playing, autonomous AI agents that collaborate to solve complex research, data analysis, and workflow automation tasks.

- **[AutoGen & AG2 (`microsoft/autogen`)](https://github.com/microsoft/autogen)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/autogen?style=social&color=white)](https://github.com/microsoft/autogen/stargazers)  
  Open-source multi-agent conversation and event-driven programming framework from Microsoft enabling autonomous agents to write/execute code, query data, and collaborate with humans.

- **[Flowise (`FlowiseAI/Flowise`)](https://github.com/FlowiseAI/Flowise)** [![GitHub_Stars](https://img.shields.io/github/stars/FlowiseAI/Flowise?style=social&color=white)](https://github.com/FlowiseAI/Flowise/stargazers)  
  Drag-and-drop open-source visual builder for constructing multi-agent flows, tool-calling assistants, and enterprise RAG pipelines on top of LangChain and LlamaIndex.

- **[LlamaIndex (`run-llama/llama_index`)](https://github.com/run-llama/llama_index)** [![GitHub_Stars](https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white)](https://github.com/run-llama/llama_index/stargazers)  
  Leading open-source data framework for LLM applications providing agentic RAG, SQL query engines, document parsing (`LlamaParse`), and 150+ enterprise data connectors.

- **[LangGraph (`langchain-ai/langgraph`)](https://github.com/langchain-ai/langgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=social&color=white)](https://github.com/langchain-ai/langgraph/stargazers)  
  Flagship open-source framework for building stateful, cyclic, multi-actor AI agents with built-in PostgreSQL/SQLite persistence checkpointers, streaming, and human-in-the-loop interrupts.

- **[Agno (`agno-agi/agno`)](https://github.com/agno-agi/agno)** [![GitHub_Stars](https://img.shields.io/github/stars/agno-agi/agno?style=social&color=white)](https://github.com/agno-agi/agno/stargazers)  
  High-performance open-source framework (formerly Phidata) for building multimodal AI agents with memory, knowledge, tools, and reasoning capabilities.

- **[DSPy (`stanfordnlp/dspy`)](https://github.com/stanfordnlp/dspy)** [![GitHub_Stars](https://img.shields.io/github/stars/stanfordnlp/dspy?style=social&color=white)](https://github.com/stanfordnlp/dspy/stargazers)  
  Declarative open-source framework from Stanford NLP for algorithmically optimizing LLM prompts, weights, and multi-hop data agent pipelines rather than brittle manual prompt engineering.

- **[Khoj (`khoj-ai/khoj`)](https://github.com/khoj-ai/khoj)** [![GitHub_Stars](https://img.shields.io/github/stars/khoj-ai/khoj?style=social&color=white)](https://github.com/khoj-ai/khoj/stargazers)  
  Self-hostable open-source AI personal and team assistant searching local documents, Notion, and web sources with scheduled automations.

- **[Onyx (`onyx-dot-app/onyx`)](https://github.com/onyx-dot-app/onyx)** [![GitHub_Stars](https://img.shields.io/github/stars/onyx-dot-app/onyx?style=social&color=white)](https://github.com/onyx-dot-app/onyx/stargazers)  
  Flagship open-source enterprise AI assistant (formerly Danswer) and Glean alternative connecting 40+ workplace tools (Slack, Confluence, Google Drive, Jira, GitHub) with document-level access permissions.

- **[OpenAI Agents SDK (`openai/openai-agents-python`)](https://github.com/openai/openai-agents-python)** [![GitHub_Stars](https://img.shields.io/github/stars/openai/openai-agents-python?style=social&color=white)](https://github.com/openai/openai-agents-python/stargazers)  
  Lightweight open-source multi-agent orchestration SDK featuring agent handoffs, input/output guardrails, tracing, and Model Context Protocol (MCP) tool servers.

- **[smolagents (`huggingface/smolagents`)](https://github.com/huggingface/smolagents)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/smolagents?style=social&color=white)](https://github.com/huggingface/smolagents/stargazers)  
  Minimalist, code-first open-source agent library from Hugging Face where agents write and execute sandboxed Python code directly to manipulate data and call tools.

- **[Mastra (`mastra-ai/mastra`)](https://github.com/mastra-ai/mastra)** [![GitHub_Stars](https://img.shields.io/github/stars/mastra-ai/mastra?style=social&color=white)](https://github.com/mastra-ai/mastra/stargazers)  
  Open-source TypeScript AI agent framework featuring durable workflows, memory management, RAG pipelines, evals, and Model Context Protocol (MCP) integrations.

- **[Haystack (`deepset-ai/haystack`)](https://github.com/deepset-ai/haystack)** [![GitHub_Stars](https://img.shields.io/github/stars/deepset-ai/haystack?style=social&color=white)](https://github.com/deepset-ai/haystack/stargazers)  
  Production-grade open-source AI orchestration framework in Python for building composable RAG pipelines, tool-using agents, and hybrid search systems.

- **[Letta (`letta-ai/letta`)](https://github.com/letta-ai/letta)** [![GitHub_Stars](https://img.shields.io/github/stars/letta-ai/letta?style=social&color=white)](https://github.com/letta-ai/letta/stargazers)  
  Open-source stateful agent framework (formerly MemGPT) providing self-editing long-term memory and persistent context management across sessions.

- **[PandasAI (`sinaptik-ai/pandas-ai`)](https://github.com/sinaptik-ai/pandas-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/sinaptik-ai/pandas-ai?style=social&color=white)](https://github.com/sinaptik-ai/pandas-ai/stargazers)  
  Open-source conversational data analysis library and platform allowing users to chat with DataFrames, SQL databases, and Parquet files to generate code, metrics, and visualizations.

- **[Vanna (`vanna-ai/vanna`)](https://github.com/vanna-ai/vanna)** [![GitHub_Stars](https://img.shields.io/github/stars/vanna-ai/vanna?style=social&color=white)](https://github.com/vanna-ai/vanna/stargazers)  
  Open-source RAG-based Text-to-SQL AI agent framework in Python that trains on your DDL schemas, documentation, and historical SQL queries to generate accurate warehouse analytics.

- **[PydanticAI (`pydantic/pydantic-ai`)](https://github.com/pydantic/pydantic-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/pydantic/pydantic-ai?style=social&color=white)](https://github.com/pydantic/pydantic-ai/stargazers)  
  Modern, type-safe open-source Python agent framework built by the Pydantic team offering structured schema validation, dependency injection, and model-agnostic tool calling.

- **[Wren AI (`Canner/WrenAI`)](https://github.com/Canner/WrenAI)** [![GitHub_Stars](https://img.shields.io/github/stars/Canner/WrenAI?style=social&color=white)](https://github.com/Canner/WrenAI/stargazers)  
  Open-source GenBI (Generative Business Intelligence) agent empowering teams to query PostgreSQL, BigQuery, Snowflake, DuckDB, and ClickHouse in natural language with semantic modeling.

- **[E2B (`e2b-dev/E2B`)](https://github.com/e2b-dev/E2B)** [![GitHub_Stars](https://img.shields.io/github/stars/e2b-dev/E2B?style=social&color=white)](https://github.com/e2b-dev/E2B/stargazers)  
  Open-source secure cloud sandbox runtime built on Firecracker microVMs allowing AI data agents to safely execute generated Python, SQL, and shell code in isolation.

- **[R2R (`SciPhi-AI/R2R`)](https://github.com/SciPhi-AI/R2R)** [![GitHub_Stars](https://img.shields.io/github/stars/SciPhi-AI/R2R?style=social&color=white)](https://github.com/SciPhi-AI/R2R/stargazers)  
  Advanced open-source AI retrieval and agentic RAG system featuring hybrid search, knowledge graphs, multimodal ingestion, and granular user/collection access control.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉
1. Fork the repository.
2. Add or update an entry (please keep descriptions factual, include official links, and place open-source entries in descending star order).
3. Open a Pull Request.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-AI-Data-Agents&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-AI-Data-Agents&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise AI Data Agents**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** it to customize for your team
- 📣 **Sharing** it with your network

You can also support ongoing curation and open-source work by buying me a coffee via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.

---

## ⚠️ Disclaimer

This list is for informational purposes only. Pricing, free tier limits, valuations, and revenue figures are based on publicly available data as of December 2026 and are subject to change.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-AI-Data-Agents&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-AI-Data-Agents_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-AI-Data-Agents_growth.svg">
  </picture>
</a>

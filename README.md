# Awesome-Enterprise-AI-Data-Agents

# Awesome-Enterprise-AI-Data-Agents

## Top Enterprise AI Data Agents Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Autonomous Data & BI Agents, Multi-Agent Orchestration Frameworks, Enterprise Knowledge Search & RAG Agents, Text-to-SQL Analysts & Tool-Calling Workflows*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise AI Data Agents**. These systems empower organizations to build, deploy, and govern autonomous AI agents that query enterprise data warehouses via natural language (Text-to-SQL/Python), orchestrate multi-step tool-calling workflows across Slack/CRM/ERP systems, synthesize internal knowledge bases with strict RBAC permissions, and automate complex customer and employee operations.



**Examples** include Databricks AI/BI Genie Agents, CrewAI Enterprise, LangGraph Platform, Sierra AI, Decagon, Salesforce Agentforce, Palantir AIP, Moveworks, Glean, and Dust.tt (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-agent orchestration frameworks (LangGraph, CrewAI, AutoGen/AG2, PydanticAI, Mastra, LlamaIndex), conversational Text-to-SQL and BI data agents (Vanna, Wren AI, PandasAI), enterprise knowledge search & RAG platforms (Onyx/Danswer, Haystack, R2R), and visual agent builders (Dify, Flowise, n8n) — ideal for AI engineers, data platform architects, ML researchers, and enterprise automation teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[LangGraph (`langchain-ai/langgraph`)](https://github.com)**  

  Flagship open-source framework for building stateful, cyclic, multi-actor AI agents with built-in PostgreSQL/SQLite persistence checkpointers, streaming, and human-in-the-loop interrupts.



- **[CrewAI (`crewAIInc/crewAI`)](https://github.com)**  

  Popular open-source Python framework for orchestrating role-playing, autonomous AI agents that collaborate to solve complex research, data analysis, and workflow automation tasks.



- **[AutoGen & AG2 (`microsoft/autogen`)](https://github.com)**  

  Open-source multi-agent conversation and event-driven programming framework from Microsoft enabling autonomous agents to write/execute code, query data, and collaborate with humans.



- **[PydanticAI (`pydantic/pydantic-ai`)](https://github.com)**  

  Modern, type-safe open-source Python agent framework built by the Pydantic team offering structured schema validation, dependency injection, and model-agnostic tool calling.



- **[Mastra (`mastra-ai/mastra`)](https://github.com)**  

  Open-source TypeScript AI agent framework featuring durable workflows, memory management, RAG pipelines, evals, and Model Context Protocol (MCP) integrations.



- **[LlamaIndex (`run-llama/llama_index`)](https://github.com)**  

  Leading open-source data framework for LLM applications providing agentic RAG, SQL query engines, document parsing (`LlamaParse`), and 150+ enterprise data connectors.



- **[Vanna (`vanna-ai/vanna`)](https://github.com)**  

  Open-source RAG-based Text-to-SQL AI agent framework in Python that trains on your DDL schemas, documentation, and historical SQL queries to generate accurate warehouse analytics.



- **[Wren AI (`Canner/WrenAI`)](https://github.com)**  

  Open-source GenBI (Generative Business Intelligence) agent empowering teams to query PostgreSQL, BigQuery, Snowflake, DuckDB, and ClickHouse in natural language with semantic modeling.



- **[PandasAI](https://github.com)**  

  Open-source conversational data analysis library and platform allowing users to chat with DataFrames, SQL databases, and Parquet files to generate code, metrics, and visualizations.



- **[Onyx (formerly Danswer)](https://github.com)**  

  Flagship open-source enterprise AI assistant and Glean alternative connecting 40+ workplace tools (Slack, Confluence, Google Drive, Jira, GitHub) with document-level access permissions.



- **[Dify (`langgenius/dify`)](https://github.com)**  

  Comprehensive open-source LLM app development and agentic workflow platform featuring a visual canvas, RAG knowledge pipelines, custom API tools, and observability.



- **[Flowise](https://github.com)**  

  Drag-and-drop open-source visual builder for constructing multi-agent flows, tool-calling assistants, and enterprise RAG pipelines on top of LangChain and LlamaIndex.



- **[n8n (AI Agent & MCP Workflows)](https://github.com)**  

  Self-hostable workflow automation platform combining deterministic API triggers with LangChain AI agents, vector memory, and human-in-the-loop Slack/Teams approvals.



- **[Haystack (deepset)](https://github.com)**  

  Production-grade open-source AI orchestration framework in Python for building composable RAG pipelines, tool-using agents, and hybrid search systems.



- **[R2R (SciPhi-AI)](https://github.com)**  

  Advanced open-source AI retrieval and agentic RAG system featuring hybrid search, knowledge graphs, multimodal ingestion, and granular user/collection access control.



- **[smolagents (Hugging Face)](https://github.com)**  

  Minimalist, code-first open-source agent library from Hugging Face where agents write and execute sandboxed Python code directly to manipulate data and call tools.



- **[OpenAI Swarm / OpenAI Agents SDK (`openai/openai-agents-python`)](https://github.com)**  

  Lightweight open-source multi-agent orchestration SDK featuring agent handoffs, input/output guardrails, tracing, and Model Context Protocol (MCP) tool servers.



- **[DSPy (Stanford NLP)](https://github.com)**  

  Declarative open-source framework for algorithmically optimizing LLM prompts, weights, and multi-hop data agent pipelines rather than brittle manual prompt engineering.



- **[Model Context Protocol (MCP Servers - Anthropic)](https://github.com)**  

  Open-source standard and reference server collection enabling AI agents to securely query PostgreSQL, SQLite, GitHub, Slack, Google Drive, and internal APIs.



- **[E2B (`e2b-dev/E2B`)](https://github.com)**  

  Open-source secure cloud sandbox runtime built on Firecracker microVMs allowing AI data agents to safely execute generated Python, SQL, and shell code in isolation.



### Additional Strong Open-Source Options



- **[Letta (formerly MemGPT)](https://github.com)** — Open-source stateful agent framework providing self-editing long-term memory and persistent context management across sessions.

- **[Khoj](https://github.com)** — Self-hostable open-source AI personal and team assistant searching local documents, Notion, and web sources with scheduled automations.

- **[Superset + MCP / SQL Lab AI Extensions](https://github.com)** — Open-source enterprise BI platform frequently paired with Text-to-SQL agents for governed semantic metrics and dashboarding.

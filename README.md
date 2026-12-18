# Customer Support AI Agent Workflow

An automated customer support agent built in **n8n** that handles routine queries using retrieval-augmented generation (RAG) and seamlessly escalates complex issues to human support.

## What I Built
- **Knowledge Base & FAQ Retrieval:** Connects a **vector store** with **Google Sheets** FAQs so the agent can pull accurate, context-aware answers for common customer inquiries.
- **Automated Query Resolution:** Drafts and returns helpful responses for straightforward questions without manual intervention.
- **Smart Gmail Escalation:** Detects complex, unresolved, or high-priority inquiries and automatically escalates them via **Gmail** for human follow-up.

## Tech Stack
- **Orchestration:** n8n Cloud
- **Retrieval / Storage:** Vector Store & Google Sheets
- **Notifications / Escalation:** Gmail
- **AI / LLMs:** Google Gemini API

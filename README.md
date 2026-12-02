# RAG-Powered Conversational Customer Support Triage and SLA Routing Engine

An end-to-end, self-hosted **Agentic AI Support Operations & Ticket Triage Workflow** built with **n8n**, **Docker**, and **Google Gemini API**. This system automates incoming customer issue classification, grounds multi-turn conversational responses strictly in internal SLA documentation via **Retrieval-Augmented Generation (RAG)**, prevents duplicate ticket creation using session memory, enforces dynamic SLA escalation rules, and logs structured audit trails.

## 🎯 Business Problem & Impact

Manual ticket triage and repetitive how-to inquiries in SaaS and CRM operations lead to missed Service Level Agreements (SLAs), bloated Tier-1 queues, and inconsistent customer replies.
This workflow solves four core operational gaps:

This workflow solves three core operational gaps:
1. **Zero-Touch Intake & Classification:** Eliminates manual tagging by deterministically extracting `priority`, `category`, and `sentiment` from unstructured customer submissions.
2. **Tier-0 Self-Service Deflection & Session Deduplication:** Uses stateful session memory (`Chat Memory Manager`) and intent gating so general how-to questions and multi-turn follow-up clarifications receive instant AI answers without polluting the support queue with duplicate tickets.
3. **Hallucination-Free Policy Grounding:** Uses local vector search over company SOPs (`support_policy.txt`) via `AI agent` tool so that customers receive accurate, policy-backed troubleshooting steps, exact URLs, and refund timelines.
4. **Automated SLA Enforcement:** Automatically routes critical issues to Tier-2 escalation queues with a 2-hour SLA while directing standard inquiries to the General Support Desk (24-hour SLA), logging every decision to a persistent CSV audit file.

## 🏗️ System Architecture

The n8n canvas is structured into two decoupled workflows:
- **Knowledge Base Ingestion Pipeline** (embeds internal SOPs into the vector store)
- **Live Conversational Agent & Triage Pipeline** (real-time hosted chat intake, memory check, JSON classification, agentic RAG retrieval, conditional ticket logging, and SLA routing)

```text
[TOP FLOW: KNOWLEDGE BASE INGESTION (Run once per container restart)]
Manual Trigger ──► Read Policy File (/home/node/.n8n-files/support_policy.txt)
                          │
                          ▼
               Default Data Loader + Recursive Splitter (500 chars / 50 overlap)
                          │
                          ▼
               Embeddings Google Gemini (gemini-embedding-001) ──► Simple Vector Store [Insert: cloudpulse_policy]
```
<img width="903" height="373" alt="image" src="https://github.com/user-attachments/assets/2a3bbd14-68ed-45da-974b-a625eb212869" />

```
[BOTTOM FLOW: LIVE CONVERSATIONAL AGENT & SLA TRIAGE]
When chat message received (Hosted Chat Trigger)
       │
       ▼
  Chat Memory Manager (Get Many Messages ──► Simple Memory, Window Length: 5)
       │
       ▼
  Basic LLM Chain (Gemini Chat Model, Temp=0) + Structured Output Parser
       └─► Extracts JSON: { priority, category, sentiment, requires_ticket }
       │
       ▼
  AI Agent (Gemini Chat Model + Simple Memory + Vector Store Tool: cloudpulse_policy, Top-4 chunks)
       └─► Synthesizes policy-grounded answer or step-by-step follow-up explanation
       │
       ▼
  [IF1 Node: messagesCount == 0 AND requires_ticket == true]
   │
   ├── FALSE (General How-To Inquiry OR Multi-Turn Follow-Up)
   │     └──► Edit Fields3 ──► Returns clean AI Agent reply in chat (Zero duplicate CSV rows)
   │
   └── TRUE (New Actionable Support Ticket)
         └──► [IF Node: priority == "high"]
               ├── TRUE  ──► Edit Fields: Tier-2 Escalation Squad (2-Hour SLA Alert)
               └── FALSE ──► Edit Fields1: Tier-1 General Support Desk (24-Hour SLA Target)
                     │
                     ▼
                Convert to File (CSV) ──► Write to Disk (/home/node/.n8n-files/routed_tickets.csv)
                     │
                     ▼
                Edit Fields2 ──► Displays Ticket Logged Summary, Category, Assigned Team & Suggested Solution
```
<img width="1386" height="547" alt="image" src="https://github.com/user-attachments/assets/a33c2c1b-2877-4e91-94fb-41d730e5b0d1" />


## 🛠️ Tech Stack & Infrastructure

* **Workflow Orchestration:** n8n (`v2.47.7`) running in Docker Desktop (WSL 2) with WebSocket push backend (`N8N_PUSH_BACKEND=websocket`) and persistent storage volumes.
* **LLM & Embeddings Provider:** Google Gemini API (via Google AI Studio):
  * **Chat, Classification & Agent Reasoning:** `gemini-3.5-flash-lite` (`Temperature = 0` for deterministic JSON parsing and strict policy adherence).
  * **Vector Embeddings:** `models/gemini-embedding-001` for semantic chunk indexing and retrieval.
* **Conversational Memory & Vector Store:** n8n Simple Memory (Window Buffer Memory, context length 5, keyed by chat sessionId) + n8n In-Memory Vector Store (`cloudpulse_policy` namespace).
* **Audit & Persistence:** Docker bind-mounted volume (`/home/node/.n8n-files`) generating structured CSV records (`routed_tickets.csv`).



## ✨ Key Engineering Highlights

* **Hybrid Deterministic & Agentic Design:** Decouples strict JSON schema extraction (Basic LLM Chain at `Temp = 0`) from multi-turn conversational reasoning (AI Agent + RAG Tool), ensuring LLM creativity never breaks downstream `If` routing logic.
* **Stateful Ticket Deduplication & Tier-0 Deflection**: Evaluates `messagesCount == 0` AND `requires_ticket == true` before creating a ticket. General product doubts and follow-up clarifications ("Please explain step-by-step") are answered directly in chat without inflating ticket metrics.
* **Hardware-Aware Architecture:** Originally prototyped with local Ollama models (`qwen2.5` + `all-minilm`) on an 8 GB RAM host (WSL 2 capped at 2 GB RAM / 2 vCPUs), then migrated to Google Gemini API to eliminate local memory thrashing and enable richer multi-section RAG synthesis.
* **Strict RAG Guardrails:** System prompt enforces retrieval against the "CloudPulse CRM Support & SLA Policy Manual" (`support_policy.txt`), providing exact login bypass URLs, UI navigation paths, and SLA timelines without hallucination.

## 🚀 Quickstart & Local Setup

### 1. Prerequisites
* Docker Desktop & Ollama installed locally.
* A free Google Gemini API Key from Google AI Studio.

### 2. Launch n8n in Docker
```command prompt
docker run -d \
  --name n8n \
  --restart always \
  -p 5678:5678 \
  -e N8N_PUSH_BACKEND=websocket \
  -v n8n_data:/home/node/.n8n \
  -v n8n_files:/home/node/.n8n-files \
  n8nio/n8n:2.47.7
```
- Grant `/home/node/.n8n-files` folder permissions to `node:node` and copy `data/support_policy.txt` into this volume).*
<img width="1907" height="720" alt="image" src="https://github.com/user-attachments/assets/14bf168d-5745-4238-86e0-726a934d4bf4" />
<img width="1245" height="771" alt="image" src="https://github.com/user-attachments/assets/31f05ff0-8621-466a-8c3c-441fa5c0b38f" />

### 3. Import & Run
1. Open `http://localhost:5678` and import `workflow/rag_ticket_triage_workflow.json`.
2. Configure the **Ollama Credential** pointing to `http://host.docker.internal`.
3. Click **Execute Workflow** on the top **Manual Trigger** node once to embed `support_policy.txt` into the `cloudpulse_policy` vector store.
4. Activate the workflow, open the **n8n Form Trigger** production URL, submit a test ticket (e.g., *"Production API sync is failing with 500 errors and blocking our sales team"*), and view the automated SLA triage output.

1. Open `http://localhost:5678` and import `workflow/rag_ticket_triage_workflow.json`.
2. Add your **Google Gemini (PaLM) API credential** and attach it to the Gemini Chat Model and Embeddings nodes.
3. Click **Execute Workflow** on the top **Manual Trigger** node once to embed `support_policy.txt` into the `cloudpulse_policy` vector store.
4. Click `Publish` to activate the workflow, open the Hosted Chat Trigger public URL, and test:
	* **Actionable Urgent Ticket:** "SAML SSO login is completely down for our entire Chennai office and nobody can get in!" (Logs `High-priority Tier-2 ticket` + 2-hour SLA).
	* **Tier-0 How-To Inquiry:** "How do I give our new intern read-only access to view reports without letting them edit leads?" (Answers directly from SOP without logging a ticket).
	* **Multi-Turn Follow-Up:** "I couldn't understand, please explain step-by-step." (Uses Simple Memory to expand the previous answer cleanly).

### Output:
<img width="1665" height="798" alt="image" src="https://github.com/user-attachments/assets/b147c7f3-be86-40dd-a117-78a8d9a821b2" />
1. Customer Support Ticket form, when submitted - with workflow executing in background

<img width="1715" height="757" alt="image" src="https://github.com/user-attachments/assets/7b2add34-56d0-44ac-84e8-c5597dc1ba70" />
2. When Support ticket is logged and routed to assigned team, with suggested reply (fixes) to customer generated based on support policy provided to model

## Production Deployment Roadmap

In an enterprise production environment, the CSV persistence layer can be swapped or extended with native n8n connectors without altering the triage engine:
* **Tier-2 Escalation Branch:** Trigger real-time Slack / Microsoft Teams alerts to `#tier2-escalations`, urgent Gmail/SMTP notifications, and high-priority ticket creation in LeadSquared / Jira.
* **Tier-1 Support Branch:** Push standard actionable tickets directly into Freshdesk, ServiceNow, or MySQL queues.
* **Persistent Vector Database:** Swap in-memory Simple Vector Store for Qdrant, Pinecone, or Supabase (pgvector) so embeddings persist across container restarts automatically.

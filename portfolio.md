# 📧 Automated AI Resume Screener
*(Role: Automation Engineer & AI Integrator)*

## 📸 System Interface
`[ ➔ INSERT SCREENSHOT HERE ]`  
*(Tip: Take a screenshot of the completed n8n workflow canvas showing the nodes connected, alongside a screenshot of the clean Telegram message summary!)*

---

## 💡 The Problem
Hiring managers and HR professionals spend countless hours manually opening, reading, and parsing candidate resumes from crowded email inboxes. Reviewing hundreds of multi-page PDFs to identify specific skillsets and experience levels is tedious, error-prone, and slow. Furthermore, utilizing public cloud LLMs (like standard ChatGPT) to summarize these resumes risks exposing sensitive, personally identifiable candidate information to external servers.

## 🎯 The Solution
I engineered a fully autonomous, secure AI workflow using n8n that acts as an intelligent HR assistant. The system automatically monitors an email inbox, intercepts incoming job applications, extracts text from attached PDFs, and leverages a locally-hosted LLaMA 3 model to parse the candidate's core skills and experience. The structured summary is instantly pushed as a real-time alert to a Telegram bot. The entire pipeline runs 100% locally on-premise, ensuring absolute data privacy and zero cloud-leakage.

---

## 🛠️ The Tech Stack
* **Automation Platform:** n8n (Node.js)
* **AI / ML:** LLaMA 3 8B Instruct, LM Studio (Local Offline Inference)
* **Integrations:** IMAP (Email Polling), n8n PDF Extraction, Telegram Bot API
* **Environment:** Windows, Cross-Env, Custom TLS configurations

---

## 🏗️ Engineering & Architecture Highlights

### 1. Event-Driven Automation Pipeline
Designed a highly modular n8n workflow triggered asynchronously by IMAP polling. The pipeline is robustly constructed with intermediate filter nodes to isolate valid PDF attachments from standard email text, preventing crashes and ensuring clean data ingestion.

### 2. Local AI Inference & Zero-Data-Leakage
Integrated the automation framework with a local LM Studio instance hosting an 8-Billion parameter LLaMA 3 model. By proxying the standard OpenAI connection node to a `localhost` endpoint, the system performs complex natural language processing entirely offline. This guarantees that highly sensitive candidate data never leaves the host machine.

### 3. Strict Prompt Engineering for Data Extraction
Applied targeted prompt engineering techniques to suppress the LLM's natural conversational tendencies. The model is strictly instructed to act as a structured data extractor, consistently formatting highly unstructured PDF text into a clean, scannable summary format (Candidate Name, Years of Experience, Top 3 Skills) optimized for mobile reading.

### 4. Network Resiliency & Corporate Proxy Bypassing
Engineered the Node.js runtime environment to bypass restrictive corporate firewalls and SSL/TLS certificate interceptions. Utilized `cross-env` and custom environment variables (`NODE_TLS_REJECT_UNAUTHORIZED=0`) to ensure seamless, uninterrupted background communication between the local n8n server, external IMAP servers, and the Telegram API.

---

## 🔗 Links
* **[GitHub Repository / Demo Video]** -> `[Insert Link Here]`

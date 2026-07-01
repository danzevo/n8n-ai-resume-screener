# 📧 Automated AI Resume Screener

An automated n8n workflow designed to monitor an email inbox for job applications, extract text from attached PDF resumes, and use a local Llama 3 model to parse and summarize the candidate's core skills directly to a Telegram bot.

## 📂 Repository Structure
*   `resume-screener.json` - The exported n8n workflow file.
*   `portfolio.md` - High-level architectural overview and problem statement for portfolio showcasing.

## 🛠️ Setup Instructions

### 1. Prerequisites
- n8n installed locally
- A running instance of LM Studio with Llama 3 8B Instruct model (running on port `1234`)
- An Email account with IMAP access enabled (e.g., Gmail App Passwords)
- A Telegram Bot Token (from BotFather)

### 2. Importing the Workflow
1. Open your n8n workspace.
2. Create a new workflow.
3. Click the menu in the top right and select **Import from File**.
4. Select the `resume-screener.json` file from this repository.

### 3. Configuring Credentials
Once imported, you will need to update the credentials on the nodes:
1. **Email Read (IMAP):** Create a new IMAP credential. Enter your email provider's IMAP host, port (usually 993), your email address, and your App Password.
2. **OpenAI Chat Model (LM Studio):** Double-click the OpenAI model node. Ensure the Base URL is set to `http://localhost:1234/v1` and use a placeholder for the API key.
3. **Telegram Sender:** Create a new credential and paste your Telegram Bot Token. Set your personal Chat ID so the bot alerts you directly.

### 4. Troubleshooting Network Issues
If you encounter SSL/TLS errors when n8n tries to connect to your IMAP server or Telegram due to corporate firewalls, start n8n with the following environment variable:
```bash
npx cross-env NODE_TLS_REJECT_UNAUTHORIZED=0 npx n8n
```

### 5. Activation
Toggle the workflow to **Active** in the top right corner. Any new email with a PDF attachment will now be automatically processed!

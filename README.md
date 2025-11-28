# 🤖 Agentic AI Workflow — n8n + Gemini

This repository contains my first working AI agent workflow built using **n8n**, powered by **Google Gemini (Flash Lite model)**.

---

## 🚀 What the workflow does

- Takes input from a manual trigger
- Transforms data using JavaScript
- Sends it through a Basic LLM Chain
- Generates a dynamic AI response from Gemini
- Returns structured output

---

## 📂 Files Included

| File | Purpose |
|------|---------|
| `ai-agent-v1-n8n.json` | Importable workflow file |
| `screenshot-workflow.png` | Visual overview of the node layout |
| `execution-success.png` | Proof of working agent |

---

## 🧠 Highlights

- First working **agentic automation pipeline**
- Uses **dynamic prompting**
- Demonstrates **LLM chaining**
- Built without code-heavy backend setup

---

## 🛠 How to Import in n8n

1. Open n8n
2. Click the three dots → **Import from File**
3. Select the JSON file
4. Add your Gemini API key
5. Run the workflow

🔐 Note: API keys are not included in this workflow for security reasons.
To run it, add your own Gemini API credentials in n8n under Credentials.

This workflow exports safely without credentials. 
The Gemini credential reference included in the JSON is non-functional outside the original environment.

# 🤖 AI Lead Management Automation

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-AI-green)
![Asana](https://img.shields.io/badge/Asana-Task%20Management-red)
![Slack](https://img.shields.io/badge/Slack-Notifications-purple)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Data%20Storage-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

An AI-powered lead management workflow built with **n8n**, **OpenAI**, **Google Sheets**, **Slack**, and **Asana** to automate lead validation, scoring, assignment, and follow-up.

---

# 📌 Overview

This workflow automates the lead management process from receiving a new lead to assigning the appropriate sales action.

The automation validates incoming lead information, uses AI to analyze and score the lead, routes the lead according to its result, creates follow-up tasks in Asana, updates Google Sheets, and sends notifications through Slack.

The workflow helps reduce manual lead processing and ensures that qualified leads are handled quickly and consistently.

---

# ✨ Features

- 🤖 AI-powered lead analysis
- 📊 Automatic lead scoring
- ✅ Lead data validation
- 🔀 Intelligent lead routing
- 👥 HR/Sales approval workflow
- 📋 Automatic Asana task creation
- 💬 Slack notifications
- 📑 Google Sheets lead tracking
- ⚡ Automated lead management process

---

# 🔄 Workflow

```text
New Lead
   ↓
Validate Lead Data
   ↓
Retrieve Lead Information
   ↓
AI Lead Analysis
   ↓
Lead Scoring
   ↓
Route Lead
   ├── High Priority → Sales Task
   ├── Medium Priority → Follow-up Task
   └── Low Priority → Nurture/Review
   ↓
Asana Task Creation
   ↓
Slack Notification
   ↓
Google Sheets Update
   ↓
Lead Follow-up
```

---

# 🛠 Technologies Used

- n8n
- OpenAI
- Google Sheets
- Slack
- Asana
- Webhooks
- JavaScript
- AI Agent

---

# 📂 Project Structure

```text
ai-lead-management/
│
├── README.md
├── LICENSE
├── workflow.json
└── screenshots/
    ├── workflow.png
    ├── AI_Lead.png
    ├── HR_approval.png
    ├── lead_score.png
    ├── slack_notification.png
    └── asana_task.png
```

---

# 📸 Workflow Screenshots

## 1. Complete Workflow

![Complete Workflow](screenshots/workflow.png)

---

## 2. AI Lead Analysis

![AI Lead Analysis](screenshots/AI_Lead.png)

---

## 3. HR Approval

![HR Approval](screenshots/HR_approval.png)

---

## 4. Lead Score

![Lead Score](screenshots/lead_score.png)

---

## 5. Slack Notification

![Slack Notification](screenshots/slack_notification.png)

---

## 6. Asana Task

![Asana Task](screenshots/asana_task.png)

---

# 🚀 How to Use

1. Download or clone this repository.
2. Import `workflow.json` into n8n.
3. Configure the required credentials.
4. Connect your Google Sheets account.
5. Configure OpenAI.
6. Connect Slack.
7. Connect Asana.
8. Update the required fields and conditions.
9. Execute the workflow.

---

# 🔐 Credentials

This repository does **not** contain private API keys, passwords, access tokens, or other sensitive credentials.

Before running the workflow, configure your own credentials in n8n.

---

# 📄 License

This project is licensed under the MIT License.

⭐ If you found this project useful, consider giving it a star!

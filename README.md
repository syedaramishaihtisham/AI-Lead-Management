# 🤖 AI Lead Management Automation

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-AI-green)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-blue)
![Slack](https://img.shields.io/badge/Slack-Notifications-purple)
![Asana](https://img.shields.io/badge/Asana-Task%20Management-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

An AI-powered lead management workflow built with **n8n**, **OpenAI**, **Google Sheets**, **Slack**, and **Asana** to automate lead processing, city-based sales assignment, task creation, and notifications.

---

# 📌 Overview

This workflow automates the lead management process from receiving a new lead to assigning it to the appropriate salesperson based on the lead's city.

The workflow validates incoming lead data, retrieves existing information from Google Sheets, uses an AI Agent to analyze the lead, and then routes the lead through different paths according to its city.

Each city-based path assigns the lead to the appropriate salesperson and automatically creates a follow-up task in Asana, sends a Slack notification, and records the lead information in Google Sheets.

This reduces manual lead assignment and helps ensure that leads are quickly directed to the correct salesperson.

---

# ✨ Features

- 🤖 AI-powered lead analysis
- ✅ Lead data validation
- 📊 Google Sheets lead management
- 🏙️ City-based lead routing
- 👤 Automatic salesperson assignment
- 📋 Automatic Asana task creation
- 💬 Slack notifications
- 📑 Automatic Google Sheets updates
- ⚡ Automated lead management workflow

---

# 🔄 Workflow

```text
New Lead
   ↓
Webhook
   ↓
Validate Lead Data
   ↓
Retrieve Lead Information
   ↓
AI Lead Analysis
   ↓
City-Based Routing
   ├── City Path → Assigned Salesperson
   ├── City Path → Assigned Salesperson
   └── City Path → Assigned Salesperson
            ↓
       Create Asana Task
            ↓
       Move/Update Task
            ↓
       Slack Notification
            ↓
       Google Sheets Update
            ↓
        Lead Follow-up
```

Each routing path is configured for a specific city and salesperson.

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
4. Connect Google Sheets.
5. Configure the OpenAI credentials.
6. Connect Slack.
7. Connect Asana.
8. Configure the city-based routing and salesperson assignments.
9. Update the required fields and conditions.
10. Execute the workflow.

---

# 🔐 Credentials

This repository does not contain private API keys, passwords, access tokens, or other sensitive credentials.

Configure your own credentials inside n8n before running the workflow.

---

# 📄 License

This project is licensed under the MIT License.

⭐ If you found this project useful, consider giving it a star!


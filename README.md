# n8n Enterprise Error Handler & Alerting Sub-Workflow

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 🎬 Demo

[**Watch the walkthrough**](./demo/walkthrough.mp4) — m39s showing a real run through this workflow, step by step.

<video src="./demo/walkthrough.mp4" controls width="100%"></video>

The video is rendered from the workflow JSON in this repo, so the graph on screen is the graph you import. Each node reports what it actually produced: the payload that arrives, and the result it emits.

---

## 📌 Overview & Business Value
Centralized error-handling sub-workflow capturing failed executions across all n8n workflows, posting formatted incident tracebacks to Slack, and logging to Sentry.

### 💡 Primary Use Case
> **n8n administrators requiring fault-tolerant error monitoring and immediate developer alerts.**

---

## ⚡ Workflow Visual Architecture
```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 160" width="100%">
    <rect width="100%" height="100%" fill="#0f172a" rx="10"/>
    <text x="20" y="35" fill="#38bdf8" font-family="sans-serif" font-size="14" font-weight="bold">n8n Enterprise Error Handler & Alerting Sub-Workflow</text>
    
      <g transform="translate(40, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Error Trigger</text>
      </g>
      <path d="M 150 102 L 170 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(170, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Stacktrace Formatter</text>
      </g>
      <path d="M 280 102 L 300 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(300, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Slack Incident Alert</text>
      </g>
      <path d="M 410 102 L 430 102" stroke="#64748b" stroke-width="2"/>
    
      <g transform="translate(430, 80)">
        <rect width="110" height="45" rx="6" fill="#1e293b" stroke="#38bdf8" stroke-width="1.5"/>
        <text x="55" y="26" fill="#f8fafc" font-family="sans-serif" font-size="10" font-weight="bold" text-anchor="middle">Sentry Logger</text>
      </g>
      
    
  </svg>
```

---

## 🛠️ Architecture & Node Breakdown

| Node Name | Function & Logic |
| :--- | :--- |
| **Error Trigger** | Automated step in processing pipeline. |
| **Stacktrace Formatter** | Automated step in processing pipeline. |
| **Slack Incident Alert** | Automated step in processing pipeline. |
| **Sentry Logger** | Automated step in processing pipeline. |

---

## 🚀 Setup & n8n Import Instructions
1. Import `workflows/n8n-error-handler-suite.json` into your n8n canvas.
2. Bind required credentials in n8n credentials manager.
3. Toggle workflow to **Active**.

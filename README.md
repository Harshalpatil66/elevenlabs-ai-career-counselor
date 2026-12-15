<div align="center">

# 🎙️ AI Career Counsellor

### ElevenLabs Conversational AI Voice Agent

**An AI-powered voice assistant for career guidance and course-related enquiries.**

[![ElevenLabs](https://img.shields.io/badge/Platform-ElevenLabs-black?style=flat-square)](https://elevenlabs.io/)
[![LLM](https://img.shields.io/badge/LLM-DeepSeek%20Flash%204.1-blue?style=flat-square)](#technology-stack)
[![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-orange?style=flat-square)](#technology-stack)
[![Project](https://img.shields.io/badge/Type-Portfolio%20Project-green?style=flat-square)](#project-overview)

[**▶ Try the AI Voice Agent**](https://elevenlabs.io/app/talk-to?agent_id=agent_5701m9trf9mkfprbcemfdjzp1yry)

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Agent Configuration](#-agent-configuration)
- [Conversation Workflow](#-conversation-workflow)
- [Knowledge Base](#-knowledge-base)
- [Dashboard and Analytics](#-dashboard-and-analytics)
- [Live Demo](#-live-demo)
- [Project Structure](#-project-structure)
- [Local Setup](#-local-setup)
- [Responsible AI](#-responsible-ai-and-limitations)
- [Learning Outcomes](#-learning-outcomes)
- [Developer](#-developer)

---

## 📌 Project Overview

**AI Career Counsellor** is an independent demonstration project developed using **ElevenLabs Conversational AI**.

The project explores how conversational voice AI can support career guidance and educational counselling through natural voice interactions.

The AI assistant is designed to understand users' educational backgrounds, skills, interests, and career goals. Based on the conversation and its configured knowledge base, it provides relevant career guidance and responds to course-related enquiries.

### Project Information

| Property | Details |
|---|---|
| Project Name | AI Career Counsellor |
| Organization Use Case | WS Cube Tech Career Counselling Scenario |
| Agent Role | AI Career Counsellor and Course Information Assistant |
| Platform | ElevenLabs Conversational AI |
| LLM Model | DeepSeek Flash 4.1 |
| Project Type | Independent Portfolio Demonstration |

## 🎯 Project Objectives

- Explore practical applications of Generative AI.
- Understand and implement ElevenLabs Conversational AI.
- Build and configure an AI-powered voice assistant.
- Integrate structured knowledge into a conversational agent.
- Apply prompt engineering to control agent behaviour.
- Design structured conversational workflows.
- Monitor agent interactions through dashboard analytics.

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎙️ Voice Interaction | Natural voice-based conversations with the AI assistant. |
| 🎯 Career Guidance | Understands educational backgrounds, skills, and career interests. |
| 📚 Knowledge Base Integration | Uses a structured PDF as a knowledge source. |
| 🎓 Course Enquiries | Handles demonstration enquiries about learning programs. |
| 📋 Admission Guidance | Provides information about admission and enrolment processes. |
| 🌐 Language Detection | Uses the configured language-detection capability. |
| 🤝 Human Handoff Guidelines | Identifies enquiries that may require human assistance. |
| 📊 Conversation Analytics | Monitors conversation metrics through the ElevenLabs dashboard. |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ElevenLabs Conversational AI | Voice agent development and conversation management |
| DeepSeek Flash 4.1 | Large Language Model |
| ElevenLabs Knowledge Base | Knowledge integration |
| Prompt Engineering | Agent instructions and conversational behaviour |
| PDF | Structured knowledge-base document |
| HTML | Website structure |
| CSS | Website styling and responsive design |
| JavaScript | Frontend interactions |

## ⚙️ Agent Configuration

The following configuration details were recorded during the agent setup.

| Component | Configuration |
|---|---|
| LLM | DeepSeek Flash 4.1 |
| Selected Voice | Viraj warm energetic and lively |
| Text-to-Speech Model | V3 Conversational |
| Speech Recognition | Scribe V3 Light |
| Audio Input | PCM 16000 Hz |
| Audio Output | PCM 16000 Hz |
| Configured Tools | End Conversation, Detect Language |

> **Configuration Note:** The system prompt and knowledge-base document identify the assistant as Harsh, while the initial greeting and selected voice use Viraj. This identity difference should be resolved before final publication.

## 🔄 Conversation Workflow

The documented conversation follows three main stages.

### 1. Greeting and Profile Discovery

- Welcomes the user.
- Understands educational background.
- Explores skills and interests.
- Identifies career goals and guidance requirements.

### 2. Career Guidance and Course Recommendation

- Understands the user's learning requirements.
- Identifies possible skill gaps.
- Provides relevant general guidance.
- Discusses suitable learning-program categories.

### 3. Lead Qualification and Handoff Guidance

- Understands the user's level of interest.
- Requests contact information only with consent.
- Guides the user towards a human admissions counsellor when appropriate.

**Note:** The documented configured tools are End Conversation and Detect Language. A direct human-transfer tool is not documented as configured.

## 🧠 Knowledge Base

A structured **8-page demonstration knowledge-base PDF** was prepared and integrated with the ElevenLabs agent.

📄 **[View Knowledge Base PDF](knowledge-base/WS_Cube_Tech_AI_Career_Counsellor_Knowledge_Base.pdf)**

### Topics Covered

1. Refund Policy
2. Terms and Conditions
3. Certificate Policy
4. Class Recordings and Learning Access
5. Admission and Enrolment Process
6. Placement Support and Career Assistance
7. General AI Assistant Guidelines
8. Human Handoff and Escalation
9. Knowledge Base Completion Checklist
10. Additional Recommended Knowledge

The document also establishes response boundaries to reduce unsupported claims and protect user privacy.

> **Knowledge Base Disclaimer:** This is a demonstration reference document. Its institutional policy details are not established as officially verified WS Cube Tech policies.

## 📊 Dashboard and Analytics

The ElevenLabs dashboard provides conversation monitoring and analytics.

### Analysis Dashboard

![Analysis Dashboard](assets/analysis-dashboard.png)

### Conversation History and Testing

![Conversation History](assets/conversation-history.png)

These screenshots document the agent's evaluation criteria, data collection configuration, and conversation testing history.

### Initial Testing Snapshot

| Metric | Result |
|---|---:|
| Total Conversations | 3 |
| Success Rate | 66.7% |
| Sentiment | 33.3% |
| Reporting Period | Last 7 Days |

### Dashboard Screenshot

![ElevenLabs Agent Dashboard](assets/dashboard-screenshot.png)

> These figures represent an initial testing snapshot, not long-term performance results.

## 🔗 Live Demo

Experience the AI Career Counsellor through the public ElevenLabs voice interface.

<p align="center">

[**🎙️ Launch AI Career Counsellor**](https://elevenlabs.io/app/talk-to?agent_id=agent_5701m9trf9mkfprbcemfdjzp1yry)

</p>

An internet connection and microphone permission may be required.

## 📁 Project Structure

```text
elevenlabs-ai-career-counsellor/
│
├── README.md
├── index.html
│
├── assets/
│   └── dashboard-screenshot.png
│
├── agent-config/
│   ├── README.md
│   ├── agent-overview.md
│   ├── system-prompt.md
│   ├── model-and-first-message.md
│   ├── voice-settings.md
│   ├── speech-recognition.md
│   ├── conversation-flow.md
│   ├── tools.md
│   ├── knowledge-base.md
│   └── conversation-behaviour.md
│
└── knowledge-base/
    └── WS_Cube_Tech_AI_Career_Counsellor_Knowledge_Base.pdf
```

> Ensure that the screenshot and PDF filenames match the actual files in your repository.

## 💻 Local Setup

The repository includes a static HTML demonstration website.

### Prerequisites

- Visual Studio Code
- Modern web browser
- Live Server extension
- Internet connection

### Installation and Execution

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html`.
4. Right-click and select **Open with Live Server**.
5. The website will open in your default browser.

Example local address:

`http://127.0.0.1:5500/`

The website and the hosted ElevenLabs voice agent are separate parts of this demonstration.

## 🛡️ Responsible AI and Limitations

The agent follows defined response boundaries:

- Must not guarantee jobs, salaries, admissions, or placements.
- Must not invent course fees, durations, or institutional policies.
- Must request contact details only with user consent.
- Must never request passwords, OTPs, or payment PINs.
- Must distinguish general guidance from verified institutional information.
- Must not claim an automated human transfer unless a transfer integration is configured.

## 📚 Learning Outcomes

Through this project, I explored:

- AI voice-agent configuration.
- Conversational prompt engineering.
- Knowledge-base preparation and integration.
- Voice-based human-computer interaction.
- Speech recognition and text-to-speech configuration.
- Conversational workflow design.
- Agent testing and dashboard analytics.
- Responsible AI and response guardrails.

---

## 👨‍💻 Developer

### Harshal Patil

**Diploma in Computer Technology**

Aspiring Data Analyst | Generative AI Enthusiast

**GitHub:** [Harshalpatil66](https://github.com/Harshalpatil66)

---

## ⚠️ Disclaimer

This is an independent educational and portfolio demonstration inspired by a career counselling use case. It is not an official WS Cube Tech product and is not endorsed by WS Cube Tech.

The knowledge-base PDF is a demonstration document and does not represent officially verified WS Cube Tech institutional policies.

All institutional information, including course details, fees, refunds, certificates, and placement-related policies, should be verified through official sources.

---

<div align="center">

**⭐ Explore the demo and share your feedback!**

</div>

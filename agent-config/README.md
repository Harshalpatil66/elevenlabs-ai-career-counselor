<div align="center">

# 🎙️ AI Agent Configuration

### ElevenLabs Conversational AI | Technical Documentation

**Configuration reference, agent behaviour, voice settings, conversation workflow, and system instructions.**

[![Platform](https://img.shields.io/badge/Platform-ElevenLabs-111827?style=flat-square)](https://elevenlabs.io/)
[![LLM](https://img.shields.io/badge/LLM-DeepSeek%20Flash%204.1-blue?style=flat-square)](../README.md)
[![Documentation](https://img.shields.io/badge/Documentation-Agent%20Configuration-7C3AED?style=flat-square)](#-documentation-structure)
[![Project](https://img.shields.io/badge/Project-AI%20Career%20Counsellor-green?style=flat-square)](../README.md)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Agent Information](#-agent-information)
- [Configuration Architecture](#-configuration-architecture)
- [Documentation Structure](#-documentation-structure)
- [System Prompt](#-system-prompt)
- [Model and First Message](#-model-and-first-message)
- [Voice Configuration](#-voice-configuration)
- [Speech Recognition](#-speech-recognition)
- [Conversation Workflow](#-conversation-workflow)
- [Configured Tools](#-configured-tools)
- [Knowledge Base](#-knowledge-base)
- [Conversation Behaviour](#-conversation-behaviour)
- [Important Configuration Notes](#-important-configuration-notes)
- [Developer](#-developer)

---

## 📌 Overview

This directory contains the technical documentation of the **AI Career Counsellor voice agent**, developed and configured using **ElevenLabs Conversational AI**.

It documents the agent's configuration, system instructions, language behaviour, voice settings, speech recognition, conversation workflow, and available tools.

The purpose of this documentation is to maintain a structured reference of the agent's setup and make its configuration easier to understand, review, and maintain.

## 🤖 Agent Information

| Property | Configuration |
|---|---|
| Agent Name | AI Career Counsellor |
| Agent ID | `agent_5701m9trf9mkfprbcemfdjzp1yry` |
| Platform | ElevenLabs Conversational AI |
| Use Case | WS Cube Tech Career Counselling Scenario |
| Configured LLM | DeepSeek Flash 4.1 |
| Selected Voice | Viraj warm energetic and lively |
| TTS Model | V3 Conversational |
| Speech Recognition | Scribe V3 Light |

### Agent Responsibilities

The agent is designed to:

- Understand users' educational backgrounds.
- Identify interests, skills, and career goals.
- Provide general career guidance.
- Respond to demonstration course-related enquiries.
- Follow configured knowledge-base instructions.
- Identify situations that may require human assistance.

## ⚙️ Configuration Architecture

The agent configuration is documented through separate Markdown files.

Each file focuses on a specific component of the conversational AI system.

The documentation covers:

1. Agent overview and purpose.
2. System prompt and instructions.
3. LLM configuration and initial greeting.
4. Voice and text-to-speech settings.
5. Speech recognition and audio input.
6. Conversation workflow.
7. Configured tools.
8. Knowledge-base integration.
9. Conversation behaviour settings.

## 📂 Documentation Structure

| File | Description |
|---|---|
| `README.md` | Overview of the agent configuration documentation. |
| `agent-overview.md` | Agent identity, purpose, environment, and responsibilities. |
| `system-prompt.md` | System instructions, personality, goals, and guardrails. |
| `model-and-first-message.md` | LLM configuration and initial greeting. |
| `voice-settings.md` | Selected voice and text-to-speech configuration. |
| `speech-recognition.md` | Speech recognition and audio input settings. |
| `conversation-flow.md` | Main stages of the counselling conversation. |
| `tools.md` | Configured tools and their purposes. |
| `knowledge-base.md` | Knowledge-base integration and documentation. |
| `conversation-behaviour.md` | Conversation behaviour and response settings. |

## 🧠 System Prompt

The system prompt defines how the AI assistant behaves during conversations.

It establishes the agent's:

- Role and identity.
- Personality and communication style.
- Conversational environment.
- Career counselling objectives.
- Course recommendation approach.
- Lead qualification guidelines.
- Privacy and response guardrails.

The assistant is instructed to maintain a warm, professional, and empathetic communication style.

It is also guided to keep responses concise, ask one question at a time, and adapt to Hindi or Hinglish conversations where appropriate.

**Detailed documentation:** `system-prompt.md`

## 🧩 Model and First Message

This section documents the language model configuration and the initial greeting presented when a conversation begins.

| Parameter | Recorded Value |
|---|---|
| LLM | DeepSeek Flash 4.1 |
| Initial Greeting | Hi! I'm Viraj, your AI career assistant at Wscube Tech. Welcome! how can I help you today? |

**Detailed documentation:** `model-and-first-message.md`

## 🔊 Voice Configuration

The voice configuration controls how the assistant sounds during conversations.

| Parameter | Configuration |
|---|---|
| Selected Voice | Viraj warm energetic and lively |
| TTS Model | V3 Conversational |
| Output Audio | PCM 16000 Hz |
| Expressive Mode | Appeared enabled in the configuration screenshot |
| Phoneme Rules | Appeared enabled in the configuration screenshot |
| Text Normalisation | System prompt |

**Note:** Expressive Mode and phoneme-rule settings were recorded from the configuration view and should be rechecked in the live dashboard.

**Detailed documentation:** `voice-settings.md`

## 🎤 Speech Recognition

Speech recognition allows the agent to process incoming user audio and convert spoken input into text for conversational processing.

| Parameter | Configuration |
|---|---|
| ASR Model | Scribe V3 Light |
| Input Audio Format | PCM 16000 Hz |

**Detailed documentation:** `speech-recognition.md`

## 🔄 Conversation Workflow

The documented conversation is divided into three primary stages.

### 1. Greeting and Profile Discovery

- Welcome the user.
- Understand their educational background.
- Identify interests and career goals.
- Discover their guidance requirements.

### 2. Career Guidance and Course Recommendation

- Understand the user's learning needs.
- Identify possible skill gaps.
- Provide relevant general guidance.
- Discuss suitable learning programs.

### 3. Lead Qualification and Handoff

- Understand the user's interest level.
- Request contact information with consent.
- Guide the user towards a human admissions counsellor when necessary.

**Detailed documentation:** `conversation-flow.md`

## 🔧 Configured Tools

The following tools are documented as configured in the ElevenLabs agent.

| Tool | Purpose |
|---|---|
| End Conversation | Allows the agent to end the conversation. |
| Detect Language | Supports language detection during interaction. |

**Configuration limitation:** A direct human-transfer or callback tool is not documented as configured.

**Detailed documentation:** `tools.md`

## 📚 Knowledge Base

The agent uses a structured PDF knowledge-base document prepared for the career counselling demonstration.

The reference document covers:

- Refund policy.
- Terms and conditions.
- Certificate policy.
- Class recordings and learning access.
- Admission and enrolment.
- Placement support and career assistance.
- General assistant guidelines.
- Human handoff and escalation.

The knowledge base also defines response boundaries intended to reduce unsupported claims and protect user privacy.

> The knowledge-base document is a demonstration reference, not an officially verified WS Cube Tech policy document.

**Detailed documentation:** `knowledge-base.md`

## 💬 Conversation Behaviour

The following conversational behaviour settings were recorded:

| Setting | Configuration |
|---|---|
| Eagerness | Normal |
| Silence Patience | Auto |
| Speculative Turn | On |

The system prompt also guides the assistant to:

- Keep responses concise.
- Ask one question at a time.
- Maintain a professional and empathetic tone.
- Adapt to the user's language.
- Avoid unsupported claims.

**Detailed documentation:** `conversation-behaviour.md`

## ⚠️ Important Configuration Notes

### 1. Agent Identity Consistency

There is an identity difference in the current configuration:

| Component | Name |
|---|---|
| System Prompt | Harsh |
| Knowledge Base | Harsh |
| Initial Greeting | Viraj |
| Selected Voice | Viraj |

This difference should be resolved so that the agent's identity remains consistent throughout the conversation.

### 2. Institutional Information

- Do not invent course fees or durations.
- Do not guarantee placements, jobs, or salaries.
- Do not present unverified policies as official information.
- Direct users to official sources for confirmation.

### 3. Privacy and Contact Information

- Request contact information only with user consent.
- Never request passwords, OTPs, or payment PINs.
- Do not claim that a callback or human transfer has been completed unless the system confirms it.

### 4. Configuration Accuracy

This directory documents recorded configuration details. Settings that were not confirmed should be verified in the ElevenLabs dashboard before being treated as final.

## 👨‍💻 Developer

**Harshal Patil**

Diploma in Computer Technology

Aspiring Data Analyst | Generative AI Enthusiast

**GitHub:** [Harshalpatil66](https://github.com/Harshalpatil66)

---

## 📌 Documentation Disclaimer

This documentation describes an independent educational and portfolio demonstration built using ElevenLabs Conversational AI.

It is not official WS Cube Tech documentation and does not imply institutional endorsement.

Configuration details may change as the voice agent is updated.

---

<div align="center">

**AI Career Counsellor | Agent Configuration Documentation**

*Documenting the design and configuration of a conversational AI voice agent.*

</div>

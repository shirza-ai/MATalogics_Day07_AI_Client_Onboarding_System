# MATalogics_Day07_AI_Client_Onboarding_System
# Day 07 – AI Client Onboarding System

## Project Overview

An end-to-end AI-powered client onboarding automation system developed as part of the MATalogics AI Automation Internship – Day 07.

The system uses a conversational AI voice agent, LIZA, to collect client requirements, classify service requests, prioritize leads based on budget, automatically create database records and notify the team.

## Technologies Used

- **VAPI:** AI voice agent and client information collection
- **n8n:** Workflow automation and production webhook integration
- **Google Gemini AI:** Service classification, project summaries and recommended next actions
- **Airtable:** Client database management
- **Notion:** Automated client project creation
- **Slack:** Intelligent priority-based team notifications

## Workflow Architecture

Client → VAPI → n8n Webhook → Validation → AI Classification → Airtable → Notion → Slack

## Business Rules

| Budget (PKR) | Priority |
|---|---|
| 500,000 and above | 🔴 HIGH |
| 200,000–499,999 | 🟡 MEDIUM |
| Below 200,000 | 🟢 LOW |

## Production Testing Results

| Client | Company | Budget (PKR) | Priority | Status |
|---|---|---:|---|---|
| Ali | Kebabjees Restaurant | 600,000 | HIGH | Successful |
| Sara | Bright Academy | 350,000 | MEDIUM | Successful |
| Nimra | Hyperstar Grocery Store | 100,000 | LOW | Successful |

All three production voice calls were successfully executed, with corresponding Airtable records, Notion project pages and Slack notifications generated automatically.

## Security and Configuration Management

The VAPI configuration files have been sanitized for public distribution. Live webhook URLs, credential identifiers and account-specific tool references have been replaced with placeholders to protect sensitive information.

The original system prompts, model configurations, request schemas and automation logic remain intact. Users replicating this project must configure their own credentials and endpoints.

## Repository Contents

- **01 – n8n Workflow JSON:** Complete end-to-end client onboarding automation workflow.
- **02 – Execution Evidence PDF:** Comprehensive documentation, configuration screenshots and successful production testing results.
- **03 – VAPI Agent Configuration JSON (Public):** Voice agent configuration, system prompt, conversational rules and model settings.
- **04 – VAPI Tool Request Configuration JSON (Public):** API request configuration, HTTP method and structured request body schema.
- **README.md:** Project overview, workflow architecture, business rules, testing results and security practices.

## Project Status

Successfully implemented, published and tested using the production webhook.

## Submitted By

**Shirza Shahjahan**

**Submitted To:** Sir Ahmad Tahir

**Program:** MATalogics AI Automation Internship – Day 07







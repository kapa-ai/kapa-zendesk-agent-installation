# Kapa Zendesk Agent

A Zendesk Support sidebar app that puts a knowledge-base-grounded AI assistant next to every ticket. Support agents can ask follow-up questions, draft replies grounded in your connected documentation, and summarise tickets for handoff, all without leaving the Zendesk Agent Workspace.

The app is powered by the [Kapa Agent SDK](https://docs.kapa.ai/dev/agent/) and the Zendesk Apps Framework. Drafts are staged into the Zendesk composer for human review before they reach the customer, the agent always clicks Submit.

For a full feature overview, see the [Zendesk Agent docs](https://docs.kapa.ai/integrations/zendesk-agent).

|              Main Screen               |             Conversational             |     Inserting into Ticket Composer     |
| :------------------------------------: | :------------------------------------: | :------------------------------------: |
| <img width="476" height="742" alt="1" src="https://github.com/user-attachments/assets/a8c05ebc-5933-433c-b9c2-32b5b8c08af4" /> | <img width="469" height="742" alt="2" src="https://github.com/user-attachments/assets/a3a9e315-6116-486f-a26d-4e28139dd8d1" /> | <img width="474" height="742" alt="3" src="https://github.com/user-attachments/assets/f6528e24-8ddd-4d1c-8b2b-6504289eba86" /> |

## Requirements

- A Zendesk Suite Growth (or higher) or Support Professional plan with the Agent Workspace enabled
- A Kapa account with an Zendesk Agent integration (Dashboard → Integrations → Zendesk Agent)

## Installation

The app is distributed as a Zendesk private app.

1. **Download the latest release** from the [Releases page](https://github.com/kapa-ai/kapa-zendesk-agent-installation/releases). Grab the `kapa-zendesk-agent-vX.Y.Z.zip` asset.

   <img width="895" height="104" alt="4" src="https://github.com/user-attachments/assets/815a39bd-5c06-498a-99b9-091078426f42" />


2. **Open Zendesk Admin Center** → Apps and Integrations → Zendesk Support Apps → Private Apps.

   <img width="877" height="589" alt="5" src="https://github.com/user-attachments/assets/570b0890-b8dd-4cee-b9cb-a0c45883d896" />


3. **Click Upload Private App**, give it a name, and upload the `.zip` you downloaded.

   <img width="1088" height="598" alt="6" src="https://github.com/user-attachments/assets/8f59c93d-6b40-4930-b923-83c1ff05c94b" />


4. **Configure the required parameters** (API Key, Project ID, and Integration ID — all from the Kapa Dashboard).

   <img width="1194" height="840" alt="7" src="https://github.com/user-attachments/assets/64521aa4-2b5d-49f7-9102-7b974f549046" />


## Configuration parameters

| Parameter        | Secure | Required | Where to find it                                                                                          |
| ---------------- | :----: | :------: | --------------------------------------------------------------------------------------------------------- |
| `api_key`        |   ✓    |    ✓     | Kapa Dashboard → API Keys → Add new API key → Copy API key                                                |
| `project_id`     |        |    ✓     | Kapa Dashboard → User profile (bottom left) → Settings → Project → Copy project ID                       |
| `integration_id` |        |    ✓     | Kapa Dashboard → Integrations → Add new integration → Zendesk Agent → Copy integration ID                |

## What it does

- **Reads the ticket you're on.** Subject, status, priority, tags, the full comment thread, and the requester's recent ticket history are available to the assistant without you pasting anything.
- **Answers from your docs.** Connected via Kapa, with source citations rendered inline.
- **Drafts replies.** "Draft a reply" produces a polished, source-grounded response and shows it inline on a preview card. One click inserts it into the public-reply composer; another click discards it. Nothing reaches the customer until you Submit.
- **Summarises tickets.** "Summarize this ticket" generates a handoff note (customer ask, recent messages, status, unresolved items) and stages it as an internal note for the next agent.
- **Theme-aware.** The chat follows your OS light/dark preference.
- **Per-seat usage tracking.** Each agent's email and Zendesk user ID are passed to Kapa so analytics and entitlement work on a per-seat basis.

## Support

Questions, bugs, or feature requests? Email support@kapa.ai.

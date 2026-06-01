# Kapa Zendesk Agent

A Zendesk Support sidebar app that puts a knowledge-base-grounded AI assistant next to every ticket. Support agents can ask follow-up questions, draft replies grounded in your connected documentation, and summarise tickets for handoff, all without leaving the Zendesk Agent Workspace.

The app is powered by the [Kapa Agent SDK](https://docs.kapa.ai/dev/agent/) and the Zendesk Apps Framework. Drafts are staged into the Zendesk composer for human review before they reach the customer, the agent always clicks Submit.

For a full feature overview, see the [Zendesk Agent docs](https://docs.kapa.ai/integrations/zendesk-agent).

|              Main Screen               |             Conversational             |     Inserting into Ticket Composer     |
| :------------------------------------: | :------------------------------------: | :------------------------------------: |
| <img width="540" alt="Main screen" src="https://github.com/user-attachments/assets/6f5dc5e8-2e00-42a5-8362-5aaf2743776a" /> | <img width="546" alt="Conversational" src="https://github.com/user-attachments/assets/e8e53fac-37e3-43ba-93bd-b72fb973d4f7" /> | <img width="541" alt="Inserting draft" src="https://github.com/user-attachments/assets/2d7a94bf-a930-4cde-812d-6c5b778dcb93" /> |

## Requirements

- A Zendesk Suite Growth (or higher) or Support Professional plan with the Agent Workspace enabled
- A Kapa account with an Zendesk Agent integration (Dashboard → Integrations → Zendesk Agent)

## Installation

The app is distributed as a Zendesk private app.

1. **Download the latest release** from the [Releases page](https://github.com/kapa-ai/kapa-zendesk-agent-installation/releases). Grab the `kapa-zendesk-agent-vX.Y.Z.zip` asset.

   <img width="895" alt="Releases page" src="https://github.com/user-attachments/assets/7a5fb2a6-ad3b-497e-a8f4-be6d0c679dce" />

2. **Open Zendesk Admin Center** → Apps and Integrations → Zendesk Support Apps → Private Apps.

   <img width="877" alt="Private apps" src="https://github.com/user-attachments/assets/5a320f6d-3589-479d-8410-da636679efe9" />

3. **Click Upload Private App**, give it a name, and upload the `.zip` you downloaded.

   <img width="1088" alt="Upload private app" src="https://github.com/user-attachments/assets/cf687e59-1f98-44bf-bbcc-d9d16ee1e256" />

4. **Configure the required parameters** (API Key, Project ID, and Integration ID — all from the Kapa Dashboard).

   <img width="1194" alt="Configure parameters" src="https://github.com/user-attachments/assets/daa1e94b-23d7-45a4-a337-9b4602d6f90d" />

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

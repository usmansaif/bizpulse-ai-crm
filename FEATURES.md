# BizPulse — Feature Reference

Complete breakdown of every feature in BizPulse. For a high-level overview, see [README.md](./README.md).

---

## Table of Contents

1. [Lead Discovery](#1-lead-discovery)
2. [Business CRM](#2-business-crm)
3. [Lead Workflow Automation](#3-lead-workflow-automation)
4. [Website Audit Engine](#4-website-audit-engine)
5. [Email Management](#5-email-management)
6. [WhatsApp AI Agent](#6-whatsapp-ai-agent)
7. [Reddit Research](#7-reddit-research)
8. [Demand Analyzer](#8-demand-analyzer)
9. [Internal Notes & Findings](#9-internal-notes--findings)
10. [AI Provider Configuration](#10-ai-provider-configuration)
11. [Outreach History Tracking](#11-outreach-history-tracking)
12. [Administration](#12-administration)

---

## 1. Lead Discovery

![New Search](./images/Google-Maps-Data-Seeder-New-Search.png)

BizPulse finds businesses for you. Enter a search query the way you'd describe your target market and the platform handles the rest.

### Bulk Search
- Enter any natural language query — e.g., *"dental clinics in Dubai"*, *"trucking companies in Texas"*, *"financial advisors in London"*
- Set how many results to collect
- Search runs in the background — no need to stay on the page
- Data collected per business: name, address, phone, email, website, owner name, category, and more

### Single Business Lookup
- Look up one specific business by name or location
- Onboards the business directly into your CRM instantly
- Useful for targeted outreach to a specific prospect

### Search History
- All previous searches are saved
- Re-run any past search with a single click

---

## 2. Business CRM

![Businesses Listing](./images/Businesses-Listing.png)

Every lead you collect lives in the BizPulse CRM — enriched, scored, and organized.

### Business List View
- See all your prospects in one place
- Search by name, city, phone, or email
- Filter by workflow status, label, city, or qualification score
- Visual score bars for at-a-glance prioritization

### Business Profile

![Business Details](./images/Business-Details.png)

Each business has a full profile page with tabbed sections:

- **Business Profile** — all contact and location details, inline editable
- **Lead Timeline** — full history of every automated action taken
- **Outreach History** — all emails sent, organized by outreach type
- **WhatsApp** — the full AI-managed conversation thread
- **Notes** — internal research findings and action items

### Qualification Scoring
- Every business receives an AI-generated score from 0 to 100
- Score is based on audit results across security, performance, and SEO
- Scores update automatically as audits complete
- Use the score to set a minimum threshold for which leads enter your workflow

### Status & Labels
- Track each business through its lifecycle: Pending, Active, Paused, Awaiting Response, Completed
- Add custom labels to segment and organize your pipeline
- Shortlist high-priority prospects for focused attention

---

## 3. Lead Workflow Automation

![Business Workflow](./images/Business-Workflow.png)
![Lead Workflow Settings](./images/Lead-Workflow-Settings.png)

The workflow engine is the core of BizPulse. It runs automatically on a daily schedule and takes each qualified lead through a full outreach sequence without any manual input.

### How It Works
1. The platform selects qualified businesses from your CRM each day based on your configured limits and score threshold
2. Each business is audited automatically — security, performance, and SEO
3. The AI writes a personalized cold email using the real findings from the audit
4. The email is sent, and follow-up messages are scheduled automatically
5. If the business replies at any point, the workflow pauses and flags it for your attention
6. You step in, handle the conversation, and close the deal

### Configuration Options
- Daily lead volume — how many businesses to process per day
- Minimum qualification score — only leads above your threshold enter the workflow
- Which audit types to run per lead
- Follow-up timing — configure the interval between each follow-up
- Daily report — receive a summary email at a scheduled time each day

### Human Takeover
- When a lead replies, the workflow automatically pauses
- The dashboard flags it with an "Action Needed" badge
- You review, respond, and decide whether to continue, pause, or close the lead

---

## 4. Website Audit Engine

BizPulse audits each prospect's website before any outreach. The findings become the foundation of every AI-generated email — making your outreach feel researched and specific, not generic.

### Mail Security Audit
- Checks whether the business's email infrastructure is properly configured
- Identifies deliverability vulnerabilities
- Produces a risk score and detailed findings

### HTTP Security Audit
- Tests SSL certificate validity
- Checks for missing or misconfigured security headers
- Scores overall web security posture

### Performance Audit
- Measures page load speed and user experience metrics
- Based on industry-standard performance benchmarks
- Highlights specific areas that are slowing the site down

### SEO Audit
- Reviews on-page SEO fundamentals — meta tags, structure, mobile readiness
- Identifies missing elements that affect search visibility
- Produces a score and specific recommendations

### Audit Reports
- Full report stored per business per audit type
- Viewable anytime from the business profile
- Findings are passed to the AI to generate personalized outreach

---

## 5. Email Management

![Inbox](./images/Inbox.png)
![Email Compose](./images/Email-Compose.png)

A complete email workspace built into BizPulse — no need to switch between tabs or tools.

### Multiple Email Accounts
- Connect as many sending and receiving email accounts as needed
- Each account syncs automatically
- Set a default account for outgoing mail or choose per email
- Test any account connection directly from settings

### Inbox & Folders
- View all incoming emails across connected accounts
- Folders: Inbox, Sent, Drafts, Spam, Trash
- Full-text search across all emails
- Mark as read, flag for follow-up, or delete

### AI Email Composer

![Email Compose Preview](./images/Email-Compose-Preview.png)

- Write emails with a full rich-text HTML editor
- Preview the final rendered email before sending
- Use **Compose by AI** to generate a full personalized email in one click
- Dynamic placeholders insert the right business details automatically — name, owner, city, website, phone, address, and more
- Save as draft and send later

### Auto-Reply Rules
- Set up rules that automatically respond to inbound emails matching specific conditions
- Visual condition builder — define rules using fields like subject line, sender, or body content
- Combine multiple conditions with AND/OR logic
- No coding or configuration files required

### Follow-Up Sequences
- Build multi-step follow-up chains
- Configure the delay between each step
- Personalize subject lines and body content per step
- Enable or disable any sequence independently

### Email Analytics & Logs
- Track emails sent, received, replied, bounced, and auto-replied
- Time-series activity charts
- Full sync and activity log viewer

---

## 6. WhatsApp AI Agent

![WhatsApp AI Agent Inbox](./images/WhatsApp-AI-Agent-Inbox.png)
![Business WhatsApp Conversation](./images/Business-Whatsapp-AI-Agent.png)

BizPulse includes a built-in AI agent that manages WhatsApp conversations on your behalf — around the clock.

### How It Works
- Connect your WhatsApp Business account via the official Meta API
- When a contact messages you, the AI agent reads the full conversation history and responds in your defined persona
- The agent handles service inquiries, follow-up questions, and general messages naturally
- Every message is tagged with a sentiment label so you always know the tone of the conversation

### Your AI Persona
- Define the agent's name, role, tone, and behavior in the settings
- The agent speaks consistently in your voice across every conversation
- You are in full control of how the agent represents you

### Manual Override
- Step into any conversation at any time and reply as yourself
- The agent steps aside and resumes automatically when you're done

### WhatsApp AI Inbox
- Centralized view of every AI-managed conversation
- See last message, date, and conversation status at a glance
- Search across all contacts and threads

### Per-Business Integration
- Every WhatsApp thread is linked directly to the business's CRM profile
- Open any business and jump straight to their WhatsApp conversation
- AI-suggested replies available when you want to draft a human response

---

## 7. Reddit Research

BizPulse can monitor Reddit communities to surface real pain points relevant to your target market.

### Research Queries
- Define search queries targeting specific communities and keywords
- Run analysis on demand
- Manage multiple active research queries simultaneously

### Pain Point Detection
- Automatically identifies posts and comments expressing frustration, complaints, feature requests, or pricing concerns
- Categorizes findings by type and assigns a severity score
- Infers the industry and geography of each post

### Research Dashboard
- Browse all detected pain points in a filterable view
- Filter by category, severity, industry, region, and date
- Each finding links back to the original source

---

## 8. Demand Analyzer

BizPulse can analyze market demand data to help you identify the most valuable opportunities before you invest in outreach.

### What It Analyzes
- Service demand trends over time
- Budget ranges and pricing in your target market
- Geographic distribution of demand
- High-opportunity niches based on volume and value

### Dashboard
- Visual charts and trend lines
- Filter by date range, budget, location, and keywords
- Detailed view per data point

---

## 9. Internal Notes & Findings

![Business Internal Notes](./images/Business-Internal-Notes.png)

Every business profile includes a dedicated space for your research and thinking.

### Findings
- Rich-text editor for documenting everything you learn about a prospect
- Record audit context, competitor details, or any relevant discovery
- Persistent — never lost when a workflow changes status

### Action Notes
- Separate plain-text field for next steps and action items
- Quick reference for what needs to happen before the next touchpoint

---

## 10. AI Provider Configuration

![LLM Settings](./images/LLM-Settings.png)

BizPulse gives you full control over which AI powers your platform.

### Supported Providers
- **Google Gemini**
- **OpenAI** (ChatGPT)
- **Anthropic Claude**

### How to Switch
- Select your preferred provider from a dropdown in settings
- Enter your API key for that provider
- Choose a specific model or type any custom model name
- The change applies immediately across all AI features

### What AI Powers
- Cold email generation
- WhatsApp agent replies
- Auto-reply composition
- Audit summaries
- Follow-up message writing

---

## 11. Outreach History Tracking

![Business Outreach](./images/Business-Outreach.png)

Every email sent to a business is logged and accessible from that business's profile.

- View all outreach in chronological order
- Organized by type — initial cold email, follow-up 1, follow-up 2, follow-up 3, manual
- Expand any email to read the full subject and body
- See exactly when each message was sent and from which account
- Last contacted timestamp displayed on every business card

---

## 12. Administration

### Email Accounts & Sending
- Connect and manage sending email accounts
- Configure system-wide notification email settings
- Set up admin alerts for replies, bounces, and daily summaries

### Integrations
- Google Maps API for lead discovery
- Google PageSpeed for performance audits
- Meta WhatsApp Business API for the AI agent
- AI provider of your choice (Gemini, OpenAI, or Claude)

### Security & Access
- User management with role-based access
- IP blocking for unauthorized access attempts
- Database backup with one-click export

### Help & Logs
- Built-in searchable help documentation
- AI agent activity logs
- Email send and sync logs
- Full audit trail of system activity

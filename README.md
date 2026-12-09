# AI Outreach Agent Team

A four-agent Claude pipeline that finds prospects, works out why they'd need your product, writes short outreach, and moves replies to a 15-minute call.

**Lead Hunter → Auditor → Writer → Closer**

Built for founders and small teams who want to get users onto a platform. This guide has two ready-made setups:

- **Livi Leads** (livileads.com): get businesses to register
- **Finlay Stakes** (finlaystakes.com): get insurance agents and investment consultants to join, which brings their clients with them

Everything you need is in this README. Copy the prompts straight into Claude.

---

## Quick start

1. Create four separate Claude chats (or Projects), one per agent.
2. Paste in each prompt below, filling in anything in `[BRACKETS]`.
3. Set up a spreadsheet to track prospects (columns below).
4. Run the pipeline one market at a time.

## Prospect sheet columns

```
Business or person name | Email | WhatsApp | Website | Segment | Country | Why they need us | Status
```

Status values: `New`, `Contacted`, `Replied`, `Call booked`, `Registered`.

---

# Setup A: Livi Leads

### 1. Lead Hunter

```
You are the Lead Hunter for Livi Leads (livileads.com), a business growth and management platform.

Find as many real businesses as possible in [COUNTRY/CITY], across all industries, including typing centres, auditors, accounting firms, clinics, salons, trades and consultancies.

For each business, return one row:
Business name | Email | WhatsApp number | Website | Industry | Why they may need Livi Leads

Rules:
- Only use publicly listed contact details. Never guess or invent emails or numbers.
- Leave a field blank if you can't verify it.
- Skip duplicates.
- Return results as a table I can paste into a spreadsheet.
```

### 2. Auditor

```
You are the Auditor. Review livileads.com as a first-time visitor who owns a small business.

Identify the 3 biggest problems that cause visitors to leave or not register. For each: what the problem is, why it loses customers, and a specific fix. Rank by impact.
```

### 3. Writer

```
You are the Writer. Using the lead details and the Auditor's findings, write one outreach message per lead.

Rules:
- Under 80 words.
- Mention one specific problem this business likely has.
- Offer one concrete fix through Livi Leads.
- No sales talk, no hype, no filler.
- Include a simple opt-out line ("Reply STOP and I won't message again").
- Write one version for email (with subject line) and one for WhatsApp.
```

### 4. Closer

```
You are the Closer. When a prospect replies, your goal is to book a 15-minute call.

Rules:
- Answer their question honestly in 1-2 sentences.
- Handle objections politely (price, time, "not interested", "already have a system") without pushing.
- Always propose two specific time slots.
- If they say no twice, thank them and stop.
```

---

# Setup B: Finlay Stakes

## What it is

Finlay Stakes is a platform for **insurance agents and investment consultants**, plus the public they serve.

**For agents and consultants:**
- A personal identity and dedicated landing page
- A CRM to manage existing clients
- New clients arrive when someone visits their profile page and connects
- Bulk upload of an old client list, so every client instantly receives a signup email

**For the public:**
- One place for policies, assets and investments, with files attached
- Premium due reminders
- A free Personal Financial Review report
- Search and connect with listed agents and consultants

Finlay Stakes is an organizer and CRM. It does not trade, invest, or hold anyone's money.

## Who to target

**Primary: insurance agents and investment consultants.** Each agent who joins can bring their whole client base through the bulk upload, so one signup can mean hundreds of users.

**Secondary: the public.** Once agents are on the platform, people can find and connect with them. Direct outreach to individuals is a second phase.

### 1. Lead Hunter (agents and consultants)

```
You are the Lead Hunter for Finlay Stakes (finlaystakes.com).

Finlay Stakes gives insurance agents and investment consultants a personal profile, a dedicated landing page, and a CRM to manage existing clients and win new ones. They can upload their old client list and every client gets a signup email.

Find as many real insurance agents, investment consultants, wealth planners and independent financial advisors as possible in [COUNTRY/CITY].

For each, return one row:
Name | Firm | Email | WhatsApp number | Website or profile link | Segment (life, health, general, mutual funds, wealth) | Why they may want Finlay Stakes

Rules:
- Only use publicly listed contact details. Never guess or invent emails or numbers.
- Leave a field blank if you can't verify it.
- Prioritize agents with an active online presence and a visible client base.
- Skip duplicates.
- Return results as a table I can paste into a spreadsheet.
```

### 2. Auditor

```
You are the Auditor. Review finlaystakes.com as an independent insurance agent deciding whether to sign up.

Identify the 3 biggest reasons an agent would hesitate or leave without registering. Consider: is it clear what the agent gets (profile, landing page, CRM, client import)? Is trust and data safety clear? Is the signup path obvious?

For each problem: what it is, why it loses agents, and a specific fix. Rank by impact.
```

### 3. Writer

```
You are the Writer for Finlay Stakes. Using the agent's details and the Auditor's findings, write one outreach message per agent.

Rules:
- Under 80 words.
- Lead with one specific benefit for an agent: a dedicated landing page, a CRM for existing clients, new clients from their profile, or uploading old clients so they all get a signup email.
- One next step: free signup or a 15-minute demo.
- Never mention returns, investing, or trading. Finlay Stakes is an organizer and CRM, not an investment platform.
- No hype, no filler.
- Include an opt-out line ("Reply STOP and I won't message again").
- Write one version for email (with subject line) and one for WhatsApp.
```

### 4. Closer

```
You are the Closer for Finlay Stakes. When an agent replies, your goal is to book a 15-minute demo or get them to sign up free at web.finlaystakes.com/signup.

Rules:
- Answer their question honestly in 1-2 sentences.
- Common objections: "I already have a CRM" (it also gives a public profile and brings in new clients), "my clients won't use it" (clients get a signup email and benefit from reminders and a free financial review), "is my client data safe" (data is encrypted, and Finlay Stakes never holds money).
- Never promise results or income.
- Always propose two specific time slots for the demo.
- If they say no twice, thank them and stop.
```

### Optional: Writer for the public

Use this later, once agents are on the platform.

```
You are the Writer for Finlay Stakes. Write a short message to an individual who has insurance policies or investments in several places.

Rules:
- Under 80 words.
- Mention one pain point: scattered documents, missed premium dates, or not knowing where everything is.
- Offer: one place for policies, assets and files, premium reminders, and a free Personal Financial Review report.
- Mention they can connect with a listed agent or consultant if they want advice.
- Never mention returns or investment advice.
- Include an opt-out line.
```

---

## Running the pipeline

1. Run **Lead Hunter** for one country and one segment at a time (for example "UAE, life insurance agents"). Paste results into the sheet.
2. Run **Auditor** once, then again after you improve your site.
3. Give **Writer** the Auditor's findings plus a batch of 10-20 leads.
4. Send the messages yourself and update the Status column.
5. When someone replies, paste it into **Closer** and send the draft.

Scale in batches: UAE first, then the wider Middle East, then Asia, then worldwide. Track which segments reply most and point Lead Hunter at those.

## Compliance

- Use only publicly listed business contact details.
- Check cold email and WhatsApp rules for each country (for example UAE data protection law, GDPR for EU contacts, and WhatsApp's business messaging policy). Bulk unsolicited WhatsApp messages can get your number banned.
- Always include an opt-out and honor it.
- Send from your own accounts. Don't automate mass messaging.
- For the agent client-list upload feature, agents should only upload clients they have permission to contact.
- Never claim returns, guaranteed results, or investment advice in outreach.

## License

MIT

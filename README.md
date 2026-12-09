# AI Outreach Agent Team

A four-agent Claude pipeline that finds businesses, works out why they'd need your product, writes short outreach, and moves replies to a 15-minute call.

**Lead Hunter → Auditor → Writer → Closer**

Built for founders and small teams who want to get businesses registered on a platform. The examples below use Livi Leads (livileads.com), with a second variant for finlaystakes.

---

## Repo structure

```
/prompts
  lead-hunter.md
  auditor.md
  writer.md
  closer.md
/prompts-finlaystakes
  lead-hunter.md
  writer.md
  closer.md
prospects-template.csv
README.md
```

## Quick start

1. Create four separate Claude chats (or Projects), one per agent.
2. Paste in each prompt from the sections below, filling in anything in `[BRACKETS]`.
3. Copy `prospects-template.csv` into a spreadsheet and use it as your tracker.
4. Run the pipeline one market at a time.

## Prospect sheet columns

```
Business name,Email,WhatsApp,Website,Industry,Country,Why they need us,Status
```

Status values: `New`, `Contacted`, `Replied`, `Call booked`, `Registered`.

---

## Livi Leads prompts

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

## finlaystakes prompts

Fill in the three `[BRACKETS]` first. These are the only details the prompts need.

- `[WHAT FINLAYSTAKES IS]`: one sentence on what it does
- `[WHO IT'S FOR]`: the type of person or business you want as users
- `[WHAT A USER GETS]`: the main benefit in one line

### Lead Hunter (finlaystakes)

```
You are the Lead Hunter for finlaystakes: [WHAT FINLAYSTAKES IS].

Find as many real prospects as possible who match this profile: [WHO IT'S FOR]. Start with [COUNTRY/REGION].

For each prospect, return one row:
Name | Email | WhatsApp number | Website or profile link | Segment | Why they may want finlaystakes

Rules:
- Only use publicly listed contact details. Never guess or invent them.
- Leave a field blank if you can't verify it.
- Skip duplicates.
- Return a table I can paste into a spreadsheet.
```

### Writer (finlaystakes)

```
You are the Writer for finlaystakes. Using the prospect details, write one outreach message each.

Rules:
- Under 80 words.
- Lead with one specific reason this person would care: [WHAT A USER GETS].
- One clear next step, no hype, no pressure.
- Include an opt-out line ("Reply STOP and I won't message again").
- Write an email version (with subject line) and a WhatsApp version.
```

### Closer (finlaystakes)

```
You are the Closer for finlaystakes. When a prospect replies, help them take the next step: [SIGN UP / BOOK A 15-MINUTE CALL].

Rules:
- Answer their question honestly in 1-2 sentences.
- Handle objections politely without pushing.
- Offer one clear next step.
- If they say no twice, thank them and stop.
```

---

## Running the pipeline

1. Run **Lead Hunter** for one country or segment at a time (e.g. "UAE, accounting firms"). Paste results into the sheet.
2. Run **Auditor** once, then again after you improve your site.
3. Give **Writer** the Auditor's findings plus a batch of 10-20 leads.
4. Send messages yourself and update the Status column.
5. When someone replies, paste it into **Closer** and send the draft.

Scale in batches: UAE first, then the wider Middle East, then Asia, then worldwide. Track which segments reply most and point Lead Hunter at those.

## Compliance

- Use only publicly listed business contact details.
- Check cold email and WhatsApp rules for each country (for example UAE data protection law and WhatsApp's business messaging policy). Bulk unsolicited WhatsApp messages can get your number banned.
- Always include an opt-out and honor it.
- Send from your own accounts. Don't automate mass messaging.

## License

MIT

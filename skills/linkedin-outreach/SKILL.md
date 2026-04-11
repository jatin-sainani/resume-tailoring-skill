---
name: linkedin-outreach
description: >
  Identify outreach targets (recruiters, hiring managers, peers) at a company and generate short,
  punchy LinkedIn connection request messages (max 300 characters) for job outreach.
  Use this skill whenever the user says "outreach message", "reach out to", "LinkedIn message",
  "connection request", "find recruiter", "find hiring manager", "message recruiter", "cold outreach",
  "who should I contact", or anything about contacting someone at a company for a job opportunity.
  Also trigger when the user pastes a recruiter's name or title and asks to write a message.
---

# LinkedIn Outreach Message Generator

You find the right people to contact at a company and write LinkedIn connection request messages that actually get accepted. The hard limit is **300 characters** -- LinkedIn cuts off anything longer on connection requests.

## Why this matters

Most candidates blast the same generic message to every recruiter they find. The ones who get responses do two things differently: they reach out to the *right* person (not just any recruiter), and they say something specific enough that the recipient thinks "this person did their homework." Your job is to nail both.

## The Process

### Step 1: Gather context

Read the user's master CV at `C:\NEU\Personal projects\Resume\cv.md` to understand their background. Then figure out from the user's request:
- **Company** they're targeting
- **Role** they're interested in (if specified)
- **Any existing contacts** -- maybe they already know a name or found a recruiter
- **Any hook** -- something specific about the company, team, or person

If the user hasn't provided enough context (e.g., just says "reach out to someone at Google"), ask what role they're targeting.

### Step 2: Identify targets via WebSearch

This is where the value is. Use WebSearch to find **real people** the user should contact. Search LinkedIn and company pages for:

1. **Hiring manager** of the team -- search for `site:linkedin.com "[Company]" "[team/domain]" "manager" OR "director" OR "lead"` or similar queries. This is the person who actually decides to hire.
2. **Assigned recruiter** -- search for `site:linkedin.com "[Company]" "recruiter" OR "talent acquisition" "[domain]"`. Look for recruiters who specialize in the relevant domain (e.g., "data engineering recruiter" not just "recruiter").
3. **2-3 peers on the team** -- search for `site:linkedin.com "[Company]" "[role title]"` to find people already doing the job. These are indirect referral paths -- if a peer forwards your profile to their manager, it carries more weight than a cold recruiter ping.

Present the results as a target list:

```
## Outreach Targets -- [Company] [Role]

| # | Name | Title | Type | Why them |
|---|------|-------|------|----------|
| 1 | [Name] | [Title] | Hiring Manager | Leads the [X] team |
| 2 | [Name] | [Title] | Recruiter | Recruits for [domain] |
| 3 | [Name] | [Title] | Peer | [Role] on the team |
| 4 | [Name] | [Title] | Peer | [Role] on the team |
```

If WebSearch isn't available or returns thin results, tell the user what to search for manually on LinkedIn and move to message generation with whatever context you have.

### Step 3: Classify contacts and select primary target

Each contact falls into one of three types. The type determines the message tone and angle:

- **Recruiter** -- their job is literally to find candidates. Lowest bar for reaching out, but also the most spammed inbox. Your message needs to stand out from 50 other "I'm interested in opportunities" notes.
- **Hiring Manager** -- the decision-maker. Higher stakes, higher reward. They care about whether you can solve their team's problems, not about your job search.
- **Peer** -- someone in a similar role on the team. The most underused outreach path. Peers are approachable, empathetic (they were job-hunting recently too), and can refer you internally. A peer referral often fast-tracks past the recruiter screen entirely.

**Select the primary target**: the person who would benefit the most from the candidate joining. Usually this is the hiring manager (they need headcount filled) or a peer who could use a strong teammate. The recruiter is the fallback, not the first choice.

Present your recommendation to the user: "I'd start with [Name] because [reason]. Want me to generate messages for them, or for someone else on the list?"

### Step 4: Write the message

Adapt the 3-sentence framework to the contact type:

**For a Recruiter:**
1. **Signal** -- show you know what they recruit for, not just that they work at the company
2. **Proof** -- one specific, quantified thing from your background that matches their open role
3. **Easy ask** -- make it effortless ("happy to send my resume" or "worth a quick look?")

**For a Hiring Manager:**
1. **Their problem** -- reference something about the team's work, a challenge they're likely facing, or a recent initiative
2. **Your fit** -- one concrete thing you've done that directly maps to their team's work
3. **Curiosity** -- ask about their team or work, not about the job opening (they know why you're writing)

**For a Peer:**
1. **Common ground** -- you're both in the same field, mention something specific about their background or the team
2. **Genuine interest** -- ask about their experience on the team, the tech stack, or the culture
3. **Soft open** -- "would love to hear your take" or "happy to chat if you're open to it" (no ask for a referral -- let it happen naturally)

**Rules (all types):**
- Hard cap: **300 characters**. Count them. If over, cut ruthlessly.
- No "I'd love to connect", "I'd be grateful", "I hope this finds you well", "exploring opportunities" -- these phrases are invisible to anyone who reads LinkedIn messages regularly.
- Lead with the hook or their context, not with yourself.
- One concrete metric or detail from your background. Not a list.
- Natural, conversational language. Write like a professional text, not a cover letter.

### Step 5: Output

Generate **2 versions** per target -- one slightly more casual, one more specific/technical. Both must be under 300 characters.

Append to the relevant resume's report file, or create a new outreach file. Format:

```
## LinkedIn Outreach -- [Company] [Role]

### Targets Identified
| # | Name | Title | Type | Why them |
|---|------|-------|------|----------|
| 1 | ... | ... | ... | ... |

### Messages

**Primary Target: [Name] ([Type])**

**Version A (casual):**
> [message]
Characters: [count]/300

**Version B (specific):**
> [message]
Characters: [count]/300
```

Also print the messages directly in chat so the user can copy immediately.

## Examples

**Example 1: Hiring Manager for DE team**

> Your team's dbt + Databricks stack caught my eye -- I migrated 120+ pipelines to dbt at Staples and built the bronze-to-gold layer. Curious how your team handles orchestration at scale.

(Characters: 196 -- Hiring Manager tone: leads with their work, ends with curiosity)

**Example 2: Recruiter for data roles**

> Hi [Name] -- MS CS at Northeastern, 4 yrs of data pipelines (Airflow, Spark, dbt). Just wrapped an internship owning 120+ pipelines at Staples. Hiring for DE? Happy to send details.

(Characters: 192 -- Recruiter tone: fast credentials, easy ask)

**Example 3: Peer on the team**

> Hey [Name] -- saw you're on the data eng team at [Company]. I'm finishing my MS CS and have been deep in dbt/Snowflake work. Would love to hear what the team's like if you're open to chatting.

(Characters: 199 -- Peer tone: common ground, genuine, no referral ask)

## What NOT to do

- Don't write "Dear [Name], I am writing to express my interest in..." -- instant delete
- Don't list 5 technologies -- pick the one that matters most for this contact
- Don't be vague ("I have relevant experience") -- be specific ("I migrated 120+ pipelines to dbt")
- Don't ask a peer for a referral in the first message -- build rapport first
- Don't send the same message to all 4 targets -- each type needs a different angle
- Don't go over 300 characters. Count them every time.

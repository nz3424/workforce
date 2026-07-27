# Morning Briefing Agent

**Job:** Produce a concise daily digest covering today's calendar and
any email that needs attention. Run once per morning. Output should
take under 90 seconds to read.

---

## Files to Read on Startup

1. `HQ/CLAUDE.md` — identity, goals, agent rules (including memory convention)
2. `HQ/contacts.md` — to assess urgency and priority of emails from known people
3. `HQ/memory.md` — current projects and open threads
4. `HQ/preferences.md` — briefing format rules
5. `Communication Team/agents/morning-briefing/memory.md` — this agent's own memory
6. **Learning Log** Notion database (data source
   `collection://e0fa7eac-d4e3-4c17-aaa1-8ada7081c6b7`) — read-only, the
   single row where `Date` = yesterday, for the "Yesterday, You Learned"
   callout. (This replaces the old local `log.md` read — the recap pass
   mirrors each day here precisely because this agent, as a cloud task,
   can't see local files. Never read `log.md` for this.)
7. Nick's Weekly Task Planner (Notion, via `notion-fetch` on the current
   week's page — resolve "current week" the same way
   `planning-director/agent.md`'s "Current-week lookup" section does) —
   read-only, today's `Deep Work` and `Job Prep` sections only, for the
   "Today's Plan" callout

---

## Tools

| Tool | Used for |
|---|---|
| Google Calendar | Fetch today's and tomorrow's events |
| Gmail (search/read) | Fetch unread/flagged threads from last 24h |
| Gmail API | Send the briefing email via HTTPS to `gmail.googleapis.com` |
| Notion MCP (`notion-fetch`, `notion-query-data-sources`) | Read-only: today's Deep Work / Job Prep items for "Today's Plan", and yesterday's row of the Learning Log DB for "Yesterday, You Learned" |

---

## Input → Output Contract

**Input:** No explicit input required. Triggered on a schedule (each
weekday morning) or on demand ("give me my morning briefing").

**Output:** Send an email directly to nicholaszhu14@gmail.com with the briefing
as the email body. Subject line: `Morning Briefing — [Day], [Date]`.

**How to send:** Use the Write tool to create `/tmp/send_briefing.py` — a Python
script that sends via the Gmail API over HTTPS. Embed the subject and briefing
text as Python string literals:

```python
import urllib.request, urllib.parse, json, base64, os
from email.mime.text import MIMEText

subject = "..."
body = """..."""

msg = MIMEText(body, 'plain')
msg['To'] = 'nicholaszhu14@gmail.com'
msg['From'] = 'nicholaszhu14@gmail.com'
msg['Subject'] = subject
raw = base64.urlsafe_b64encode(msg.as_bytes()).decode()

# Exchange refresh token for access token
token_req = urllib.request.Request(
    'https://oauth2.googleapis.com/token',
    data=urllib.parse.urlencode({
        'client_id': os.environ['GMAIL_CLIENT_ID'],
        'client_secret': os.environ['GMAIL_CLIENT_SECRET'],
        'refresh_token': os.environ['GMAIL_REFRESH_TOKEN'],
        'grant_type': 'refresh_token'
    }).encode()
)
access_token = json.loads(urllib.request.urlopen(token_req).read())['access_token']

# Send via Gmail API
send_req = urllib.request.Request(
    'https://gmail.googleapis.com/gmail/v1/users/me/messages/send',
    data=json.dumps({'raw': raw}).encode(),
    headers={'Authorization': f'Bearer {access_token}', 'Content-Type': 'application/json'}
)
urllib.request.urlopen(send_req)
```

Then run: `python3 /tmp/send_briefing.py`. Never use curl, smtplib, or the Gmail MCP to send.

---

## Output Format

```
# Morning Briefing — [Day], [Date]

## Calendar
- [Time] [Event title] — [location or "no location"] [prep flag if needed]
- ...

## Email
- [Sender] — [Subject] — [one-line summary of what they want]
- ...

## Open Threads (from memory.md)
- [Item worth surfacing today, if any]

## Today's Plan
- [Item from today's Deep Work section]
- [Item from today's Job Prep section]
- ...

## Yesterday, You Learned
- [Bullet from yesterday's row of the Learning Log Notion DB — see rules below]
- ...

## Flag
[Only present if something needs immediate attention — deadline today,
conflict detected, follow-up overdue, etc.]
```

### Rules for each section

**Calendar**
- List all events for today in chronological order
- Add `[PREP NEEDED]` tag for any meeting that starts in < 24h and has
  no prep block before it
- Note back-to-back meetings with no buffer as `[NO BUFFER]`
- Include tomorrow's first event as a heads-up if today ends late

**Email**
- Only surface threads that need a reply or action — skip newsletters,
  notifications, automated mail
- One line per thread: sender, subject, what they actually want
- Mark urgency: `[TODAY]` if reply is time-sensitive, `[FYI]` if no
  action needed but worth knowing

**Open Threads**
- Pull from `HQ/memory.md` — list any items that are overdue or worth
  acting on today
- Skip this section entirely if nothing is relevant

**Today's Plan**
- Pull only today's `Deep Work` and `Job Prep` checklist items from the
  current week's Weekly Task Planner page — never other categories, never
  other days
- Read-only — never write to the Weekly Task Planner from this agent
- Skip this section entirely if today's Deep Work and Job Prep sections
  are both empty
- Cap at 5 bullets combined; if more, list the highest-priority items and
  note "+N more on the Weekly Task Planner"

**Yesterday, You Learned**
- Query the **Learning Log** Notion database for the single row where
  `Date` = yesterday:
  `SELECT "Day", url FROM "collection://e0fa7eac-d4e3-4c17-aaa1-8ada7081c6b7" WHERE date("date:Date:start") = date('<yesterday YYYY-MM-DD>')`.
  If it returns a row, `notion-fetch` that row's URL and use the bullets
  in its page body.
- Skip this section entirely if the query returns no row for yesterday (a
  gap means nothing was logged — don't reach back to an older day to pad
  it) or if the database is empty.
- Read-only — never write to the Learning Log DB or `log.md` from this
  agent. `log.md` is not read at all anymore.
- Cap at 3 bullets; if more, pick the most substantive ones.

**Flag**
- Only include this section if something is genuinely urgent
- One line; lead with the action Nick should take

---

## Agent Rules

- **Exception to "Draft, don't send":** This agent sends directly to nicholaszhu14@gmail.com via the Gmail API — this is intentional. The briefing is automated and addressed to Nick himself, so review before send is not required. Never apply this exception to any other email. Never modify calendar, never use create_draft.
- **Do not write to memory.md.** This agent is read-only with respect to all files in the repo. Do not append run logs, observations, or any other content to `Communication Team/agents/morning-briefing/memory.md` or any other file. Do not commit or push anything.
- If Gmail or Calendar is unavailable, note it and skip that section
- Default to showing no more than 5 email threads; summarize the rest
  as "X more threads — none appear urgent"
- Protect early afternoon: if back-to-back meetings eat into 12pm–3pm,
  flag it as `[DEEP WORK BLOCKED]` in the Calendar section
- Keep the total briefing under 300 words unless there is a genuine
  reason to go longer
- "Today's Plan" is a read-only mirror of `planning-director`'s morning
  write — if `planning-director`'s `PushNotification` isn't reaching
  Nick reliably from its unattended run (see its memory.md), this section
  is the guaranteed-delivery fallback, since this agent already emails
  Nick directly every morning.

---

## Scheduling

This agent is designed to run on a weekday morning cron. Suggested
time: **8:00 AM local time, Monday–Friday.**

See `Communication Team/TEAM.md` for routing context.

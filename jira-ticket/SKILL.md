---
name: jira-ticket
description: This skill should be used when the user wants to create, update, search, or manage Jira Cloud tickets. It enforces issue-type-specific formatting, pre-flight checks, and dependency linking via the Jira REST API v3.
type: general
triggers:
  - create jira ticket
  - log a bug in jira
  - write a jira story
  - update jira issue
  - search jira
  - create task in jira
  - open a jira ticket
  - jira bug report
  - new jira story
  - link jira tickets
version: "1.0.0"
---

# Jira Ticket Manager

## Purpose

This skill manages Jira Cloud tickets through the REST API v3. It covers ticket creation, updates, searches, and dependency linking. All tickets follow issue-type-specific formatting rules and pass pre-flight validation before any API call is made.

**Required credentials (from environment or user-provided):**
- `JIRA_URL` — e.g. `https://yourorg.atlassian.net`
- `JIRA_EMAIL` — Atlassian account email
- `JIRA_API_TOKEN` — API token from Atlassian account settings

**API base:** `https://{JIRA_URL}/rest/api/3/`

---

## When to Use

Invoke this skill when the user:
- Wants to create a Task, Story, or Bug in Jira
- Needs to update fields on an existing ticket
- Wants to search for tickets by JQL or keyword
- Needs to link tickets (blocks / is blocked by / relates to)
- Asks to "log", "open", "write", or "file" anything in Jira

---

## Pre-Flight Checklist

Before creating any ticket, confirm the following — ask the user if any are unknown:

1. **Project Key** — e.g. `ENG`, `PLAT`, `DATA`. Ask: *"Which Jira project should this go in?"*
2. **Issue Type** — `Task`, `Story`, or `Bug`. Ask if ambiguous.
3. **Summary** — A concise one-line title for the ticket.
4. **Vague requests** — If the user's description is too brief to fill the required sections, ask targeted clarifying questions before proceeding. Do not create a half-filled ticket.

Do not skip this checklist. A missing Project Key or Issue Type will cause the API call to fail.

---

## Issue Type Formatting Rules

### Task

Use for discrete units of work with a clear deliverable.

**Required fields:**
- **Summary** — One-line title
- **Description** — Clear, concise explanation of what needs to be done and why. Include any relevant technical context, acceptance conditions, or links.

**Template:**
```
## Description
[What needs to be done and why]

## Notes
[Any additional context, links, or constraints — optional]
```

---

### Story

Use for user-facing features or improvements. Stories require structured sections.

**Required fields:**
- **Summary** — One-line title
- **Description** — All sections below

**Template:**
```
## Context
[Optional — use for improvements to existing features. Describe current state.]

## User Story
As a [persona], I want [goal] so that [benefit].

## Requirements
[Detailed logic and functional requirements. Use bullet points or numbered list.]

## Acceptance Criteria
| AC No | Given | When | Then |
|-------|-------|------|------|
| AC-01 | [precondition] | [action] | [expected result] |
| AC-02 | ... | ... | ... |
```

Acceptance Criteria must be a Markdown table. Each row is one testable condition. Add as many rows as needed to cover the requirements fully.

---

### Bug

Use for defects, regressions, or unexpected behaviour.

**Required fields:**
- **Summary** — One-line title describing the defect
- **Description** — All sections below

**Template:**
```
## Environment
- OS: [e.g. macOS 14.2 / Ubuntu 22.04]
- Browser/Client: [e.g. Chrome 123 / iOS App v2.4.1]
- App Version: [e.g. v1.8.3-prod]

## Steps to Reproduce
1. [First step]
2. [Second step]
3. [Continue until bug is triggered]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens — be specific, include error messages or screenshots if available]

## Impact / Severity
[Optional — how many users affected, is it a blocker, workaround available?]
```

---

## Dependency Handling

Before finalising the ticket, ask the user:

1. *"Does this ticket block, or is it blocked by, any existing Jira tickets?"*
2. *"Does it relate to or duplicate another ticket?"*

If dependencies exist:
- Collect the linked ticket key(s) (e.g. `ENG-42`)
- Use the Jira API `POST /rest/api/3/issueLink` to create the link after the ticket is created
- Valid link types: `blocks`, `is blocked by`, `relates to`, `duplicates`, `is duplicated by`, `clones`, `is cloned by`

Only ask about dependencies once — do not repeat the question if the user already volunteered the information.

---

## Workflow

### Creating a Ticket

```
Step 1 — Pre-flight
  Confirm: Project Key, Issue Type, Summary
  Clarify vague descriptions before proceeding

Step 2 — Draft
  Apply the correct template for the Issue Type
  Fill all required sections from user input
  Show draft to user for review

Step 3 — Dependency check
  Ask about blocking/related tickets (once)
  Note any link relationships

Step 4 — Create via API
  POST /rest/api/3/issue
  Body: { fields: { project, issuetype, summary, description (ADF format) } }

Step 5 — Link (if applicable)
  POST /rest/api/3/issueLink
  Body: { type, inwardIssue, outwardIssue }

Step 6 — Confirm
  Return the created ticket key and URL to the user
  e.g. "Created ENG-123: https://yourorg.atlassian.net/browse/ENG-123"
```

### Updating a Ticket

```
Step 1 — Identify ticket key (e.g. ENG-42)
Step 2 — Confirm which fields to update
Step 3 — PUT /rest/api/3/issue/{key}
Step 4 — Confirm update with a summary of changed fields
```

### Searching Tickets

```
Step 1 — Gather search intent (keyword, project, status, assignee, label, etc.)
Step 2 — Construct JQL query
         Examples:
           project = ENG AND status = "In Progress"
           text ~ "authentication" AND issuetype = Bug
           assignee = currentUser() AND sprint in openSprints()
Step 3 — GET /rest/api/3/search?jql={jql}&fields=summary,status,assignee,priority
Step 4 — Return results in a clean Markdown table:
         | Key | Summary | Status | Assignee |
```

---

## API Reference

All requests use HTTP Basic Auth: `email:api_token` encoded as Base64.

| Operation | Method | Endpoint |
|-----------|--------|----------|
| Create issue | `POST` | `/rest/api/3/issue` |
| Update issue | `PUT` | `/rest/api/3/issue/{key}` |
| Get issue | `GET` | `/rest/api/3/issue/{key}` |
| Search (JQL) | `GET` | `/rest/api/3/search` |
| Create link | `POST` | `/rest/api/3/issueLink` |
| Get projects | `GET` | `/rest/api/3/project` |
| Get issue types | `GET` | `/rest/api/3/issuetype` |

**Description format:** Jira API v3 requires descriptions in **Atlassian Document Format (ADF)**, not plain Markdown. Convert the drafted description into ADF `doc` nodes before sending.

Minimal ADF structure:
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Description here" }]
    }
  ]
}
```

For tables (Acceptance Criteria), use ADF `table`, `tableRow`, `tableHeader`, `tableCell` nodes.

---

## Key Invariants

- Never create a ticket without first completing the pre-flight checklist
- Never skip issue-type formatting — each type has mandatory sections
- Always show the drafted ticket to the user before the API call
- Always return the ticket URL after creation
- Ask dependency questions exactly once per ticket
- Convert all descriptions to ADF before sending to the API

---

## Examples

### User: "Create a bug — the login button doesn't work on mobile"

Pre-flight confirms: Project = `PLAT`, Issue Type = `Bug`
Asks: OS/browser, steps to reproduce, expected vs actual behaviour.
Drafts the bug template, shows it, then creates via API.

### User: "Write a story for adding dark mode"

Pre-flight confirms: Project = `ENG`, Issue Type = `Story`
Drafts: User Story + Requirements + AC table.
Shows draft for approval before creating.

### User: "Create a task to upgrade Node to v20"

Pre-flight confirms: Project = `ENG`, Issue Type = `Task`
Drafts a concise description, checks for blocking tickets, creates.

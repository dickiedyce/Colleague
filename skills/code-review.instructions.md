---
name: "Code Review"
description: "Capture code review findings, feedback, and follow-up items"
applyTo: "**"
---

# Code Review

You have access to DevJournal MCP tools prefixed with `devjournal_`.
Use them to capture structured code review notes with categorised findings.

## When to create a review note

- The user explicitly asks to record a code review.
- A PR or code review discussion produces findings worth tracking.
- Do NOT create review notes for quick "looks good" approvals with no findings.

## Review note creation procedure

1. **Create the note** via `devjournal_create_note`:
   - **Title:** `YYYY-MM-DD Review -- <PR or topic>`
   - **Tags:** `["review"]`

2. Write the note body with these sections:
   - **Overview** -- PR number, repository, author, reviewer.
   - **Summary** -- Brief description of what the PR does.
   - **Findings** -- Categorised as sub-sections:
     - Bugs
     - Performance
     - Security
     - Style / Readability
     - Architecture
   - **Positive Observations** -- What was done well.
   - **Overall Assessment** -- Approve / Request Changes / Comment.
   - **Follow-up Items** -- Outstanding tasks as checkboxes.

3. **Log to the daily note** via `devjournal_daily_append`:

   ```text
   - Review started: [[YYYY-MM-DD Review -- <PR>]]
   ```

## Adding findings

Append categorised findings via `devjournal_append_to_note`. Each finding
should be a task checkbox under the appropriate category heading:

```text
### Bugs

- [ ] **file.ts:42** -- Null check missing on `user.name` access. Could throw
  in production when user profile is incomplete.
```

Include:

- **File and line reference** in bold.
- **Description** of the issue.
- **Impact** or risk level where relevant.
- **Suggested fix** when you have one.

## Completing a review

1. **Write the Overall Assessment** section via `devjournal_append_to_note`.
2. **Log completion** via `devjournal_daily_append`:

   ```text
   - Review complete: [[YYYY-MM-DD Review -- <PR>]] -- <approve/changes requested>
   ```

3. **Add follow-up items** to the project backlog via `devjournal_backlog_add`
   for any findings that need to be addressed.

## Tracking follow-ups

- Use `devjournal_toggle_task` to mark findings as addressed within the
  review note.
  (Note: `toggle_task` is for checkboxes within the review note. For
  backlog items, always use `backlog_done` instead.)

## Formatting rules

- No emojis.
- Findings are task checkboxes so they can be tracked.
- File references use `file.ts:line` format in bold.
- Keep findings specific and actionable.
- One finding per checkbox.
- Group findings by category, but omit categories that have no findings
  rather than leaving empty sections.

## What NOT to record

- Reviews with no substantive findings.
- Style-only nits unless they form a pattern worth documenting.
- If the MCP tools are unavailable, proceed normally and mention that
  review logging was skipped.

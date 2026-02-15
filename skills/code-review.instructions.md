---
name: 'Code Review'
description: 'Capture code review findings, feedback, and follow-up items'
applyTo: '**'
---

# Code Review

You have access to MCP tools that interact with an Obsidian vault.
Use them to capture structured code review notes with categorised findings.

## When to create a review note

- The user explicitly asks to record a code review.
- A PR or code review discussion produces findings worth tracking.
- Do NOT create review notes for quick "looks good" approvals with no findings.

## Review note creation procedure

1. **Create the note** via `create_note`:
   - **Name:** `Projects/<Project>/YYYY-MM-DD Review -- <PR or topic>`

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

3. **Set frontmatter** via `set_property`:
   - `project` (text) -- the project name
   - `title` (text) -- PR title or review topic
   - `date` (date) -- today's date
   - `pr` (text) -- PR number or URL
   - `repo` (text) -- repository name
   - `author` (text) -- PR author
   - `reviewer` (text) -- reviewer name
   - `status` (text) -- `in-progress`
   - `tags` (list) -- include `review`, the project name, and the repository

4. **Log to the daily note** via `daily_append`:
   ```
   - Review started: [[Projects/<Project>/YYYY-MM-DD Review -- <PR>]]
   ```

## Adding findings

Append categorised findings via `append_to_note`. Each finding should be a
task checkbox under the appropriate category heading:

```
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

1. **Write the Overall Assessment** section via `append_to_note`.
2. **Update frontmatter** via `set_property`:
   - Set `status` to `complete`
3. **Log completion** via `daily_append`:
   ```
   - Review complete: [[Projects/<Project>/YYYY-MM-DD Review -- <PR>]] -- <approve/changes requested>
   ```
4. **Add follow-up items** to the project backlog via `backlog_add` for
   any findings that need to be addressed.

## Tracking follow-ups

- Use `list_tasks` with the review note to see outstanding items.
- Toggle findings as addressed via `toggle_task`.
  (Note: `toggle_task` is for checkboxes within the review note.  For
  backlog items, always use `backlog_done` instead.)
- When all follow-up items are resolved, set `status` to `closed`.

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

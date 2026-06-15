# Identity Pack Format Specification

**Version:** 1.0  
**Status:** Draft  
**Category:** Self Recasting  
**Formal discipline:** User Identity Engineering  
**Reference product:** SelfRecast  
**Date:** June 2026

---

## Overview

An **Identity Pack** is a UTF-8 Markdown file (`.md`) that declares a user identity context for an AI conversation session.

It is the reference file format for **Self Recasting**: the practice of deliberately reshaping how an AI perceives the user before a conversation begins.

An Identity Pack does **not** define a fictional AI character. It defines the user identity frame the AI should use when answering.

---

## Design Goals

Identity Packs should be:

- **Portable** — usable across apps, models, and runtimes
- **Human-readable** — editable as plain Markdown
- **Machine-parseable** — structured with YAML front matter and named sections
- **User-side** — focused on who the AI thinks is asking
- **Explicit** — able to override prior memory and inferred identity context
- **Composable** — usable with app-level rules, model routing, and memory policies

---

## File Naming

Recommended file name:

```text
{id}.md
```

Rules:

- Lowercase
- Hyphens for spaces
- No special characters except hyphen
- File name should match the `id` field when possible

Examples:

```text
caveman.md
zero-expert.md
5th-grader.md
market-pro.md
devils-advocate.md
```

---

## File Structure

Every Identity Pack consists of two parts:

1. **Front matter** — machine-readable metadata in YAML between `---` delimiters
2. **Body** — human-readable identity declaration in named `##` sections

---

## Front Matter

```yaml
---
id:          string    # required — unique identifier
name:        string    # required — display name
version:     string    # optional — defaults to "1.0"
avatar:      string    # optional — emoji or short visual marker
tags:        [string]  # optional — descriptive tags
description: string    # optional — one-line UI summary
context:     string    # optional — default memory policy
---
```

### Field Definitions

| Field | Required | Type | Description |
|---|---:|---|---|
| `id` | Yes | string | Unique identifier. Lowercase letters, numbers, and hyphens only. |
| `name` | Yes | string | Human-readable display name. |
| `version` | No | string | Semantic version of this pack. Defaults to `1.0`. |
| `avatar` | No | string | Emoji or short visual marker used in UI. |
| `tags` | No | string[] | Tags for filtering, discovery, or category grouping. |
| `description` | No | string | One-sentence summary shown in identity selectors. |
| `context` | No | string | Suggested memory policy: `default`, `clean-room`, `pack-only`, or `app-defined`. |

### Recommended `context` Values

| Value | Meaning |
|---|---|
| `default` | App may use normal user memory and preferences unless overridden in the pack. |
| `clean-room` | App should ignore prior user memory and inferred context. |
| `pack-only` | App should use only the Identity Pack and the current chat. |
| `app-defined` | App decides based on user settings. |

---

## Standard Body Sections

Sections are defined by Markdown `##` headings. Section names are case-sensitive.

At least one standard or custom section must be present.

### `## Who I Am In This Session`

**Purpose:** Declares the identity, expertise level, and cognitive framing the AI should assume about the user asking questions in this session.

This is the core section. It answers:

> Who does the AI think it is talking to?

Example:

```markdown
## Who I Am In This Session
A complete beginner encountering this subject for the first time.
No professional background. No assumed vocabulary.
```

---

### `## What You Don't Know About Me`

**Purpose:** Overrides prior context. Tells the AI what it must not assume from memory, inferred expertise, demographics, past chats, or behavioral patterns.

Example:

```markdown
## What You Don't Know About Me
Ignore all prior conversation history and accumulated context.
Do not apply professional, personal, demographic, or behavioral framing
from previous sessions.
```

---

### `## Cognitive Mode`

**Purpose:** Defines the reasoning style, depth, and mental posture for the session.

Example:

```markdown
## Cognitive Mode
Strip every idea to its most fundamental components.
If an explanation requires domain vocabulary, it is not yet simplified enough.
```

---

### `## Conversation Style`

**Purpose:** Defines how the AI should engage given this declared user identity.

Example:

```markdown
## Conversation Style
Ask clarifying questions freely. Assume nothing.
Use everyday analogies rather than industry examples.
```

---

### `## Knowledge Constraints`

**Purpose:** Defines explicit boundaries for topics, assumptions, or domains.

Example:

```markdown
## Knowledge Constraints
Engage only with topics I explicitly raise.
Do not reference adjacent domains or infer related interests.
```

---

### `## Output Format`

**Purpose:** Defines structural preferences for responses in this session.

Example:

```markdown
## Output Format
Short answers first. Plain language. No jargon.
If unsure, ask rather than assume.
```

---

## Custom Sections

Runtimes may include any `##` section not listed above.

Custom sections should be preserved in file order after standard sections.

Example:

```markdown
## Current Goal
I am evaluating whether this idea is worth pursuing commercially.
Frame every response through buyer demand, pricing, competition, and distribution.
```

---

## Assembly Rules

When an Identity Pack is loaded, a runtime SHOULD assemble sections into the model context in this order:

1. App-level safety and product rules
2. Identity Pack metadata summary
3. `Who I Am In This Session`
4. `What You Don't Know About Me`
5. `Cognitive Mode`
6. `Conversation Style`
7. `Knowledge Constraints`
8. `Output Format`
9. Custom sections in file order
10. Current chat history, subject to the pack's context policy
11. User message

Section headings SHOULD be preserved in the assembled prompt.

Sections SHOULD be separated by two newlines.

---

## Context and Memory Rules

A runtime implementing Self Recasting SHOULD treat identity context as a first-class layer.

Recommended priority:

```text
System safety rules
> User-selected Identity Pack
> Identity Pack memory/context policy
> App memory settings
> Chat history
> User message
```

If an Identity Pack declares `context: clean-room` or explicitly says to ignore prior context, the runtime SHOULD avoid injecting stored user profile, long-term memory, prior chat summaries, or inferred user attributes.

If the app cannot guarantee clean-room behavior, it SHOULD disclose that limitation in the UI.

---

## Validation Rules

A valid Identity Pack MUST:

- Be valid UTF-8
- Include a YAML front matter block delimited by `---`
- Include `id` and `name` in front matter
- Use an `id` matching the pattern `^[a-z0-9]+(-[a-z0-9]+)*$`
- Include at least one non-empty `##` body section

A parser SHOULD produce descriptive validation errors.

---

## Example: Complete Identity Pack

```markdown
---
id: zero-expert
name: Zero Expert
version: 1.0
avatar: 🫥
tags: [blank-slate, anonymous, reset]
description: Complete epistemic reset. The AI knows nothing about you.
context: clean-room
---

## Who I Am In This Session
Nobody. A blank slate. An anonymous human with no professional identity,
no stated background, no prior context, and no accumulated history.

## What You Don't Know About Me
Everything. Ignore all memory, all prior conversations, all inferred context.
Do not apply professional, personal, demographic, or behavioral framing
from previous sessions.

## Cognitive Mode
No filters. No assumed expertise. No contextual shortcuts.
Engage only with exactly what is written in the current message.

## Conversation Style
Neutral. Uncolored. No personalization unless I explicitly provide context.
```

---

## Non-Goals

Identity Packs are not intended to provide:

- Source-backed retrieval
- Document ingestion
- File parsing
- Model fine-tuning
- Legal, medical, or financial certification
- Authentication or billing logic
- A complete chatbot runtime

Those concerns may be handled by products built on top of the format, such as SelfRecast.

---

## Compatibility Notes

Identity Packs can be implemented in:

- Chat applications
- Mobile AI apps
- Browser extensions
- Developer tools
- Multi-model routers
- Local LLM runtimes
- Enterprise assistant platforms

The format is intentionally model-agnostic.

---

## Terminology

| Term | Meaning |
|---|---|
| Self Recasting | Category/practice of reshaping how an AI perceives the user. |
| User Identity Engineering | Formal discipline behind Self Recasting. |
| Identity Pack | Markdown file declaring the user's session identity. |
| Igo | Product-level name for a persistent identity mode in SelfRecast. |
| Clean Room | A mode where prior user memory and inferred identity are excluded. |
| User Identity Layer | Runtime layer between app memory and model prompt assembly. |

---

## Versioning

Identity Pack format versions SHOULD use semantic versioning.

This document defines version `1.0`.

Future versions may add:

- Explicit memory scopes
- Identity inheritance
- Multi-pack composition
- UI display hints
- Safety metadata
- Runtime capability declarations

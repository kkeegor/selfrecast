# Self Recasting

> **Self Recasting** is the practice of deliberately reshaping how an AI perceives the user before a conversation begins.

**Category:** Self Recasting  
**Formal discipline:** User Identity Engineering  
**Reference product:** SelfRecast  
**Format:** Identity Pack (`.md`)  
**Coined by:** Igor Kozlovski, Atlanta — June 2026
**Website:** selfrecast.com

---

## One-Line Thesis

Prompt engineering controls what you ask.  
Context engineering controls what the AI knows.  
**Self Recasting controls who the AI thinks is asking.**

---

## The Problem

Every major AI assistant is moving toward deeper personalization: memory, preferences, profiles, past projects, inferred expertise, and long-running context.

The usual complaint is that AI forgets too much. It loses context mid-conversation. It cannot remember what you said last week.

But there is an opposite problem:

**AI that remembers too much can box you in.**

Once an AI system learns that you are a software engineer, founder, investor, parent, student, lawyer, artist, or domain expert, it may begin filtering future answers through that identity. Ask a naive question and it assumes you already know the basics. Ask for a wild idea and it responds with the grounded version of you it has already learned. Ask for a beginner explanation and it may still drag your prior expertise into the answer.

The user becomes trapped inside the AI's accumulated model of them.

This is not only a memory problem. It is an identity-context problem.

As AI systems get smarter and remember more, this problem becomes more important, not less. Users need a way to control the identity frame the AI applies before it answers.

---

## The New Question

Most AI work focuses on this side of the conversation:

```text
[Who the AI is]
```

That includes prompt engineering, system prompts, AI personas, agent roles, fine-tuning, retrieval, and tool use.

Self Recasting focuses on the other side:

```text
[Who the AI thinks the user is]
```

The neglected question is:

> **Who does the AI think it is talking to?**

That question changes everything. The same model, the same question, and the same available knowledge can produce a materially different answer depending on whether the AI believes it is speaking to:

- a complete beginner
- a domain expert
- a skeptical buyer
- a child
- an outsider
- a commercial operator
- someone with no prior history
- someone intentionally hiding their default profile

---

## Definition

> **Self Recasting** is the practice of deliberately reshaping how an AI perceives the user before a conversation begins.

More formally:

> Self Recasting is a user-side context discipline within human-AI interaction. It controls the user's declared identity, expertise level, prior-context boundaries, and cognitive frame so the AI responds from the intended epistemic starting point.

The formal technical discipline behind Self Recasting is **User Identity Engineering**.

---

## What Self Recasting Is Not

Self Recasting is not the same as:

| Existing practice | What it controls | What it misses |
|---|---|---|
| Prompt engineering | The wording of the request | Who the AI thinks is asking |
| Persona prompting | The AI's adopted role | The user's declared identity |
| Context engineering | The information available to the model | The identity frame applied to the user |
| RAG | External source retrieval | User-side epistemic position |
| Incognito / new chat | A binary reset | Granular identity control |
| AI character chat | A fictional character to talk to | A controllable identity frame for the user |

Self Recasting is not "make the AI act like someone else."

It is:

> **Change who the AI believes it is answering.**

---

## The Core Flip

Traditional AI interaction:

```text
User (fixed / inferred) ──→ Prompt ──→ AI (variable persona)
```

Self Recasting:

```text
User (declared / recast) ──→ Prompt ──→ AI (same model)
```

The AI does not need to become a different character. The user identity presented to the AI changes.

That is the flip.

---

## The Viral Demonstration

```text
Same AI.
Same question.
Different you.
Different answer.
```

Example:

```text
Default Me:
"Should I build this app?"

Zero Expert:
"I know nothing about startups. Should this idea exist?"

Market Pro:
"I only care whether this can become a business. What kills it?"

5th Grader:
"I am 10 years old. Explain why this app matters."

Devil's Advocate:
"Assume this idea is weak. Attack it."
```

The point is not novelty for its own sake. The point is that different declared user identities produce different answers, because the AI's assumptions about the questioner have changed.

---

## The Reference Product: SelfRecast

**SelfRecast** is the reference consumer product for the Self Recasting category.

SelfRecast lets users switch persistent AI identity contexts before asking a question. Each identity changes what the AI assumes about the person asking.

Product concept:

```text
Choose an identity
→ ask the same AI
→ get an answer from a different user frame
```

Examples:

- **Zero Expert** — the AI knows nothing about you.
- **5th Grader** — the AI assumes beginner curiosity and no jargon.
- **Caveman** — the AI must reduce concepts to primitive cause-and-effect.
- **Market Pro** — the AI treats the user as commercially ruthless.
- **Devil's Advocate** — the AI assumes the user wants the strongest opposition.

---

## The Identity Pack Format

The portable unit of Self Recasting is the **Identity Pack**.

An Identity Pack is a human-readable Markdown file that declares how the AI should perceive the user for a session.

An Identity Pack is not an AI character sheet.

It is a user-side identity declaration.

### File Example

```markdown
---
id: zero-expert
name: Zero Expert
version: 1.0
avatar: 🫥
tags: [blank-slate, reset, no-context]
description: Complete epistemic reset. The AI knows nothing about you.
---

## Who I Am In This Session
Nobody. A blank slate. An anonymous human with no professional identity,
no stated background, no prior context, and no accumulated history.

## What You Don't Know About Me
Everything. Ignore all prior memory, inferred context, professional framing,
demographic assumptions, and behavioral patterns from previous sessions.

## Cognitive Mode
No filters. No assumed expertise. No contextual shortcuts.
Engage only with the current message.

## Conversation Style
Neutral. Uncolored. No personalization unless I explicitly provide context.
```

---

## Why This Survives Model Improvements

As models improve, they become better at inferring intent, background, skill level, preferences, and likely goals.

That helps when the inference is correct.

It hurts when the user wants to step outside their usual frame.

The better an AI system gets at knowing the user, the more valuable it becomes to let the user temporarily or persistently recast themselves.

Self Recasting is not a workaround for weak models. It is a control layer for strong personalized models.

---

## Reference Identity Packs

This repository includes initial Identity Packs:

| Pack | Purpose |
|---|---|
| `caveman.md` | Reduce ideas to primitive cause-and-effect. |
| `zero-expert.md` | Remove all prior identity context and assumed expertise. |
| `5th-grader.md` | Force simple, curious, why-focused explanations. |
| `market-pro.md` | Evaluate everything through commercial viability. |
| `devils-advocate.md` | Stress-test claims, plans, and assumptions. |

---

## Repository Structure

```text
README.md              # Category thesis and product framing
SPEC.md                # Identity Pack format specification
caveman.md             # Reference Identity Pack
zero-expert.md         # Reference Identity Pack
5th-grader.md          # Reference Identity Pack
market-pro.md          # Reference Identity Pack
devils-advocate.md     # Reference Identity Pack
```

---

## Implementation Model

A Self Recasting runtime loads an Identity Pack and compiles it into the system context before the user message.

Simplified flow:

```text
Base app rules
+ selected Identity Pack
+ memory/context policy
+ current chat history
+ user message
→ AI response
```

The important rule:

> The Identity Pack controls the user's declared identity, not the AI's fictional persona.

---

## Category Claim

This repository defines **Self Recasting** as a category of AI interaction and **User Identity Engineering** as the formal discipline behind it.

The purpose is to establish a shared language for a growing problem:

> Users need explicit control over who the AI thinks it is talking to.

---

## Contributing

Contributions are welcome:

- New Identity Packs
- Improvements to the Identity Pack specification
- Reference runtimes
- UI prototypes
- Critiques of the Self Recasting definition
- Examples showing how different user identity frames change AI output

---

## License

The Identity Pack format specification is released under **Creative Commons CC BY 4.0**.

Reference implementation code, if added, is released under the **MIT License**.

---

## Citation

If you build on this category or format, please cite:

```text
Self Recasting
User Identity Engineering
https://github.com/kkeegor/selfrecast
Coined June 2026
```

---

*The AI field has spent years improving what models know and how users prompt them.*  
*Self Recasting gives users control over who the AI thinks it is answering.*

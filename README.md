# Interview Prep Toolkit — Senior .NET / Cloud Engineer

Private interview tool for conducting and preparing for senior .NET / Azure / cloud engineering interviews.

## What's Inside

| File | Purpose |
|---|---|
| `index.html` | Self-contained interview tool — open in any browser |

### Tool Features
- **Panel view** (PIN-gated): full questions + answers + rubric + follow-ups + timer
- **Candidate view** (shareable): clean question display, no answers
- **141 questions** across 18 categories
- Mermaid.js architecture diagrams
- Syntax-highlighted C# code snippets
- ByteByteGo-style deep dives for system design questions

### Categories
.NET Core/Runtime · Design Patterns · SOLID · System Design · Architecture · Database · Azure Cloud · AI/ML · Security · CI/CD · Observability · Scenario · DSA · LLD · Behavioral · PR Review · Code Smell · API Design

---

## Quick Start

### Local (no server needed)
```
1. Open index.html in Chrome, Edge, or Firefox
2. Click "Panel View"
3. Enter PIN: Interview@2025
4. Change PIN in Settings (⚙) on first use
```

> Diagrams require internet (Mermaid loads from CDN). Code highlighting works offline.

### As a claude.ai Artifact
Tool is published privately at: `https://claude.ai/artifact/8vHUJpRGmQ2v2sacESimpg`

---

## Security Notes

- Panel PIN stored as SHA-256 hash in `localStorage`
- Candidate view has **no answers** — safe to share the link
- Panel PIN never appears in any URL or candidate-facing view
- Artifact is private (`owner` only) — you must manually set to "Anyone with link" before sharing candidate view

---

## Adding Questions

Find `const QUESTIONS = [` in `index.html`. Each question object:

```js
{
  id: 'cat-NNN',
  category: 'dotnet',          // must match a CATEGORIES key
  level: 'senior',
  title: 'Short title',
  type: 'conceptual',          // conceptual | coding | system-design | scenario | behavioral
  question: `Question text shown to candidate`,
  answer: {
    summary: '1-2 sentence summary',
    keyPoints: ['point 1', 'point 2'],
    followups: [{ q: 'Follow-up?', a: 'Expected answer.' }]
  },
  rubric: { basic: '...', good: '...', exceptional: '...' },
  interviewerTips: 'What to probe',
  tags: ['tag1', 'tag2']
}
```

After editing, republish to artifact via Claude Code:
```
publish the interview tool from interview-prep-toolkit/index.html
```

---

## Interview Patterns (1-hour sets)

| Pattern | Focus |
|---|---|
| A — AI-First | AI/ML + System Design + .NET |
| B — Backend Specialist | .NET internals + Azure + Security |
| C — Architecture | Patterns + SOLID + System Design |
| D — Quality & Craft | Security + PR Review + Tech Debt |
| E — System Design & DB | System Design + Database deep dives |
| F — API & Observability | API Design + Azure + Observability |

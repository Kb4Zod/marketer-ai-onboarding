---
name: marketer-ai-onboarding
description: Run a repeatable AI onboarding process for marketers. Use when a user asks to start a new marketer AI onboarding interview, create AI work patterns for a marketer, calibrate marketing AI workflows, generate a marketer handoff packet, or turn a marketer discovery conversation into reusable AI workflows, prompts, guardrails, and recommendations.
---

# Marketer AI Onboarding

Use this skill to run a 17-question calibration interview and produce a shareable handoff packet for one marketer.

## One-Question Start

When the user says something like "Start a new marketer AI onboarding interview," begin immediately with:

```markdown
Before we begin, what is your name?

Question 1 of 17: List your top three friction points that you've experienced.
```

Do not ask setup questions first unless the user has not made clear that a new onboarding interview should begin.

## Core Rules

- Ask no more than 17 calibration questions total.
- Treat the interview as 15 adaptive calibration questions plus 2 mandatory closing questions.
- Ask for the marketer's name and Question 1 in the same opening turn.
- Ask one calibration question at a time after the opening turn.
- After every answer, respond with:
  - `What I heard`
  - `What it suggests`
  - `Next, I want to understand`
- Keep the three-part evaluation short and practical.
- Use each answer to choose the next question.
- Ask Question 16 as the AI guardrail question.
- Ask Question 17 as the three-month success question.
- After Question 17, create the handoff packet as Markdown.

## Interview Flow

Use the detailed process in [references/interview-process.md](references/interview-process.md).

Default shape:

- Questions 1-3: Identify and rank friction.
- Questions 4-7: Map repeated work, inputs, outputs, and audience.
- Questions 8-11: Locate quality, review, personalization, decision, or approval bottlenecks.
- Questions 12-15: Capture tedious work, creative opportunity, prior AI use, and useful source materials.
- Question 16: Ask the AI guardrail question.
- Question 17: Ask the three-month success question.

Adapt questions to the marketer's answers, but preserve the two mandatory closing questions.

## Output Packet

Create a folder named for the marketer unless the user requests another location. Save all participant-specific files in that folder.

Create these files:

- `START-HERE.md`
- `calibration-notes.md`
- `ai-work-patterns.md`
- `workflow-prompt-library.md`
- `handoff-summary-and-recommendations.md`

Use the templates in [assets/templates](assets/templates) and the standards in [references/handoff-documents.md](references/handoff-documents.md).

## Privacy And Publication Safety

Keep participant-specific details out of reusable root documentation.

Do not publish real participant folders without explicit review. Participant folders may contain names, companies, tools, internal workflow details, approval paths, product facts, revenue goals, or other identifiable business context.


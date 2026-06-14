# Marketer AI Onboarding

A repeatable AI-assisted onboarding process for marketers.

This repo packages a 17-question calibration interview that turns a discovery conversation into practical AI work patterns, copy/paste workflows, guardrails, and a shareable handoff packet.

## One-Question Start

Use this prompt with Codex when the skill is installed:

```text
Start a new marketer AI onboarding interview.
```

The skill will:

1. Ask for the marketer's name and the first calibration question.
2. Run 15 adaptive calibration questions.
3. Ask 2 mandatory closing questions:
   - An AI guardrail question.
   - A three-month success question.
4. After every answer, respond with:
   - `What I heard`
   - `What it suggests`
   - `Next, I want to understand`
5. Produce a Markdown handoff packet.

## What Gets Produced

Each completed onboarding creates:

- `START-HERE.md`
- `calibration-notes.md`
- `ai-work-patterns.md`
- `workflow-prompt-library.md`
- `handoff-summary-and-recommendations.md`

## Repo Contents

- `skills/marketer-ai-onboarding/`  
  The Codex skill that runs the process.

- `Getting Started.md`  
  The standalone 17-question interview prompt.

- `AI Marketing Assistance Guide.md`  
  General operating guidance for AI-assisted marketing work.

- `imagegen-techniques.md`  
  General image-generation prompting techniques.

## Privacy Note

Do not commit real marketer output folders unless they have been explicitly reviewed and anonymized.

Completed onboarding sessions can contain names, company details, internal workflows, approval paths, product claims, revenue goals, and other identifiable business context.

## Recommended Usage

Use this process when you want to:

- Help a marketer identify where AI can reduce friction.
- Build AI workflows around real work instead of generic tool demos.
- Produce copy/paste prompts and skill-ready workflows.
- Define guardrails before AI is used in production work.
- Create a lightweight handoff packet for continued adoption.


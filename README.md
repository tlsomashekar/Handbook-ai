# AI Handbook

A personal knowledge bank for learning **Java AI application engineering**, revising key concepts, and preparing for interviews. Examples connect concepts to working code in the employee-leave projects.

## Start here

| What you need | Read |
| --- | --- |
| Understand the concepts with simple examples and diagrams | [Learning handbook](docs/LEARNING-HANDBOOK.md) |
| Practice interview questions and short answers | [Interview question bank](interviews/QUESTIONS.md) |
| Choose the next topic and practical exercise | [Learning roadmap](docs/ROADMAP.md) |
| Record what you tried, measured, and learned | [Experiment log](docs/EXPERIMENTS.md) |
| Revisit the original code-review findings | [Initial project review — 1 November 2026](docs/reviews/INITIAL-PROJECT-REVIEW.md) |

## What the knowledge bank covers

- LLMs, tokens, context windows, and system instructions.
- Structured output and domain validation.
- Tool calling, MCP, and the model/application execution boundary.
- Embeddings, vector stores, RAG ingestion, and retrieval.
- Conversation memory, evaluation, reliability, and access boundaries.
- Architecture tradeoffs, project explanations, and revision routines.

## How to use it

1. Read a concept and its diagram.
2. Explain it in your own words before reading the interview answer.
3. Follow the linked implementation and try one small exercise.
4. Record expected versus actual behavior in the experiment log.
5. Revise the explanation after observing the result.

For quick revision, use the handbook’s 15-minute route. For interviews, practice the question bank and support answers with code or recorded experiments.

## Related implementation repositories

| Repository | Documentation it owns |
| --- | --- |
| [Employee Leave AI Assistant](https://github.com/tlsomashekar/employee-leave-ai-assistant) | Setup, APIs, implementation architecture, current capabilities, and verification status |
| [Employee Leave MCP Client](https://github.com/tlsomashekar/employee-leave-mcp-client) | Client setup, connection configuration, invocation flow, and current behavior |
| This repository | Learning explanations, revision diagrams, interview questions, roadmap, and learning evidence |

This repository contains documentation, not an application build. It requires no API key or model account to read. Project examples describe the reviewed implementation; planned designs are labeled explicitly.

## Adding knowledge

Keep each entry easy to revise: concept -> simple example -> diagram when useful -> common mistake -> source or code link -> practice question. Add new interview questions to `interviews/`; keep the concept explanation in `docs/` and link between them. Record measured claims with configuration, case count, and limitations.

## Migration record

Created from the learning material in `employee-leave-ai-assistant` on **14 November 2026**, following its documentation commit `5ea93d2`. Interview questions were extracted into their own file; handbook diagrams, roadmap, and experiment template were preserved. Source links now point to the implementation repository. The original 1 November review is archived without claiming a new runtime verification.

The application repositories retain small forwarding files at the previous documentation paths so existing links still lead readers here.

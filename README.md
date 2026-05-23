# Persona Panel

A lightweight prompting technique that gets sharper, more opinionated engineering advice from LLMs — using 70 lines of Markdown, no fine-tuning, no retrieval pipeline, no custom tooling.

## The idea

LLMs are built to return the most likely answer, not the most opinionated one. When you ask a judgment question — an architecture call, a refactoring strategy, a design trade-off — the response tends to be a hedged blend of every viewpoint in the training data.

The persona panel works around this by asking the LLM to adopt the lens of a specific, well-known engineering thought leader. Their ideas are densely represented in training data (books, talks, blog posts, debates), so the name acts as a retrieval key into a distinctive region of the model's knowledge. Assembling two to four such personas into a panel — and requiring them to explicitly disagree with one another — surfaces trade-offs that no single viewpoint would reveal.

## Structure

```
persona-panel/
├── use-persona-panel.md          ← the meta-skill: how to convene a panel
├── personas/
│   ├── README.md                 ← roster, pairing matrix, phase map
│   ├── eric-evans-ddd.md
│   ├── vaughn-vernon-ddd-tactical.md
│   ├── alistair-cockburn-hexagonal-architecture.md
│   ├── martin-fowler-refactoring-and-patterns.md
│   ├── robert-c-martin-clean-code-and-solid.md
│   ├── kent-beck-tdd.md
│   ├── marty-cagan-product-engineering.md
│   ├── kent-c-dodds-frontend-testing.md
│   ├── harrison-chase-llm-app-architecture.md
│   └── brett-taylor-ai-agents-and-leadership.md
└── examples/
    └── critique-coding-plan.md   ← example skill that invokes the panel
```

## Quick start

1. Copy this folder into your project (or reference it from your AI coding agent's skill/rule system).
2. When facing a non-trivial decision, tell your LLM to read `use-persona-panel.md` and follow it.
3. The LLM will select 2-4 personas, load their seed files, produce structured opinions, and synthesise the trade-offs.

## Customising

The roster is tailored to our stack (DDD, hexagonal architecture, React/TypeScript, LLM features). Adapt it to yours:

- **Add personas** relevant to your domain. Write a seed file following the template in any existing persona file.
- **Remove personas** you don't need. The panel works with as few as two.
- **Write task skills** that reference `use-persona-panel.md` for your own recurring decisions (see `examples/critique-coding-plan.md`).

## How it works

See `use-persona-panel.md` for the full mechanism. The short version:

1. Read the problem statement.
2. Select 2-4 personas (prefer ones that will disagree).
3. Load each persona's seed file.
4. Produce individual opinions: Diagnosis, Recommendation, Trade-offs, Disagreements with the panel.
5. Synthesise: Points of agreement, Key tensions, Recommended path, Open questions.

## License

MIT

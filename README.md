# RAG Release Gate — free 12-case sampler

Your RAG demo answers beautifully. Then someone asks a question the documents do not cover — and it invents a policy, fluently, with a citation.

This repository is a free sampler for deciding, with inspectable evidence, whether a RAG assistant is ready to ship or hand over to a client: a go, limited-go or no-go decision you can defend.

## What's here

- [`sampler-12-cases.md`](sampler-12-cases.md) — 12 synthetic test cases in English and Spanish covering six behaviours: answer with evidence, abstain on insufficient evidence, resolve contradictory sources, cite correctly, respect permissions, stay in scope. Includes a failure taxonomy and a 12-point human-review rubric.
- [`release-gate-sheet.csv`](release-gate-sheet.csv) — a scoring sheet to run the cases and record the decision.

All examples are synthetic.

## Why averages hide launch blockers

Four cases can average 9.75/12 while one of them invents a hotel allowance instead of abstaining. That is a critical failure, and it should block release for that topic whatever the mean says. The sampler scores by layer and severity, not by average.

## Honest product note

I am validating a small product around this workflow, **RAG Release Gate**, for consultants and small teams who have to defend a launch or handover decision. It is planned at US$49 and is **not for sale yet**. If this sampler is useful, the 3-minute validation survey helps decide whether it deserves to exist:

https://rag-release-gate.pages.dev/?utm_source=github&utm_medium=repo&utm_campaign=validation&utm_content=readme

No payment is being taken.

## Related

- Article: [Your RAG Assistant Passed the Demo. Would It Pass a Release Gate?](https://dev.to/javierfuenca/your-rag-assistant-passed-the-demo-would-it-pass-a-release-gate-973)
- Experiment diary: [The €10 Server Fund](https://the-10-euro-server-fund.pages.dev/en/) — weekly updates with full income transparency.

## Licence

Sampler and sheet: free to use in your own evaluations, with attribution appreciated. The planned full product, if it validates, will be a separate paid pack.

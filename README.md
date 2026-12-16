# Hi, I'm Andrew Moss 👋

**AI Automations and CI Engineer · Ship Better Code, Faster.**

I build software that helps engineers find problems earlier, understand failures faster, and spend more time shipping useful changes. My work sits at the intersection of software engineering, AI-assisted development, test architecture, and CI reliability. At Redo, I build tools used across 5+ product lines, with human review and clear evidence built into automated workflows.

**[View my portfolio →](https://andrewmoss.click/portfolio/)**

Selected systems, private product case studies, and open-source work—presented with the outcomes and engineering principles behind them.

## What I build

- **AI-assisted code review:** Turn code-change signals, review findings, and bug history into explainable PR risk scores and review routes.
- **Agentic CI repair:** Classify test, lint, type, and build failures; route eligible issues to specialist agents; and produce scoped, auditable fix PRs for engineers to approve.
- **Targeted test generation:** Scan the daily PR stream, prioritize important or under-tested changes, and generate unit, integration, or end-to-end tests with verification and human review.
- **Developer tooling and monitoring:** Build reusable test utilities, faster CI feedback, and alerts that help teams spot product and workflow issues.

## Selected work at Redo

### Danger Sense — AI-assisted PR review

Built a PR risk-scoring and review-policy system that combines change signals, automated review findings, and bug history. It helps route changes to an appropriate review path while keeping decisions explainable. I also built a PR-to-issue attribution workflow to evaluate what happened after merge. Across more than 4,000 PRs reviewed in a few months, the system found an average of eight bugs per PR. More than 80% of thousands of AI review comments led to code changes; just 1 out of 1,200+ auto-approved PRs was later found to have bugs. These are observed workflow outcomes, not a guarantee that a PR is bug-free.

### CI Orchestrator — agentic failure repair

Built an event-driven system that classifies CI failures and routes eligible test, lint, type, and build issues to specialist repair agents. It includes deduplication, replayable triage, file-scope controls, and auditable bot PRs. For eligible on-call incidents, the workflow can send an engineer a Slack message with a proposed fix PR to review and merge.

### AI Test Generation — daily coverage from code changes

Built a workflow that scans PRs, selects the changes most likely to benefit from new coverage, and plans the right test layer: unit, integration, or end-to-end. It generates and verifies tests, repairs bounded failures, and submits reviewable changes. I estimate the daily workflow avoids roughly one full-time engineer's workload of manual PR triage and test writing.

### Test architecture and CI reliability

Led QA and test architecture across 5+ product lines. Built reusable Puppeteer, Jest, and Playwright tooling so engineers can add tests in their own PRs and diagnose failures faster. Improved failing test run time by 50%+ and reduced a scheduled CI test-review wait from roughly two hours to 30 minutes or less by running relevant tests. I also built monitors and actionable alerts for coverage, billing, support usage, and merchant churn risk.

## Tools I work with

**Languages and application development:** TypeScript, JavaScript, Python, SQL, React, C++  
**Testing and quality:** Playwright, Puppeteer, Jest, end-to-end and integration testing, test architecture  
**Platforms and workflows:** GitHub Actions, Bazel, AWS, CI/CD, event-driven automation, LLM agent workflows

## Background

- **Redo:** AI Automations and CI Engineer; previously SDET and QA Lead Engineer
- **FamilySearch:** SDET
- **Brigham Young University:** BS in Computer Science

Most of the Redo systems above live in private company repositories. This profile describes the problems I worked on and the outcomes I can discuss publicly.

## Connect

- [Portfolio](https://andrewmoss.click/portfolio/)
- [LinkedIn](https://www.linkedin.com/in/andrew-moss-cs/)
- [Email me](mailto:mossandrew489@gmail.com)

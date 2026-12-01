# Srithan Gade

I co-founded [VenoxAI](https://venoxai.com), where I build web tools and workflow automations for small businesses and nonprofits. I also build evaluation tools that make it easier to see why an AI system reached a conclusion.

[Portfolio and client work](https://srithangade.com)

## Selected engineering work

### [VenoxAI Lead Conversion Auditor](https://github.com/srithangade/VenoxAI-Agentic-Lead-Conversion-Auditor) · Python

Compares a specialist-agent pipeline with a single-agent baseline. Every recommendation links to a source quote, and a critic reviews the findings before they reach the final report.

In the six-case offline benchmark, both approaches reached **100% evidence support** and **75% average expected-issue recall**. This measures performance under deterministic rules on synthetic cases.

[Run the demo](https://github.com/srithangade/VenoxAI-Agentic-Lead-Conversion-Auditor#streamlit-demo) · [Read a sample report](https://github.com/srithangade/VenoxAI-Agentic-Lead-Conversion-Auditor/blob/main/results/sample_restaurant_report.md) · [Inspect the orchestration](https://github.com/srithangade/VenoxAI-Agentic-Lead-Conversion-Auditor/blob/main/src/venoxai_auditor/orchestrator.py)

### [SrithanOS Dashboard](https://github.com/srithangade/srithanos-dashboard) · TypeScript

Turns a structured Markdown vault into a read-only dashboard for projects, notes, and ranked next actions. `npm run demo` launches it with synthetic data and no credentials.

[Run the demo](https://github.com/srithangade/srithanos-dashboard#try-the-demo) · [See it running](https://github.com/srithangade/srithanos-dashboard/blob/main/docs/images/srithanos-demo.png) · [Inspect the vault reader](https://github.com/srithangade/srithanos-dashboard/blob/main/lib/vault/readVault.ts)

## Open-source contributions

- [Pa11y CI #386](https://github.com/pa11y/pa11y-ci/pull/386) adds ES module support for JavaScript configuration files, with browser regression tests for named and default exports.
- [Pa11y #881](https://github.com/pa11y/pa11y/pull/881) scopes accessibility exceptions to a rule and a CSS selector, so unrelated findings remain visible.

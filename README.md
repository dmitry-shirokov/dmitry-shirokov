Co-founder and CEO of [PharosOne](https://pharosone.ai). We attack AI agents and the infrastructure around them. Our own agents run the attack, and a hacker confirms every finding before it reaches a report.

Before that I was CTO and fractional CTO for fintechs and payment providers: payment routing, real-time antifraud and the security of the platforms around them.

### Disclosed vulnerabilities

Found by PharosOne Research, reported to the vendor first.

| Advisory | Product | Severity | What was wrong | Fixed in |
|---|---|---|---|---|
| [PHAROS-2026-001](https://pharosone.ai/advisories/PHAROS-2026-001), CVE-2026-151641 | ToolJet | Critical | SQL injection in ToolJet Database | 4.0.11-lts |
| [PHAROS-2026-002](https://pharosone.ai/advisories/PHAROS-2026-002), CVE-2026-151642 | ToolJet | High | Credentials returned in data query responses | 4.0.11-lts |
| [PHAROS-2026-003](https://pharosone.ai/advisories/PHAROS-2026-003), CVE-2026-151643 | ToolJet | High | LDAP bind password readable through a config endpoint | 4.0.11-lts |
| [PHAROS-2026-006](https://pharosone.ai/advisories/PHAROS-2026-006) | Stalwart | High | Memory exhaustion through DMARC and TLS reports, no login needed | 1.2.3 |
| [PHAROS-2026-007](https://pharosone.ai/advisories/PHAROS-2026-007) | Stalwart | High | Memory exhaustion through a PDF attachment, no login needed | 1.2.3 |

Everything else, including reports still waiting for a fix, is in the [advisory registry](https://pharosone.ai/advisories).

### Open source

- [pharosone](https://github.com/pharosone/pharosone): a scanner that runs attack probes against your own AI agent and reports what got through
- [dev-harness](https://github.com/pharosone/dev-harness): how we let Claude Code and Codex write production code, with checks that scale with the risk of the diff
- Dialog SDKs for [Python](https://github.com/pharosone/dialogs-py), [TypeScript](https://github.com/pharosone/dialogs-ts) and [Go](https://github.com/pharosone/dialogs-go): stream an agent's conversations for security analysis

### Research

- [Which LLMs resist prompt injection as agents](https://pharosone.ai/knowledge/which-llms-resist-prompt-injection-in-agents): 5 models, 1,470 runs
- [LLM attack rewrites lost to static variants](https://pharosone.ai/research/variation-policies-and-llm-judged-scoring-study): five ways to vary an attack, tested on one support agent
- [Securing a coding agent harness](https://pharosone.ai/knowledge/secure-ai-coding-agent-harness): five layers, and four failures from production

[LinkedIn](https://www.linkedin.com/in/dmitry-shirokov/) · found a bug in our software? [Disclosure policy](https://pharosone.ai/security)

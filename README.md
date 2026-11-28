<div align="center">

# Anton Kulyk

### Researching where cybersecurity meets AI

Most of what I work on lives at the intersection of security and AI — how models and agentic tooling change the attack surface, and how they can help actually defend things.

[![VulnWatch](https://img.shields.io/badge/VulnWatch-vulnwatch.tech-0b8f87?style=for-the-badge&logo=shield&logoColor=white)](https://vulnwatch.tech)
[![Technical Wiki](https://img.shields.io/badge/Technical_Wiki-architecture-111827?style=for-the-badge&logo=github&logoColor=white)](https://anton-kulyk.github.io/vulnwatch-project/)
[![GitHub](https://img.shields.io/badge/GitHub-anton--kulyk-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anton-kulyk)

</div>

---

## What I'm into right now

- **MCP (Model Context Protocol)** — this is how AI agents wire up to tools and data, and it's a genuinely new attack and abuse surface. I dig into MCP server security, how a tool call should be sandboxed and audited, and build small things on top of it.
- **AI-assisted vulnerability analysis** — [VulnWatch](https://vulnwatch.tech): scanning signals go through correlation and AI explanation, but every finding stays tied to evidence and a human decision. AI in the loop, not as a black-box oracle.
- **Phishing under generative AI** — how LLMs make phishing cheaper, more personalised and harder to spot, and what detection and defence actually need to look like after that.
- **Vulnerability research** — reproducible analysis and PoCs (PHP, WordPress, webapp exploit paths), mostly so I can understand the mechanics closely enough to defend against them.

## VulnWatch

[VulnWatch](https://vulnwatch.tech) is a security assessment platform for authorized targets: from scope and preflight controls through recon, evidence, AI-assisted analysis, and a re-scan loop that verifies a fix actually landed.

```text
Scope & authorization
        ↓
Preview / preflight controls
        ↓
HTTP · TLS · headers · recon signals
        ↓
Normalization · evidence · context
        ↓
Correlation · confidence · AI-assisted analysis
        ↓
Human review · risk prioritization · report
        ↓
Remediation · re-scan · verification · monitoring
```

**Core principles:**

- authorization and scope before collection;
- observations are not automatically vulnerabilities;
- evidence and context stay more important than automation;
- AI supports analysis — it does not replace evidence or human judgment;
- remediation is verified through re-scan and feedback loops;
- responsible disclosure and safe handling of sensitive information.

→ **[Explore the VulnWatch technical Wiki](https://anton-kulyk.github.io/vulnwatch-project/)**  \
→ **[Visit vulnwatch.tech](https://vulnwatch.tech)**

## Selected public work

| Area | Focus |
|---|---|
| **MCP & agent security** | Model Context Protocol tooling, sandboxing, auditability of agent tool calls |
| **VulnWatch project gateway** | Public product overview, assessment architecture and responsible-use docs |
| **AI + phishing** | How generative AI changes phishing, and what detection/defense need to adapt |
| **Vulnerability research** | Reproducible analysis of security issues and the mechanics behind exploitation paths |
| **Nuclei ecosystem** | Security scanning templates and practical vulnerability detection workflows |

## How I tend to work

- **evidence-driven** — every important conclusion should trace back to an observation and its context;
- **reviewable** — automation speeds things up but keeps room for human judgment;
- **operationally realistic** — findings should point to a clear next action;
- **privacy-conscious** — public documentation explains architecture without exposing infrastructure;
- **measurable** — quality gets checked with reproducible checks, not screenshots or claims.

## Connect

- Product: [vulnwatch.tech](https://vulnwatch.tech)
- Technical documentation: [VulnWatch Wiki](https://anton-kulyk.github.io/vulnwatch-project/)
- GitHub: [@anton-kulyk](https://github.com/anton-kulyk)

<div align="center">

*Mostly trying to figure out how AI changes what an "attack" and a "defense" actually look like.*

</div>

# Security Policy

**Performance Review Pack — MATTEBLACK STUDIOS**

This pack is a local-first AI workflow product. It ships static templates and prompts only. It does not run servers, collect telemetry, or store user data.

---

## Reporting a Vulnerability

If you discover a security issue in this repository (for example: accidental inclusion of secrets, credentials, personal data, or instructions that could cause unsafe data handling), please report it responsibly.

**Preferred contact:** [https://matteblackstudios.com](https://matteblackstudios.com)

When reporting, include:

- A clear description of the issue
- The file path(s) affected
- Steps to reproduce (if applicable)
- Your recommended fix (if you have one)

**Please do not** open a public GitHub issue for sensitive security reports. We will acknowledge receipt and work to resolve confirmed issues promptly.

---

## Privacy Expectations

This pack is designed with a **privacy-first, local-first** doctrine:

| What this pack does | What this pack does **not** do |
|---|---|
| Ships plain-text templates and prompts | Store, log, or transmit your review content |
| Documents local and cloud AI paths | Control how third-party AI providers handle your data |
| Recommends VM/sandbox use for sensitive work | Guarantee anonymity on cloud platforms |

**Your responsibility:**

- Choose the appropriate AI path (local vs. cloud) for your data sensitivity
- Review your AI provider's privacy policy and data retention terms
- Delete working files and chat history after export when handling sensitive content
- Follow your employer's AI-use and data-handling policies

See `tooling.txt` and `README.md` for path-specific privacy guidance.

---

## Safe Usage Guidelines

1. **Verify all facts** — AI output may contain errors or hallucinations. Manually confirm every metric, date, name, and achievement before submission.
2. **Check employer policy** — Many organizations require disclosure of AI-assisted content. Comply with HR, legal, and contractual requirements.
3. **Use local AI for sensitive work** — Classified, regulated, healthcare, legal, or confidential content should use the local AI path (see `WORKFLOW.txt` Phase 2).
4. **One person per conversation** — Managers running batch reviews must use a separate AI session per employee.
5. **Anonymize when testing** — Replace real names with initials or role labels when experimenting with cloud tools.
6. **Delete working files** — Remove completed templates, intermediate outputs, and chat history after export (see `WORKFLOW.txt` Phase 6).

This pack is **not** legal advice, HR advice, or employment-law guidance.

---

## Data This Pack Must Never Contain

Contributors and users must **not** commit or submit the following into this repository or into issues/PRs:

### No personally identifiable information (PII)

- Real employee names, addresses, phone numbers, or email addresses
- Government IDs, Social Security numbers, or national ID numbers
- Real performance review content from actual employees
- Customer or colleague identifying information

All examples in `examples/` use **anonymous, fictional** data only.

### No biometric data

- Fingerprints, facial recognition data, voiceprints, or retina scans
- Health or medical records tied to identifiable individuals

### No copyrighted prompts or datasets

- Do not copy proprietary prompt libraries, paid course materials, or third-party datasets into this repo
- Do not submit content scraped from employer HR systems, review platforms, or licensed templates
- Original MATTEBLACK STUDIOS prompts in `prompts/` are licensed under the project `LICENSE`; do not replace them with copyrighted third-party material

If you are unsure whether content is safe to contribute, **do not include it** — open a general question issue instead.

---

## Scope

This security policy covers:

- The static files in this repository
- Documentation accuracy and safe-use guidance
- Accidental inclusion of secrets or personal data in commits

This policy does **not** cover:

- Security of third-party AI services (OpenAI, Anthropic, Google, Ollama, etc.)
- Your local device, network, or VM configuration
- How your employer stores or processes submitted reviews

---

*Performance Review Pack v1.0 — MATTEBLACK STUDIOS*
*Local-first. Privacy-first. Studio-grade.*

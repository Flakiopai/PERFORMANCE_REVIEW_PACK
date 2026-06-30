# Contributing to Performance Review Pack

Thank you for helping improve this pack. This is a **static AI workflow product** — templates, prompts, examples, and documentation. Contributions should make the workflow clearer, safer, and easier for first-time users.

---

## Before You Start

1. Read `README.md` and `WORKFLOW.txt` (or `WORKFLOW_VISUALS.md` for the visual overview).
2. Review `SECURITY.md` — never submit real PII, biometric data, copyrighted prompts, or employer-specific review content.
3. Check `LICENSE` — commercial resale of this pack requires written permission from MATTEBLACK STUDIOS.

---

## How to Open Issues

Use GitHub Issues for:

- Broken file references or confusing documentation
- Prompt wording that produces inconsistent results
- Missing disclaimers or privacy alignment
- Accessibility improvements
- Example quality or structure mismatches

**Good issue titles:**

- `docs: WORKFLOW.txt contradicts prompts/README on step order`
- `example: retail showcase missing section from OUTPUT template`
- `prompt: 09_polish references wrong summary header for managers`

**Include in your issue:**

- Which file(s) you read
- What you expected vs. what happened
- Your role context (employee, manager, HR) if relevant
- Screenshots only if they show **fictional** data — never real review content

**Do not open public issues for:**

- Security vulnerabilities with sensitive details → see `SECURITY.md`
- Personal performance review help → use the pack locally with your AI tool

---

## How to Submit Improvements

### Pull requests welcome for:

- Documentation clarity (`README.md`, `WORKFLOW.txt`, `tooling.txt`, `troubleshooting.txt`)
- Prompt refinements in `prompts/` (keep numbering `00`–`09` intact unless discussed first)
- Template structure alignment in `templates/`
- Example fixes in `examples/` (fictional data only)
- Mermaid diagram improvements in `WORKFLOW_VISUALS.md`

### Pull request checklist

- [ ] Changes follow the existing file naming conventions (`NN_description.txt`, `*_EXAMPLE.*`, `*_BLANK.*`)
- [ ] Disclaimers remain present and aligned across modified files
- [ ] `WORKFLOW.txt`, `prompts/README.txt`, and `README.md` Quick Start agree on prompt order and mutual exclusivity of prompts `05` / `07` / `08`
- [ ] No real names, companies, or identifying details added
- [ ] No `.env`, credentials, vault paths, or macOS `._*` junk files included
- [ ] Text files use LF line endings (see `.gitattributes`)

### What we are unlikely to merge without discussion

- Renumbering or removing core prompts
- Adding dependencies (npm, Python packages, binaries)
- Cloud-only features that undermine the local-first doctrine
- Content copied from proprietary HR systems or paid prompt libraries

---

## Workflow Structure (Follow This Layout)

When adding or editing content, respect the pack architecture:

```
PERFORMANCE_REVIEW_PACK/
├── README.md                 # Product overview and quick start
├── WORKFLOW.txt              # Full written workflow (phases 1–6)
├── WORKFLOW_VISUALS.md       # Mermaid diagrams (must match WORKFLOW.txt)
├── tooling.txt               # Local vs. cloud AI setup
├── troubleshooting.txt       # Problem → fix reference
├── templates/                # User input/output blanks
│   ├── raw_notes_template.txt
│   ├── INPUT_performance_review_BLANK.txt
│   ├── OUTPUT_self_review_BLANK.md
│   └── OUTPUT_manager_review_BLANK.md
├── prompts/                  # Numbered pipeline (00–09)
│   ├── 00_PERFORMANCE_REVIEW_TEMPLATE.txt  (mirror of INPUT template)
│   ├── 01–02 optional cleanup
│   ├── 03–04 required expansion
│   ├── 05 / 07 / 08 pick ONE for final generation
│   └── 09 polish (recommended)
└── examples/                 # Fictional pipeline + industry showcases
```

### Prompt pipeline rules (do not break these)

| Step | Files | Rule |
|---|---|---|
| Optional prep | `06`, `01`, `02` | Use when stuck or notes are messy |
| Required build | `03`, `04` | Always run in order |
| Final draft | `05` OR `07` OR `08` | **Pick exactly one** per review |
| Polish | `09` | Strongly recommended before export |

### Example file rules

- **Pipeline walkthrough:** `raw_notes_*` → `before_*` → `after_*` + `prompts_used_log_EXAMPLE.txt`
- **Industry showcase:** standalone finished outputs — label clearly in `examples/README.txt`
- All example people use fictional initials only (e.g., J.M., A.K.)

---

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By participating, you agree to uphold a respectful, professional community standard.

---

## Questions

- **Workflow:** `WORKFLOW.txt` or `WORKFLOW_VISUALS.md`
- **Tools:** `tooling.txt`
- **Problems:** `troubleshooting.txt`
- **Security:** `SECURITY.md`
- **Attribution:** `credits.txt`

---

*Performance Review Pack — MATTEBLACK STUDIOS*

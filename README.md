# PERFORMANCE REVIEW PACK

**By MATTEBLACK STUDIOS**

> **Disclaimer:** This workflow pack is not legal advice, HR advice, or employment-law guidance. Performance reviews can affect compensation, promotion, and employment status. Always follow your employer's policies, local laws, and HR requirements when using AI-assisted content. Before submitting any AI-assisted content, check your employer's AI-use policy. Many organizations require disclosure. All facts, metrics, dates, and achievements must be manually verified before submission. AI-generated content may contain errors or hallucinations.

---

## What This Pack Does

The Performance Review Pack streamlines one of the most dreaded tasks in professional life: writing performance reviews. Whether you are an employee drafting your self-review, a manager evaluating your team, or an HR professional processing multiple evaluations, this pack turns messy notes into polished, studio-grade documents — quickly, honestly, and on your terms.

**You do not need to be a writer.** You need honest input and a few minutes with an AI tool. This pack handles the rest.

---

## Who This Is For

- Employees who dread self-review season
- Managers evaluating one person or an entire team
- Anyone in any industry: retail, healthcare, tech, defense, creative, trades, education, and beyond
- This pack is intended for adult professional users.
- People who want **privacy-first, local AI** workflows
- People who prefer **fast cloud AI** and already pay for ChatGPT, Claude, Gemini, or Copilot

If you have achievements, challenges, and goals — this pack is for you.

---

## What You Get

| File / Folder | Purpose |
|---|---|
| `WORKFLOW.txt` | Step-by-step process from blank template to finished review |
| `WORKFLOW_VISUALS.md` | Beginner-friendly Mermaid diagrams of the full workflow |
| `tooling.txt` | Cloud and local AI setup guides (desktop and mobile) |
| `troubleshooting.txt` | Fixes for common problems |
| `templates/` | Blank input and output starter templates |
| `prompts/` | Ready-to-use AI prompts for every stage of the process |
| `examples/` | Anonymous mock reviews showing before/after results |
| `LICENSE` | Full license terms (MIT Modified for Sovereign AI Workflow Packs) |
| `credits.txt` | Attribution, third-party references, and disclaimers |
| `SECURITY.md` | Security reporting, privacy expectations, and safe-use policy |
| `CONTRIBUTING.md` | How to open issues and submit improvements |
| `CODE_OF_CONDUCT.md` | Community standards (Contributor Covenant) |

---

## Quick Start (5 Minutes)

### Step 1 — Choose Your Path

| Path | Best For | Privacy Level |
|---|---|---|
| **Local AI** | Sensitive work, defense, healthcare, legal, finance | Designed for local-only processing. Actual traceability depends on your device, OS, backups, and configuration. |
| **Cloud AI** | Speed, convenience, users already on a paid plan | Depends on your provider's terms |

See `tooling.txt` for setup instructions for both paths.

### Step 2 — Fill Out the Template

Open `templates/INPUT_performance_review_BLANK.txt` (or `prompts/00_PERFORMANCE_REVIEW_TEMPLATE.txt`) and answer every section honestly. Bullet points are fine. Messy notes are fine. The more specific you are, the better your final review.

### Step 3 — Run the Prompts

Copy your completed template into the prompts in `prompts/` folder, in order:

1. `03_expand_bullet_points.txt` — flesh out your notes
2. `04_summarize_achievements.txt` — distill your wins
3. **Pick one** generation prompt (do not run multiple):
   - Employees → `08_self_review_draft.txt`
   - Managers → `07_manager_to_employee_review.txt`
   - Either role (generic) → `05_generate_final_review.txt`
4. `09_polish_and_format.txt` — final studio-grade pass (strongly recommended)

See `WORKFLOW.txt` for the full sequence and optional steps. **Prefer pictures?** See **Workflow Visuals** below.

### Step 4 — Export and Submit

- **Cloud users:** Use built-in PDF export in ChatGPT, Gemini, or Claude
- **Local users:** Save as Markdown, then convert with Pandoc or markdown-pdf (see `tooling.txt`)

Your review is ready to turn in.

---

## Workflow Visuals

Read left to right in Diagram 1, or top to bottom in Diagram 2. Each box is one step — paste your text into the matching file in `prompts/`, then copy the AI answer into the next step.

Steps marked **(optional)** can be skipped. Everything else is part of the normal path.

### Full Workflow (Beginner-Friendly)

```mermaid
flowchart LR
subgraph START["GET YOUR THOUGHTS DOWN"]
A["Raw Notes<br/>templates/raw_notes_template.txt<br/>(optional - messy is OK)"]
B["Fill the Template<br/>templates/INPUT_performance_review_BLANK.txt<br/>Answer every section honestly"]
end
subgraph CLEAN["CLEAN UP (optional)"]
C["Clarity Rewrite<br/>prompts/01_rewrite_for_clarity.txt<br/>Turn messy notes into clean sections"]
D["Set the Tone<br/>prompts/02_rewrite_for_tone.txt<br/>(optional)"]
end
subgraph BUILD["BUILD THE REVIEW (required)"]
E["Expand Bullets<br/>prompts/03_expand_bullet_points.txt<br/>Bullets to full sentences"]
F["Summarize Wins<br/>prompts/04_summarize_achievements.txt<br/>Distill your best achievements"]
end
subgraph FINAL["WRITE THE FINAL DRAFT (pick ONE)"]
G["Employee Self-Review<br/>prompts/08_self_review_draft.txt"]
H["Manager Review<br/>prompts/07_manager_to_employee_review.txt"]
I["Generic Review<br/>prompts/05_generate_final_review.txt"]
end
subgraph FINISH["FINISH AND TURN IN"]
J["Polish and Format<br/>prompts/09_polish_and_format.txt<br/>Studio-grade final pass"]
K["Double-Check<br/>Verify every fact, date, and number"]
L["Export PDF<br/>Cloud export or Pandoc / markdown-pdf"]
end
A --> B
B --> C
C --> D
D --> E
B -.->|skip cleanup| E
E --> F
F --> G
F --> H
F --> I
G --> J
H --> J
I --> J
J --> K
K --> L
style A fill:#f5f5f5,stroke:#999
style C fill:#fff8e1,stroke:#f9a825
style D fill:#fff8e1,stroke:#f9a825
style G fill:#e3f2fd,stroke:#1976d2
style H fill:#e8f5e9,stroke:#388e3c
style I fill:#f3e5f5,stroke:#7b1fa2
style J fill:#fff3e0,stroke:#ef6c00
style L fill:#e8f5e9,stroke:#2e7d32
```

| Step | What you do | File |
|---|---|---|
| Raw Notes | Brain-dump achievements, wins, and challenges | `templates/raw_notes_template.txt` |
| Fill Template | Move notes into the full structured form | `templates/INPUT_performance_review_BLANK.txt` |
| Clarity Rewrite | Ask AI to clean up messy input | `prompts/01_rewrite_for_clarity.txt` |
| Expand to Summarize | Required pipeline — flesh out, then tighten | `prompts/03_expand_bullet_points.txt` then `prompts/04_summarize_achievements.txt` |
| Role-Specific Final | Pick one: employee, manager, or generic | `prompts/08_self_review_draft.txt`, `07_manager_to_employee_review.txt`, or `05_generate_final_review.txt` |
| Polish | Final formatting pass | `prompts/09_polish_and_format.txt` |
| PDF Export | Save and submit | See `tooling.txt` |

**Stuck before you start?** Run `prompts/06_brainstorm_achievements.txt` — it is not shown in the diagram to keep things simple, but it helps when you cannot think of what to write.

### Super Simple (Six Steps)

Six steps. No jargon. If you only remember one picture, remember this one.

```mermaid
flowchart TD
S1["STEP 1: SCRIBBLE YOUR WINS<br/><br/>Jot down everything you did this year.<br/>Messy notes are fine!<br/><br/>templates/raw_notes_template.txt"]
S2["STEP 2: FILL IN THE FORM<br/><br/>Copy your scribbles into the big template.<br/>Bullet points are OK.<br/><br/>templates/INPUT_performance_review_BLANK.txt"]
S3["STEP 3: CLEAN IT UP<br/><br/>Ask AI to fix messy writing.<br/>Skip this if your notes are already neat.<br/><br/>prompts/01_rewrite_for_clarity.txt"]
S4["STEP 4: LET AI BUILD YOUR REVIEW<br/><br/>Run 3 prompts in a row:<br/>Expand, Summarize, Pick your final draft<br/>(employee OR manager OR generic)<br/><br/>03, 04, then 08 or 07 or 05"]
S5["STEP 5: MAKE IT SHINY<br/><br/>One last AI pass for polish.<br/>Read it yourself and fix anything wrong!<br/><br/>prompts/09_polish_and_format.txt"]
S6["STEP 6: SAVE AS PDF AND SUBMIT<br/><br/>Export, double-check the facts,<br/>turn it in. You are done!<br/><br/>See tooling.txt"]
S1 --> S2 --> S3 --> S4 --> S5 --> S6
style S1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
style S2 fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
style S3 fill:#fff9c4,stroke:#f9a825,stroke-width:2px
style S4 fill:#e8eaf6,stroke:#3949ab,stroke-width:3px
style S5 fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
style S6 fill:#e8f5e9,stroke:#43a047,stroke-width:3px
```

**The whole thing in one sentence:** Scribble, Form, Clean, AI builds it, Polish, PDF, Done.

For the full written walkthrough, see `WORKFLOW.txt`. For a standalone copy of these diagrams, see `WORKFLOW_VISUALS.md`.

---

## Privacy and Sovereign AI Doctrine

> **Privacy Note:** This pack itself stores no user data and performs no logging. However, cloud AI services may store or retain your inputs. Local AI is required for sensitive, regulated, or confidential information.

This pack is built on a **local-first, privacy-first** foundation:

- **This pack does not store user data.** Cloud AI services may retain inputs. Local AI is required for sensitive or regulated information.
- **Your data, your choice** — cloud path is optional and clearly separated from local path
- **Sandbox-ready** — run the entire workflow inside a virtual machine. Designed for local-only processing. Actual traceability depends on your device, OS, backups, and configuration.
- **Create and delete** — generate your review, export it, then remove all working files

If your work involves sensitive, classified, or regulated information, use the **local AI path** and consider running inside an isolated VM. See `tooling.txt` for details.

---

## Accessibility

> **Accessibility Note:** This pack is delivered as plain text and Markdown files. It does not include specialized accessible formats (such as tagged PDFs, large-print layouts, or screen-reader-optimized documents). Users who rely on assistive technologies may need to adapt or convert the content using their own tools.

---

## Output Style

Produce polished, professional workplace writing that is clear, structured, and easy to read.

Final reviews produced with this pack are:

- **Professional and studio-grade** — formatted, polished, and submission-ready
- **Honest** — strengths and growth areas presented fairly
- **Tone-adaptive** — formal corporate, friendly team-oriented, or neutral professional (you choose in the template)
- **Delivered as Markdown or PDF** — gorgeous either way

---

## Examples

The `examples/` folder contains anonymous mock reviews across different job types, plus the raw notes and prompts used to create them. Study these before your first run to see what good input looks like.

- **Pipeline walkthrough:** `raw_notes_*` → `before_*` → `after_*` files (see `examples/README.txt`)
- **Industry showcases:** `retail_associate_review_EXAMPLE.md` and `software_engineer_review_EXAMPLE.md` (finished output only)

---

## Need Help?

- **Workflow questions** → `WORKFLOW.txt` or `WORKFLOW_VISUALS.md` (visual diagrams)
- **Tool setup** → `tooling.txt`
- **Something went wrong** → `troubleshooting.txt`
- **Prompt reference** → `prompts/README.txt`

---

## Community & Security

- **Report a security issue** → `SECURITY.md` (do not post sensitive reports in public issues)
- **Contribute improvements** → `CONTRIBUTING.md`
- **Community standards** → `CODE_OF_CONDUCT.md`

---

## A Note on Quality

The quality of your final review depends almost entirely on the quality of your template input. Specific achievements with numbers, dates, and outcomes produce dramatically better results than vague bullet points. When in doubt, add one more sentence of detail.

---

*Performance Review Pack — MATTEBLACK STUDIOS*
*Local-first. Privacy-first. Studio-grade.*

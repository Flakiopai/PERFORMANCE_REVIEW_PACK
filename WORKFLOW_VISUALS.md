# Performance Review Pack — Visual Workflow

**By MATTEBLACK STUDIOS**

> **Disclaimer:** This workflow pack is not legal advice, HR advice, or employment-law guidance. Verify all facts before submission. Check your employer's AI-use policy before submitting AI-assisted content. AI-generated content may contain errors or hallucinations.

New to the pack? Start here if reading `WORKFLOW.txt` feels like homework. These diagrams show the same process — one detailed, one super simple.

**Legend:** Steps in *italics* in the text below are optional. Everything else is part of the normal path.

---

## Diagram 1 — Full Workflow (Beginner-Friendly)

Read left to right. Each box is one step. Paste your text into the matching file in `prompts/`, then copy the AI answer into the next step.

```mermaid
flowchart LR
    subgraph START["① GET YOUR THOUGHTS DOWN"]
        A["📝 Raw Notes<br/><i>templates/raw_notes_template.txt</i><br/><i>optional — messy is OK</i>"]
        B["📋 Fill the Template<br/>templates/INPUT_performance_review_BLANK.txt<br/>Answer every section honestly"]
    end

    subgraph CLEAN["② CLEAN UP <i>(optional)</i>"]
        C["✨ Clarity Rewrite<br/>prompts/01_rewrite_for_clarity.txt<br/>Turn messy notes into clean sections"]
        D["🎭 Set the Tone<br/>prompts/02_rewrite_for_tone.txt<br/><i>optional</i>"]
    end

    subgraph BUILD["③ BUILD THE REVIEW <i>(required)</i>"]
        E["📖 Expand Bullets<br/>prompts/03_expand_bullet_points.txt<br/>Bullets → full sentences"]
        F["🏆 Summarize Wins<br/>prompts/04_summarize_achievements.txt<br/>Distill your best achievements"]
    end

    subgraph FINAL["④ WRITE THE FINAL DRAFT<br/><i>pick ONE</i>"]
        G["👤 Employee Self-Review<br/>prompts/08_self_review_draft.txt"]
        H["👔 Manager Review<br/>prompts/07_manager_to_employee_review.txt"]
        I["📄 Generic Review<br/>prompts/05_generate_final_review.txt"]
    end

    subgraph FINISH["⑤ FINISH & TURN IN"]
        J["💎 Polish & Format<br/>prompts/09_polish_and_format.txt<br/>Studio-grade final pass"]
        K["✅ Double-Check<br/>Verify every fact, date, and number"]
        L["📤 Export PDF<br/>Cloud export or Pandoc / markdown-pdf"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    B -.->|"skip cleanup"| E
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

### Quick read of Diagram 1

| Step | What you do | File |
|---|---|---|
| Raw Notes | Brain-dump achievements, wins, and challenges | `templates/raw_notes_template.txt` |
| Fill Template | Move notes into the full structured form | `templates/INPUT_performance_review_BLANK.txt` |
| Clarity Rewrite | Ask AI to clean up messy input | `prompts/01_rewrite_for_clarity.txt` |
| Expand → Summarize | Required pipeline — flesh out, then tighten | `prompts/03_expand_bullet_points.txt` → `prompts/04_summarize_achievements.txt` |
| Role-Specific Final | **Pick one:** employee, manager, or generic | `prompts/08_self_review_draft.txt`, `07_manager_to_employee_review.txt`, or `05_generate_final_review.txt` |
| Polish | Final formatting pass | `prompts/09_polish_and_format.txt` |
| PDF Export | Save and submit | See `tooling.txt` |

**Stuck before you start?** Run `prompts/06_brainstorm_achievements.txt` — it is not shown in the diagram to keep things simple, but it helps when you cannot think of what to write.

---

## Diagram 2 — Super Simple (Cartoon Version)

Six steps. No jargon. If you only remember one picture, remember this one.

```mermaid
flowchart TD
    S1["🧠 STEP 1<br/>SCRIBBLE YOUR WINS<br/><br/>Jot down everything you did this year.<br/>Messy notes are fine!<br/><br/><i>templates/raw_notes_template.txt</i>"]
    S2["📝 STEP 2<br/>FILL IN THE FORM<br/><br/>Copy your scribbles into the big template.<br/>Bullet points = totally OK.<br/><br/><i>templates/INPUT_performance_review_BLANK.txt</i>"]
    S3["🧹 STEP 3<br/>CLEAN IT UP<br/><br/>Ask AI to fix messy writing.<br/>Skip this if your notes are already neat.<br/><br/><i>prompts/01_rewrite_for_clarity.txt</i>"]
    S4["🤖 STEP 4<br/>LET AI BUILD YOUR REVIEW<br/><br/>Run 3 prompts in a row:<br/>Expand → Summarize → Pick your final draft<br/>(employee OR manager OR generic)<br/><br/><i>03 → 04 → 08 or 07 or 05</i>"]
    S5["✨ STEP 5<br/>MAKE IT SHINY<br/><br/>One last AI pass for polish.<br/>Read it yourself — fix anything wrong!<br/><br/><i>prompts/09_polish_and_format.txt</i>"]
    S6["🎉 STEP 6<br/>SAVE AS PDF & SUBMIT<br/><br/>Export, double-check the facts,<br/>turn it in. You're done!<br/><br/><i>See tooling.txt</i>"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6

    style S1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style S2 fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    style S3 fill:#fff9c4,stroke:#f9a825,stroke-width:2px
    style S4 fill:#e8eaf6,stroke:#3949ab,stroke-width:3px
    style S5 fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
    style S6 fill:#e8f5e9,stroke:#43a047,stroke-width:3px
```

### The whole thing in one sentence

**Scribble → Form → Clean → AI builds it → Polish → PDF → Done.**

---

## Where to go next

| I want to… | Open this |
|---|---|
| Full written instructions | `WORKFLOW.txt` |
| Set up ChatGPT, Ollama, etc. | `tooling.txt` |
| Something broke | `troubleshooting.txt` |
| See a finished example | `examples/` folder |
| Prompt cheat sheet | `prompts/README.txt` |

---

*Performance Review Pack — MATTEBLACK STUDIOS*
*Local-first. Privacy-first. Studio-grade.*

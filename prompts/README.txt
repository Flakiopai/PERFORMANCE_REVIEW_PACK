Disclaimer:
This workflow pack is not legal advice or HR advice.
Verify all facts before submission.
Check your employer's AI-use policy before submitting AI-assisted content.
AI-generated content may contain errors or hallucinations.

================================================================================
  PERFORMANCE REVIEW PACK — PROMPTS INDEX
  By MATTEBLACK STUDIOS
================================================================================

HOW TO USE THESE PROMPTS
────────────────────────
Visual overview: WORKFLOW_VISUALS.md (diagram of this pipeline)

1. Fill out templates/INPUT_performance_review_BLANK.txt first
   (or prompts/00_PERFORMANCE_REVIEW_TEMPLATE.txt — same structure)
2. Copy the entire contents of each prompt file into your AI tool
3. Paste your completed template below the prompt where indicated
4. Run prompts in the order listed below
5. Use the output of each step as input for the next


PROMPT PIPELINE ORDER
─────────────────────

  STEP  FILE                              WHEN TO USE
  ────  ────────────────────────────────  ──────────────────────────────────
  00    00_PERFORMANCE_REVIEW_TEMPLATE    Fill out first (see templates/)
  opt   06_brainstorm_achievements        When you are stuck or need ideas
  opt   01_rewrite_for_clarity            When your notes are messy or unclear
  opt   02_rewrite_for_tone               When you want to set voice early
  req   03_expand_bullet_points           Always — expands your input
  req   04_summarize_achievements         Always — distills your wins
  req*  05_generate_final_review          Generic complete review
  req*  07_manager_to_employee_review     Managers: use INSTEAD of 05
  req*  08_self_review_draft              Employees: use INSTEAD of 05
  rec   09_polish_and_format              Always recommended before export

  req = required    req* = pick ONE of 05, 07, or 08    opt = optional    rec = recommended


TIPS
────
- Paste the full prompt AND your content in a single message
- Start a new AI conversation for each person (managers doing batch reviews)
- Add "Do not invent facts. Only use information I provide." to any prompt
  if your AI tool tends to hallucinate
- See examples/prompts_used_log_EXAMPLE.txt for a real pipeline walkthrough
- Step 3 uses 08 (self-review) instead of 05 — pick ONE generation prompt per review


================================================================================
  Performance Review Pack — MATTEBLACK STUDIOS
================================================================================

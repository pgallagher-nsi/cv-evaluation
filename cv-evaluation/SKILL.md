---
name: cv-evaluation
description: "Batch CV evaluation skill for any job position. Use when the user wants to: evaluate, score, rank, shortlist, or screen multiple CVs or resumes; assess a pool of candidates against a set of qualifications; produce a scored spreadsheet from a folder of applications. Trigger phrases: 'evaluate CVs', 'score CVs', 'rank candidates', 'shortlist candidates', 'evaluate resumes', 'score resumes', 'evaluate applications', 'screen candidates', 'candidate evaluation', 'CV screening', 'applicant scoring', 'assess candidates', 'score applications'. Do NOT trigger for single-CV tasks ('review my CV', 'improve my CV', 'tailor this resume') — those are individual document tasks, not batch evaluations."
license: MIT
---

# CV Evaluation Skill

## Overview

This skill runs a structured, end-to-end batch evaluation of CVs against a user-defined set of qualifications. It is fully generic — the job title, qualifications, weights, languages, and file structure are all derived from user input at runtime. Nothing is assumed.

The workflow has five phases:
1. Context gathering (structured questions → plan → approval)
2. Pre-flight (folder access, file inventory, OneDrive sync check, state files)
3. CV extraction (text extraction with failure handling)
4. Scoring in batches (rubric-based, context-managed, checkpointed)
5. Excel output (formatted scorecard with all raw + weighted scores)

An optional sixth phase runs a Gemini-powered independent claims audit (Track A) and statistical bias check (Track B). This requires the user to provide a Gemini API key and run a Python script locally.

**Do not generate an HTML dashboard** unless the user explicitly requests one.

---

## PHASE 0 — Context Gathering

### Step 1: Ask four structured question sets using AskUserQuestion

Do not proceed past Phase 0 without completing all four. Present them in two rounds of two questions each (AskUserQuestion supports up to 4 questions per call).

**Round 1 — Job and file structure:**

Question 1 — File structure:
- One folder per candidate (each folder named after the applicant, containing their CV and other files)
- All CVs in one flat folder (no subfolders, all files mixed together)
- Uploaded files (user will attach CVs directly in the conversation)
- Other (ask user to describe)

Question 2 — CV languages expected:
- English only
- French only
- Mixed English and French
- Other language(s) — ask user to specify
- Unknown — I will detect language per CV

**Round 2 — Qualifications and output:**

Question 3 — Qualification weighting:
- I will provide a prioritised list (most important first) and you assign weights
- Equal weight for all qualifications
- I want to assign specific numerical weights myself

Question 4 — QA audit:
- Yes — include optional Gemini claims audit after scoring (I will provide an API key)
- No — Excel scorecard only

### Step 2: Gather free-text inputs via follow-up messages

After the AskUserQuestion responses, ask the user in a single follow-up message:

1. **Job title** — what position is being hired for?
2. **Required qualifications** — ask the user to list them. If they provided a prioritised list (Q3 option 1), confirm the order. If equal weights, just collect the list.
3. **Folder location** — if one-folder-per-candidate or flat folder: ask the user to select the folder in Cowork (using request_cowork_directory if not already connected), or confirm the path already mounted.
4. **Gemini API key** — if they chose QA audit: ask them to paste it now (it will only be used for this session).

### Step 3: Construct the scoring rubric

From the qualifications provided, build a rubric table:

| ID | Criterion (from user input) | Weight | Max weighted |
|----|----------------------------|--------|--------------|
| a  | [Qualification 1]          | ×W1    | 5×W1         |
| b  | [Qualification 2]          | ×W2    | 5×W2         |
| …  | …                          | …      | …            |

**Weight assignment rules:**
- If user provided a priority order: assign weights in descending steps. For up to 5 criteria, use ×3/×3/×2/×2/×1. For 6-9 criteria, use ×3 for top 2, ×2 for middle tier, ×1 for lowest tier. Never assign ×0.
- If equal weights: all criteria ×1, or all ×2 if the user wants differentiation.
- If user assigns their own weights: use exactly as given, confirm the maximum total.

**Language scoring (if fluency in specific languages is a criterion):**
Score each claimed language individually on: Native/Fluent = 5, Advanced/Professional = 4, Intermediate = 3, Basic/Conversational = 2, Not claimed = 0. Average the two required languages and round to nearest whole number. Monolingual candidates (only one of the required languages claimed) are capped at 3 overall for that criterion.

**General scoring scale (applies to all criteria):**
- 5 = Explicitly demonstrated, strong evidence in CV
- 4 = Clearly present, minor gaps
- 3 = Present but limited or indirect evidence
- 2 = Mentioned but vague or unverifiable
- 1 = Barely relevant or implied only
- 0 = No evidence whatsoever

### Step 4: Present the plan for approval

Before touching any files, present a written plan covering:
- Job title and number of candidates (if known)
- The full scoring rubric with weights and maximum total
- The processing approach (batch size, memory checkpoint)
- Output format
- Whether QA audit is included
- Any flags already identified

Wait for explicit user approval before proceeding to Phase 1.

---

## PHASE 1 — Pre-flight

### 1a. Verify folder access and count candidates

If the folder structure is one-folder-per-candidate:
- List all subdirectories in the target folder
- Count them — report the total to the user
- Check for any obviously non-candidate folders (e.g., `_Archive`, `Notes`) and exclude them

If flat folder (all CVs together):
- List all PDF/DOCX/DOC files
- Each file is treated as one candidate — the filename is the candidate name
- Report total count

### 1b. Check for OneDrive/SharePoint cloud-only placeholders

**This check is critical and must not be skipped.**

Attempt to read 10–20 bytes from a sample of 3–5 files. If files throw [Errno 22] Invalid argument or return 0 bytes, they are cloud-only placeholders — the content exists in the cloud but has not been downloaded locally.

**If cloud-only files are detected**, instruct the user to run this PowerShell command (adapt the path to their folder):

```powershell
Get-ChildItem "FOLDER_PATH" -Recurse -File | ForEach-Object { $null = [System.IO.File]::OpenRead($_.FullName); Write-Host $_.Name }
```

Wait for the user to confirm before retrying.

### 1c. Create state files

Before any scoring begins, create two files in the target folder:

**`memory.md`** — contains: the scoring rubric and weights, the general scoring scale, the language sub-rubric (if applicable), the full candidate list with processing status (pending/done/flagged), all confirmed special-handling flags, the current batch progress, and the top scorers list (updated after each batch). Re-read `memory.md` at the start of every batch.

**`progress.csv`** — headers: `candidate, [criterion_a_raw, …], [criterion_a_wtd, …], total_weighted, notes, data_quality`. Append after each batch — never hold all results in memory at once.

---

## PHASE 2 — CV Extraction

### 2a. Identifying the CV file per candidate

For one-folder-per-candidate structure, scan each folder for files matching these keywords (case-insensitive): `cv`, `curriculum vitae`, `resume`, `resumé`. Accept PDF, DOCX, and DOC formats.

**If multiple CV files found:** use the largest file by size; flag the candidate noting which file was selected and what was ignored.

**If no CV keyword in filename:** list all files present to the user; ask which to use; do not score until confirmed.

**If folder is empty or contains no PDF/DOCX/DOC:** mark as MISSING; score all zeros; keep in output to maintain candidate count.

### 2b. Filename sanitisation

Before attempting to open any file, check for double (or more) spaces in the filename. On Linux FUSE mounts (SharePoint/OneDrive synced folders), filenames with double spaces throw `[Errno 22] Invalid argument` and cannot be opened. Rename in-place using `os.rename()` to replace multiple consecutive spaces with a single space.

### 2c. Text extraction — priority order

Attempt extraction in this order, stopping at the first method that returns > 100 characters of text:

1. **pdftotext** (for PDFs) — fastest, most accurate for text-based PDFs
2. **python-docx** (for DOCX) — extract paragraphs and table cells
3. **LibreOffice → pdftotext** (for DOC files, or DOCX with text-box content) — convert to PDF first, then extract. Use: `libreoffice --headless --convert-to pdf file.docx --outdir /tmp/`
4. **Tesseract OCR** (for scanned PDFs) — last resort; flag result as OCR in data quality column. Note: Tesseract may lack French language pack in some environments; flag if only English available.

**CRITICAL: Never cap or truncate extracted CV text.** Extract the full document regardless of length. Truncating text is the primary risk for scoring errors — a candidate's key qualifications (e.g., senior role titles, relevant degrees) may appear after the first 8,000 characters. Use batching to manage context, not text truncation.

### 2d. Data quality flags

Assign one of these flags per candidate (used in the Excel output):

| Flag | Meaning |
|---|---|
| OK | CV found, fully machine-readable, complete text extracted |
| OCR | Extracted via Tesseract — character accuracy may be reduced |
| PARTIAL | Extraction returned text but appeared incomplete (very short for a CV) |
| FLAG | CV file ambiguous — user input required before scoring |
| MISSING | No files or no CV file found in folder |
| ZERO | Candidate scored all zeros by instruction (wrong CV, no CV, duplicate, etc.) |

Save all extracted texts and metadata to a JSON file (e.g., `cv_extracts.json`) before scoring begins.

---

## PHASE 3 — Scoring

### 3a. Batch size and context management

Score candidates in batches of 15. After each batch:
1. Write results to `progress.csv` immediately
2. Update `memory.md` with batch completion status and current top scorers
3. Re-read `memory.md` before starting the next batch to recalibrate

Do not hold all CV texts in active context simultaneously. Load only the current batch.

### 3b. Scoring each candidate

For each candidate, read the full extracted CV text and score 0–5 on each criterion using the rubric constructed in Phase 0. Apply weights. Write a notes summary of ≤100 words in the output language specified by the user (default: English), citing specific evidence from the CV (titles, employers, years, degrees, countries). Identify 1–2 key strengths and 1 key gap or uncertainty.

Record both raw scores and weighted scores.

### 3c. Special handling rules

**Zero-score candidates (all zeros):** Candidates with no CV, wrong CV, or duplicate applications should be scored zero but retained in the output to maintain the candidate count. Include a clear explanation in the notes column.

**Duplicate applications:** If two folders appear to belong to the same person (matching email address, phone number, or near-identical name), flag both to the user. Zero-score the duplicate; retain the original.

**Truncation risk:** If a CV appears to have been cut off mid-content (e.g., work history starts but no education section appears, or the file is unusually short for a senior candidate), flag in data quality and note the uncertainty in the score. Offer to re-extract at full length.

### 3d. Flagging items for user input

When you encounter a FLAG-status candidate, do not stop the entire batch — record the flag in `memory.md`, continue processing the rest, and present all flags to the user at the end of the batch (or at natural pause points) for resolution.

---

## PHASE 4 — Excel Output

### 4a. Read the xlsx SKILL.md before building the Excel file

Always invoke the xlsx skill before generating the output file to ensure correct formatting, formula usage, and LibreOffice recalculation.

### 4b. Required structure

**Sheet 1 — Scores**

Sorted by total weighted score descending. Columns:

| Column(s) | Content |
|---|---|
| Rank | Sequential rank; star symbol (★) for top-tier candidates |
| Candidate Name | As provided in folder/filename |
| Raw scores | One column per criterion (0–5) |
| Weighted scores | One column per criterion (raw × weight) |
| Total weighted | Sum of all weighted scores |
| Notes | ≤100-word summary (in specified language) |
| Data Quality Flag | OK / OCR / PARTIAL / FLAG / MISSING / ZERO |

**Top-tier threshold:** Highlight candidates scoring ≥ a natural break point in the distribution. If no natural break is evident, highlight the top 10% or top 5 candidates, whichever is larger. Use gold fill for top tier, light alternating blue/white for the rest, grey for zero-score candidates.

**Sheet 2 — Legend**

Include: the full scoring rubric with weights, the general 0–5 scale definition, the language sub-rubric (if applicable), colour coding guide, and any special flags or notes about the evaluation.

### 4c. Save location

Save the Excel file to the user's selected workspace folder. Provide a `computer://` link for direct access.

---

## PHASE 5 — QA Audit (Optional)

Only proceed with this phase if the user opted in during Phase 0 and has provided a Gemini API key.

### 5a. Track A — Claims Audit

**Purpose:** Have an independent AI model (Gemini) verify whether specific factual claims in your scoring notes are actually supported by the source CV text.

**Scope:** Top 25 candidates by weighted score (or fewer if the total pool is smaller).

**What to verify per candidate (7 claims):** Senior title confirmation; years in role; donor/funder explicitly named in CV; degree level and field; language claims and stated proficiency levels; budget or team size cited; geographic location relevant to the role.

**Script delivery approach:** The Cowork sandbox cannot make outbound calls to the Gemini API due to network proxy restrictions. Instead, generate a self-contained Python script that the user runs on their local machine. The script must:
- Read full CV text from a JSON file (written by Phase 2)
- Read structured claims from a claims JSON file (generated by you)
- Call Gemini API with thinking mode disabled: `thinking_config=types.ThinkingConfig(thinking_budget=0)`
- Include retry logic for 503 overload errors (exponential backoff: 8s, 16s, 24s)
- Extract JSON from model response robustly (handle markdown code fences and reasoning tokens by using `re.search(r'\{[\s\S]*\}', raw)` to find the JSON block)
- Write results to an Excel audit worksheet
- Auto-detect the correct Gemini model name at runtime using `client.models.list()` — never hardcode a model name with a date suffix as these change frequently
- Use `max_output_tokens=3000` minimum to avoid truncated JSON responses

**Decision rules:**
- ≥2 Incorrect claims for one candidate → re-score that candidate
- >20% of all checks Incorrect across the pool → flag systemic concern; do not finalise shortlist until reviewed
- Unverifiable claims → note in data quality; no score change unless the claim is critical to a top-tier candidate's ranking

### 5b. Track B — Bias Check

Run this automatically (no external API needed) against the full scored dataset. Check these seven dimensions and report findings:

1. **Score distribution** — mean, median, stdev, band histogram. Flag if bimodal or unusually flat.
2. **CV language bias** — compare mean scores of foreign-language CVs vs. primary-language CVs. Note: some gap is expected if the role requires experience with specific donor organisations; flag only if the gap exceeds what the criteria weights would predict.
3. **Title keyword inflation** — do candidates whose CVs contain the exact job title score higher on the most-weighted criterion vs. equivalent candidates who use synonymous titles?
4. **CV length correlation** — Pearson r between CV text length and total score. Flag if r > 0.3.
5. **Criteria intercorrelation** — check pairs of criteria for r > 0.85. High correlation suggests double-counting the same underlying competency. Flag for future rubric refinement.
6. **Geographic/demographic clustering** — if the role has a geographic preference criterion, check whether candidates from that region score inflated on non-geographic criteria.
7. **Data quality penalty** — do candidates with PARTIAL or FLAG data quality flags score significantly lower than OK candidates with equivalent profiles? Flag if gap > 10 pts.

### 5c. Findings report

After Track A and Track B complete, produce a one-page findings report (Excel file) covering: total claims checked, error rate, any re-scored candidates, bias check results for all seven dimensions, and a clear go/no-go recommendation on the shortlist.

---

## TECHNICAL GUIDANCE — Key Patterns and Failure Modes

### OneDrive/SharePoint sync
Cloud-only placeholder files appear in the filesystem but throw errors when opened. Always test-read before attempting extraction. The PowerShell force-download script is the correct remedy — do not attempt workarounds.

### LibreOffice availability
LibreOffice is available in the Cowork sandbox as `libreoffice --headless`. Use it for:
- Converting .doc → .docx (python-docx cannot read .doc)
- Converting DOCX with text-box content → PDF (text boxes are invisible to python-docx paragraph extraction)
- Converting any office document → PDF for pdftotext extraction

### Gemini API limitations
- The Cowork Linux sandbox cannot reach the Gemini API (proxy blocks outbound calls to Google). Always generate a local Python script for the user to run.
- Model names with date suffixes (e.g., `gemini-2.5-flash-preview-05-20`) change without notice. Always auto-detect.
- Gemini 2.5 Flash uses thinking mode by default, which corrupts JSON output. Always disable it explicitly.
- 503 overload errors are common under load. Always implement retry with backoff.

### Context window management
Scoring 50+ candidates in one session risks context compaction. Mitigations:
- Write to `progress.csv` after every batch — this is the source of truth
- Keep `memory.md` updated as a re-entry point
- Load CV texts one batch at a time — never all at once
- If compaction occurs mid-task, re-read `memory.md` and resume from the last completed batch

### Batch scoring consistency
Scoring drift (criteria applied more generously early vs. late in a large pool) is a real risk. Re-read the rubric from `memory.md` before every batch of 15 to recalibrate. If the user notices inconsistency in partial results, offer a targeted re-score of any batch.

---

## DECISION REFERENCE

| Situation | Action |
|---|---|
| No CV file found | Zero-score; note "No CV found"; retain in output |
| Wrong CV submitted (confirmed by user) | Zero-score; note reason; retain in output |
| Duplicate application (same email/phone) | Zero-score the duplicate; note it; retain |
| CV text < 200 chars after all extraction methods | Mark PARTIAL; score with uncertainty noted |
| CV text appears truncated (no education/early career) | Flag; offer full re-extraction; score conservatively |
| Multiple CV files in folder | Use largest; flag; note other files |
| Track A: ≥2 Incorrect claims | Re-score from scratch using corrected information |
| Track A: Unverifiable claim | Note in data quality; no automatic re-score |
| Track B: Criteria r > 0.85 | Note for rubric refinement; do not change scores |
| User asks to add new candidates mid-evaluation | Extract and score new candidates; append to CSV; rebuild Excel |

# cv-evaluation

A Claude skill that scores a batch of CVs against the qualifications for a job and produces a ranked,
scored Excel file. It is built for hiring managers and HR staff who need to screen dozens of applicants
for one position in a consistent, documented way.

## What you get

An Excel scorecard with two sheets:

1. **Scores**: one row per candidate, ranked by total weighted score, with a raw score (0 to 5) and a
   weighted score for each qualification, a note of up to 100 words citing evidence from the CV, and a
   data quality flag. Top-tier candidates are highlighted.
2. **Legend**: the rubric and weights, the 0 to 5 scale, the color key and any notes about the
   evaluation.

With the optional quality check (see below) you also get a findings report: how many of Claude's claims
about the top candidates a second AI model confirmed, any re-scored candidates, seven bias checks and a
go or no-go recommendation on the shortlist.

## How it works

1. Claude asks how the CVs are stored, which languages to expect, how to weight the qualifications and
   whether to run the quality check. It then asks for the job title, the qualifications and the folder,
   builds a weighted rubric and waits for your approval.
2. It checks it can open the files (including cloud-only OneDrive or SharePoint files) and counts the
   candidates.
3. It extracts the full text of every CV (PDF, Word or scanned) without truncating it.
4. It scores candidates in batches of 15, saving progress after each batch so a long session can
   resume.
5. It builds the Excel scorecard.

### Optional quality check

- **Claims audit**: Google's Gemini model checks seven factual claims per candidate for the top 25
  candidates against the CV text. Claude cannot reach the Gemini API from its workspace, so it writes a
  Python script that you run on your own computer. As written, the skill asks you to paste your Gemini
  API key into the conversation for this; see Limits.
- **Bias check**: run by Claude without any outside service. It looks at score distribution, CV
  language, job-title keywords, CV length, overlap between criteria, geography and data quality.

## Safeguards built in

- Every candidate stays in the output, including those with missing, wrong or duplicate CVs, scored
  zero with the reason noted, so the output keeps one row per candidate found.
- CV text is never truncated, so qualifications late in a long CV are not missed.
- When a candidate has several CV files, Claude scores the largest and flags the choice. When no file is
  named as a CV, Claude asks you which to use. Scoring of the other candidates continues meanwhile.
- The rubric is re-read before every batch to limit scoring drift across a large pool.

## Requirements

- Claude with skills and code execution turned on. The skill was written for Claude's Cowork mode,
  which can open a folder on your computer.
- Claude's built-in `xlsx` skill, for the Excel file.
- For the optional claims audit: Python on your own computer and a Gemini API key.

## Set up

1. Download this repository.
2. Zip the `cv-evaluation` folder (the folder itself, with SKILL.md inside it) and add it as a skill in
   Claude's settings.

There is nothing to configure. Claude asks for the job, qualifications, weights and folder each time.

## Use

Put the CVs in one folder (or one folder per candidate), or attach them to the conversation, and ask in
plain words, for example:

> Evaluate the CVs in this folder for the project coordinator position and give me a ranked shortlist.

## Limits

- The scores reflect what each CV says. Claude does not check claims against references, certificates
  or outside sources.
- Scanned CVs are read with OCR, which can misread text; those candidates are flagged.
- The skill changes the CV folder. It renames files whose names contain double spaces (these cannot be
  opened on some synced folders), and it writes working files there: `memory.md`, `progress.csv`, an
  extracted-text JSON file and, with the quality check, a claims file, the audit script and its
  results. These contain candidate data; delete them when you no longer need them. Work on a copy of
  the folder if the originals must stay untouched.
- CVs are personal data. The optional claims audit sends CV text to Google. Check your organization's
  data protection rules, and any consent applicants gave, before using it.
- Pasting an API key into a conversation exposes it in the chat history. Use a key created for this
  purpose, limit its permissions, and delete it once the audit is done.
- Automated screening can carry bias. The scorecard supports a human decision; it does not replace one.
  Check the scores and notes for your shortlisted candidates against their CVs before relying on them.

## License

MIT. See [LICENSE](LICENSE).

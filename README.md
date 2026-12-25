# security-questionnaire-kit

A single-file, dependency-free reference kit for answering UK / EU / US
vendor-security questionnaires. It contains 32 real assessment questions
across the six control domains buyers ask about most, mapped to the
standards those buyers cite, plus an evidence index and a regulatory map.

No answers are pre-filled. Every question starts as **Not assessed** and is
only changed after the named evidence exists and has been reviewed.

## Repository layout

    security-questionnaire-kit/
    ├── security_questionnaire_kit.html   # the entire kit (single file)
    └── README.md                         # this file

There are no other files. No build step, no dependencies, no server.

## Requirements

Any modern browser. That is all. The file uses only inline CSS and
vanilla JavaScript.

## Setup

    git clone https://github.com/<your-username>/security-questionnaire-kit.git
    cd security-questionnaire-kit

Open `security_questionnaire_kit.html` in a browser — double-click works,
or use `file://` in the address bar. There is no install step.

## Usage

The kit has four tabs:

1. **Questionnaire** — 32 questions across 6 domains
   - Access Control & Identity (6)
   - MFA & Authentication (5)
   - Backup & Recovery (5)
   - Incident Response (5)
   - Encryption & Key Management (5)
   - Subprocessors & Data Protection (6)

   Each row has four columns:

   | Column | Purpose |
   |---|---|
   | Question | The control being assessed, with the governing standard as a small reference tag |
   | Required proof / evidence | The document or configuration export a buyer will accept |
   | Quick fix if missing | The concrete change to close the gap |
   | Status | Not assessed / Compliant / Partial / Gap / Not applicable |

2. **Evidence Index** — 29 master evidence items. Tick an item only when
   the document exists, is dated, and has a named owner. Progress saves
   automatically.

3. **Regulatory Map** — maps each question theme to the US driver
   (SOC 2 Common Criteria) and the UK / EU driver (UK GDPR, EU GDPR,
   ICO guidance), plus the minimum evidence.

4. **How To Use** — seven-step workflow for running an assessment.

## Search and filter

- The search box filters across question text, evidence text, fix text,
  and standard references. Case-insensitive, live.
- The domain dropdown filters to one domain at a time.
- The counter shows `X of Y questions` for the current filter.

Both filters combine. Clearing the search and setting the domain to
**All domains** restores the full list.

## Status changes and persistence

Changing any status dropdown updates:

- The row's colour (green / amber / red / purple / grey)
- The `N of 32 questions assessed` line under the toolbar
- `localStorage` under key `sqk-state-v1`

Evidence checkboxes save to the same key. Closing the browser and reopening
the file restores every status and checkbox. **Reset** clears both and asks
for confirmation first.

## Export workflow

Two export buttons in the Questionnaire toolbar:

### Export Markdown

Produces a `.md` file named `security-questionnaire-YYYY-MM-DD.md`. Contents:

1. Header with generation timestamp
2. Summary table counting each status
3. One section per domain
4. One block per question with Status, Required evidence, Quick fix, Reference
5. Footer note confirming no answers were auto-filled

Use this for narrative reports to a buyer or for attaching to a proposal.

### Export CSV

Produces a `.csv` file named `security-questionnaire-YYYY-MM-DD.csv` with
columns:

    Domain ID, Domain, Question ID, Question, Status,
    Required Evidence, Quick Fix, Reference

CSV quoting is applied for commas, quotes, and newlines. Use this to load
the current state into a spreadsheet or a GRC tool.

Both exports reflect exactly what is on screen — no invented answers, no
placeholder text.

## Scope

This kit covers the six control domains that appear in almost every UK /
EU / US vendor questionnaire. It is a question-and-evidence reference, not
a certification. It does not replace:

- A SOC 2 report
- An ISO 27001 certificate
- Legal advice on a DPA, SCCs, or a Transfer Impact Assessment

The regulatory references are accurate as of the standards cited: GDPR
Articles 28, 32, 33, 44–49; UK GDPR and ICO supplier due diligence
guidance; SOC 2 Trust Services Criteria CC6, CC7, CC9, A1, C1; ISO 27001
Annex A.5 and A.8; NIST SP 800-52 Rev. 2; NIST SP 800-63B.

## Design decisions

- **Single file.** Everything lives in `security_questionnaire_kit.html`.
  Reading the file end to end is enough to understand the entire kit.
- **Light editorial theme.** Palette: `#FEF5ED` background, `#D3E4CD` soft
  surface, `#ADC2A9` borders, `#99A799` muted text, `#3D90D7` accent.
- **No pre-filled compliance answers.** Every status starts as
  *Not assessed*. The kit cannot manufacture a compliant answer — the
  assessor must produce evidence and set the status.
- **Real standards only.** Every question cites the specific rule that
  drives it. No invented framework names, no placeholder references.
- **Standard library only.** No external fonts, scripts, or CSS. Works
  offline.

## License

Add a license of your choice at the root of the repo if you plan to publish
it. MIT is a reasonable default for a reference kit of this size.

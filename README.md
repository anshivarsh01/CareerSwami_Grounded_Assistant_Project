# CareerSwami — Grounded Handbook Assistant
**Project 1: Build an assistant that refuses to answer what it does not know**

## What to open first
1. `index.html` — run the interactive assistant in a modern browser (no installation/server required).
2. `PROJECT_REPORT.md` — project brief, requirements, source claims, quality criteria, design and limitations.
3. `prompt_pack.md` — versioned system prompt and instruction rationale.
4. `test_cases.csv` — expected-evidence test set written before the prompt.
5. `evidence_log_template.csv` — record actual runs, model/version, transcript excerpts and conclusions.

## Run the assistant
Double-click `index.html`, or open it from Chrome/Edge. Ask questions about the fictional club handbook. The app uses a deliberately small, deterministic rules-and-keyword retrieval layer so it cannot invent policies from a language model. It displays claim IDs and source excerpts for supported answers and routes uncovered questions to the fictional coordinator.

## Important honesty note
The interactive demo is a local prototype, not a production AI integration. Its matching rules are intentionally transparent and limited. The test cases are **expected results**, not claimed test results. Run each case, record the actual output, browser/app version and date in `evidence_log_template.csv`, then write your conclusion. Do not claim tests passed until you have run them.

## Fictional source
The club and coordinator are fictional. The brief names a coordinator but does not provide a personal name or contact details. Therefore the assistant directs users to “the club coordinator” without inventing contact information.

## Suggested submission
Upload this complete folder to Google Drive/GitHub/Notion with view access enabled. Keep the original files. Use a filename such as `CS_artificial-intelligence-prompt-eng_YourName_v1`.

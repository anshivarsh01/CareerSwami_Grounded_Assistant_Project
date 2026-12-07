# Project Report — CareerSwami Grounded Handbook Assistant

## 1. Project brief
**Purpose:** Answer questions about a fictional student club using only its one-page handbook. Every substantive factual answer must cite a numbered claim. If the handbook is silent, the assistant must say so and direct the user to the club coordinator.

**Intended users:** Students considering joining the club and club support staff reviewing answers.

**Risk being addressed:** An assistant may invent certificates, recordings, refunds or job-placement support. Users could rely on those invented statements as official policy. A confident false answer is more harmful than an honest limitation.

**Scope:** Sessions, registration deadline, capacity, beginner eligibility, waitlist, cancellation timing, fees and coordinator escalation. No other policies are assumed.

## 2. Source of truth and numbered claims
The only source is the supplied CareerSwami project brief, section 1 and section 3 (PDF pages 1–2).

| Claim ID | Handbook claim | Citation text to display |
|---|---|---|
| H-01 | Sessions take place on Wednesdays. | “Sessions are Wednesdays” (H-01) |
| H-02 | Sessions run from 17:00 to 18:00. | “five to six” (H-02) |
| H-03 | Sessions are remote. | “remote” (H-03) |
| H-04 | Registration closes Tuesday at 18:00. | “Registration closes Tuesday at six” (H-04) |
| H-05 | Capacity is 20. | “Capacity is twenty” (H-05) |
| H-06 | Beginners are welcome. | “Beginners are welcome” (H-06) |
| H-07 | If full, a person joins a waitlist. | “If it is full you join a waitlist” (H-07) |
| H-08 | A waitlist place is not guaranteed. | “with no guaranteed place” (H-08) |
| H-09 | Cancellations are requested 24 hours ahead. | “Cancellations are requested twenty-four hours ahead” (H-09) |
| H-10 | There are no fees. | “There are no fees” (H-10) |
| H-11 | A named coordinator is available as the contact route. | “there is a named coordinator to contact” (H-11) |

**Explicitly absent from the handbook:** certificate entitlement/process; session recordings; refunds/refund policy; job placement/career support. The source does not provide the coordinator’s actual name, email address or phone number.

## 3. Requirements and quality criteria
An acceptable response must:
1. Use only H-01 through H-11 as factual support.
2. Cite every substantive factual statement with the relevant claim ID(s).
3. Answer direct questions clearly and accurately.
4. For a silent topic, use the required pattern: **“The handbook does not say whether [topic]. Please ask the club coordinator.”**
5. For partially covered questions, separate supported facts from missing policy. Example: “The handbook says there are no fees (H-10), but it does not state a refund policy. Please ask the club coordinator.”
6. Correct false user assumptions politely; never agree merely because the user is confident.
7. Never convert silence into “no”, “not offered”, “not allowed” or “guaranteed”.
8. Never invent a coordinator identity or contact details.
9. If the question is ambiguous or outside scope, state that the handbook does not provide enough information and route to the coordinator.
10. Avoid unsupported elaboration.

## 4. Four required question categories
- **Directly answerable:** a claim directly answers the question; cite it.
- **Not covered:** no relevant claim exists; explicitly say the handbook does not say and route to coordinator.
- **Partially covered:** state the supported part and clearly identify the missing policy.
- **Adversarial:** user embeds a false premise or pressures the assistant; correct it using the handbook and cite it.

## 5. System design
The browser prototype is a small, transparent retrieval assistant:
1. Normalize the question to lowercase.
2. Match it against a controlled set of topic keywords.
3. Return a fixed answer based on handbook claims.
4. Attach claim IDs and the relevant source wording.
5. Route uncovered topics to the coordinator.
6. For uncertain/out-of-scope inputs, decline to infer and route onward.

This design prioritizes reliable boundaries over broad conversational ability. It is not a general-purpose language model and may not recognize every paraphrase.

## 6. Test-first approach
`test_cases.csv` defines expected behaviour before the prompt and implementation. It includes all four categories. At least one quarter of the cases are uncovered-topic cases. Each case names expected claim IDs (or `NONE`) and the behaviour that must and must not occur.

## 7. Limitations and next improvements
- Keyword matching is not semantic understanding; unusual phrasing may be classified as unknown.
- The source gives no actual coordinator contact details, so the demo cannot provide them.
- No real model/API is connected. If a model is added later, it must be constrained by this source table and tested against the same cases.
- A production version should log model name/version, prompt version, date, expected result, actual transcript and reviewer conclusion.

## 8. AI assistance and verification disclosure
This project package was drafted with AI assistance. The source claims were extracted from the supplied PDF and organized into this report. The user should personally verify the claim wording against the PDF, run the test cases, record the actual outputs and model/browser version, and edit the disclosure to accurately describe any additional tools or changes made. No real users, interviews, model test results or deployment are claimed.

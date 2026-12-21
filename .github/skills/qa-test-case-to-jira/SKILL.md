---
name: qa-test-case-to-jira
description: Turn requirements, user stories, acceptance criteria or UI screenshots into detailed, traceable manual test cases (positive, negative, boundary, calculation, state and end-to-end flows), check coverage and quality, get QA approval, save a Markdown test suite, and optionally publish the approved cases as Jira Tasks. Use whenever the user asks to write, design, generate, expand, improve or review test cases, test scenarios or a test suite from a spec, PRD, checklist or screenshots, or to push test cases to Jira, including Vietnamese requests such as "viết test case", "tạo test case từ requirement", "thiết kế test case", "bổ sung test case", "đẩy test case lên Jira", even when the user does not mention Jira or this skill by name.
---

# QA Test Case to Jira

Turn requirements and screenshots into manual test cases that a tester can run without asking the author a single question, show that they cover the requirements, and, only after QA approval, publish them to Jira and save them as Markdown.

Two ideas drive everything below:

- **Derive expected behaviour, choose test data.** Expected results must come from the sources. The data a test uses (names, addresses, quantities, invalid values) is the tester's choice, so pick concrete values and write them down. Mixing the two up causes both common failures: vague cases from an author afraid to pick data, and cases that assert behaviour nobody specified.
- **Certainty changes a case's label, not its existence.** A reverse-engineered spec is mostly assumptions. If every assumption blocks a case, the core flows end up untested and the suite looks complete while proving little. Write the case, mark it "verify", and let execution settle it.

## Inputs

- **Requirements (needed for requirement-based cases):** spec, acceptance criteria or user story. Ask if none is given. If the user wants cases from screenshots alone, label them exploratory observations and list the missing spec as a gap.
- **Screenshots (optional):** paths or attached images. Never claim to have inspected an image you could not open.
- **Jira details (only if Jira is wanted):** the exact project key, plus any required fields. The issue type defaults to Task. Never infer the project from a folder name or an unrelated issue.
- **Markdown destination:** the requested path, otherwise `qa-test-cases.md` in the workspace root. If the file exists, read it and preserve its content; ask before replacing it.
- **Language:** write in the language the user wrote in, and quote UI labels and messages exactly as they appear in the evidence.

Ask only the questions that stop you from drafting or publishing. Draft what the evidence supports and track everything else as a gap.

## Certainty and status

Certainty uses the source's own tags. If the source has none, use `Confirmed` (stated or visible in the evidence), `Assumption` (stated as agreed or standard but unverified) and `Unknown`.

| Status                   | Use when                                                                                                                                                      | Published to Jira                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `Ready`                  | The expected result is Confirmed and all data is defined                                                                                                      | Yes                                              |
| `Ready – verify`         | The expected result comes from an agreed Assumption. Run it, record the actual result, and report any deviation to QA: it may be a defect or an outdated spec | Yes, tagged                                      |
| `Needs data`             | Steps and expected result are complete; one input only the tester can supply (a valid coupon, an existing account) is a named placeholder                     | Yes, placeholder listed                          |
| `Blocked: clarification` | The expected result is Unknown, or sources conflict. Write the steps as exploratory ("record actual behaviour")                                               | No, unless the user asks for clarification tasks |

Missing data that you can define yourself (a valid billing address, a quantity, an invalid email) is never a reason to block a case. Define it.

For a known defect, write the case with the correct expected behaviour from the requirement and add `Known defect: <ID>`. The defect itself is never the expected result.

## Workflow

### 1. Gather and inspect evidence

Read the whole requirements source: scope, actors, preconditions, flows, fields, rules, error behaviour, exclusions, reference data and open questions. Open each relevant screenshot and record its exact filename with only what is reliably visible; a screenshot shows what was on screen, not hidden behaviour. Build a ledger of source reference, statement, certainty and conflicts. If sources conflict, report it and ask which one is authoritative instead of guessing.

### 2. Design test conditions

Read `references/test-design-guide.md`. Derive conditions from the evidence: positive, negative, boundary, calculation, state/flow and alternate entry points, within the stated scope and exclusions. One requirement usually yields several conditions. If the number of cases is close to the number of requirements, you have restated the spec rather than designed tests, so look again for missed conditions.

### 3. Write the cases

Use the exact layout in `references/test-case-template.md`: IDs `TC-001`, `TC-002`..., concrete data, one user action per numbered step, observable expected results, and the requirement IDs plus screenshot filenames each case relies on. Steps that read like "Inspect X" are a sign the case is underspecified; the design guide shows how to expand them.

### 4. Validate coverage and quality

Check and report:

- **Three coverage numbers** over in-scope testable requirements: _designed_ (mapped to at least one case), _executable_ (at least one `Ready`, `Ready – verify` or `Needs data` case) and _gaps_ (no case, with the reason). Executable coverage is the one that matters, because a requirement mapped only to blocked cases is not tested. Keep excluded requirements separate from uncovered ones.
- **Flow check:** every end-to-end flow in the spec (the happy path and any named alternate path) has an executable case from the first action to the final result. A core flow is never left unexecutable for lack of data you could have defined.
- **Depth check:** for each requirement involving input, state change or calculation, look for the negative, boundary or multi-item condition the evidence supports.
- **Case quality:** each case has one objective, a stated starting state, concrete data, one action per step, and an expected result a tester can judge pass or fail without guessing.
- **Traceability both ways:** every requirement has a matrix row; every case cites requirement IDs and screenshot filenames, or is labelled exploratory.
- **Hygiene:** unique IDs, no duplicates or contradictions, exclusions not tested, screenshots cited were actually opened, unspecified limits recorded as gaps rather than invented.

Produce a coverage matrix (`Source ID | Requirement | Certainty | Case IDs | Executable? | Gap`) and a list of open questions: ambiguities, missing rules, missing data, conflicts.

### 5. Present the review package and ask for approval

Show the complete cases, the coverage matrix and numbers, gaps and questions, blocked cases with reasons, known defects (candidates for Bug reports), validation findings and limitations, and the Markdown path. If Jira was requested, add the project key, issue type, summary format, which statuses will be published, and the labels or priority you propose to set.

Ask QA to approve the exact case set or request changes. When Jira is requested, ask separately for explicit authorization to create the listed Tasks in the named project; one clear reply may cover both. Approval of a local draft, or a general request to "create test cases", is not permission to write to Jira.

### 6. Save the Markdown deliverable

Save the draft before approval and update the same file after revisions or Jira creation. Include: title and source list, scope and legend, test cases, coverage matrix and numbers, gaps and questions, validation summary, and Jira keys with verification results when publishing happened. Keep the header status truthful at every stage (for example `Draft — Jira publication not approved`, later `Final — published and verified`) and rewrite lines like "if approved" once they are no longer true. If the file can't be written, say so and give the full Markdown in the reply.

### 7. Publish to Jira (only after approval)

Read `references/jira-publishing.md` and follow it. It covers duplicate checks, creating tasks in order, updating previously published cases, and read-back verification.

## Guardrails and why

- **Jira writes need approval of the exact content.** Issues are visible to the whole team and tedious to undo. If the cases, project, issue type or fields change after approval, show the revised plan and ask again.
- **Never report success you haven't verified.** Say plainly when a tool is missing, a permission or required field blocks you, a create fails, or a read-back doesn't match. An issue counts as created only when a key was returned and read back.
- **Protect existing files.** Don't overwrite or delete content without permission.

## Expected outputs

- A reviewed, traceable set of detailed manual test cases with explicit certainty and status.
- A coverage matrix with designed and executable coverage, and a list of gaps and questions.
- A validation summary.
- A Markdown file at the agreed path.
- Only when approved: one verified Jira Task per publishable case, with keys and links recorded in the Markdown file and in the reply.

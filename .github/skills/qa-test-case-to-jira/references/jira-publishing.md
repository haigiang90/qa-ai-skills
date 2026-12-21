# Publishing to Jira

Read this only when the user wants Jira publication and QA approval and Jira authorization have been given (workflow step 5).

Use only the Atlassian MCP tools configured in this environment. Operations commonly exposed are `createJiraIssue`, `searchJiraIssuesUsingJql`, `getJiraIssue` and `editJiraIssue`, but names and schemas differ between server versions. If an operation is missing or its schema differs, use the server's own discovery mechanism and follow the exact name and schema it reports. Never invent a tool name, project key, field ID, issue type or allowed value.

## Before creating

- Confirm the approval covers this exact set of cases and this project.
- Publish `Ready`, `Ready – verify` and `Needs data` cases. Leave out `Blocked: clarification` cases unless the user explicitly approved clarification tasks, and mark those tasks as clarification requests.
- Confirm the issue type (default `Task`) is valid for the project, using project metadata when needed. Use another type only if the user asked for it.
- Look for existing issues before writing: search the project for each case ID. If a match exists, report its key and don't create a duplicate. If the user wants the existing issue refreshed, follow "Updating published cases" below. If the search can't be run, say so and ask how to proceed instead of risking duplicates.

## Creating tasks

- Create one Task per approved case, one at a time in ID order. Parallel creation scrambles the keys against the case IDs and makes the board hard to read.
- **Summary:** `TC-001 | <title>`. Put the ID first, because searching by ID is how duplicates are found later.
- **Description:** the full template, in order: Priority, Type, Status, Certainty, Source, Preconditions, Test data, Steps (one numbered line each), Expected result, Notes. Put `Ready – verify` or `Needs data` near the top so the reader knows what to do before running it.
- **Other fields:** set only what the user supplied or approved in the review package. Propose useful defaults there (for example a `test-case` label, the feature name as a label, and a priority mapping from the case priority) so the Jira project can be filtered. Don't add comments or transitions unless asked.

## Updating published cases

Use this when cases were revised after an earlier publication.

1. Find the existing issue by case ID.
2. Show the user the before and after for each case and get approval for the updates.
3. Update the description (and summary if it changed) of the existing issue; don't create a new one.
4. Verify as below.

## Verifying

Read every created or updated issue back by key. Check the project, issue type, summary, and that the description keeps the case ID, source references, steps and expected result. Record the key, link when available, and `Verified` or `Mismatch`. Report partial failures one by one. After an uncertain create, search for the case ID before retrying so you never create the same case twice.

## Recording the result

Write each key, link and verification result into the Markdown deliverable, mark the document final, and tell the user which cases were published, which were not and why.

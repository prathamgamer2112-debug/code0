# Findings and retest record

## Current assessment

Installation, inventory and repeat installation succeeded. The sidebar recovered after activation in a blank window and showed Frigga sign-in. The current session is unverified. No chat or graph output was independently observed. There are zero confirmed Code0 defects and insufficient results for a reliability judgment. The initial desktop failure and subsequent recovery is tracked in [Evidence.md](Evidence.md). No product fix was available to retest.

## Five planned usage checks

These are source checks prepared before execution. They are not completed usage examples. Use the exact prompts in [Tests.md](Tests.md), record the answer and explain what you verified in the notebook. Include a screenshot filename for each. Exporting the notebook includes completed examples with verification notes.

|Case|What this tests|Independent observation and why it matters|
|---|---|---|
|TC08|Repository identity|package.json names p-limit 3.0.0. An answer about the latest release could sound correct while describing a different checkout.|
|TC13|Input validation|index.js lines 4–7 return Promise.reject for 0 and 1.2 but accept Infinity. A rejected promise differs from an immediate throw because the caller must handle it asynchronously.|
|TC17|Dependency tracing|package.json declares p-try ^2.0.0. The import on line 2 and the call inside run connect the manifest to real execution.|
|TC20|Test discovery|test.js lines 129–139 check pendingCount before and after clearQueue. Finding the name alone does not establish what is asserted.|
|TC23|Conversation context|Follow TC20 without naming clearQueue again. The type comment excludes running jobs and index.js only resets queue.length. Both files support the same conclusion.|

## How to investigate a mismatch

1. Save the exact question and reply. Check the selected repository, revision, index status, provider and model. Compare a specific claim with the linked source.
2. Repeat twice in the original context. Try once in a fresh conversation with the same provider. For a follow-up, repeat the entire sequence. Record the number of failures over attempts.
3. Report a repeatable, materially wrong result or broken workflow as a defect when evidence supports it. Label a confusing but working control as a usability suggestion. Label an absent, unpromised capability as a feature request. Keep isolated AI variations as observations.
4. After a change, preserve the original run. Record the new version or configuration, repeat the same steps, then check related cases. For a queue answer, rerun TC19, TC20 and TC23. For onboarding, rerun TC04–07 and TC25. Close only after verifying the original failure is gone.

## Individual report template

Copy this section into a separate file such as BUG-001.md for each confirmed issue. Remove placeholders before submission.

- ID and concise title —
- Affected workflow and user impact —
- OS, VS Code, Code0, repository SHA, provider, model and index state —
- Related test IDs and preconditions —
- Numbered reproduction steps and exact prompt —
- Expected result and source citation —
- Actual reply or behavior and frequency —
- Severity and rationale — high for a blocked core workflow, medium for materially wrong guidance with a workaround, low for minor friction.
- Priority and rationale — explain how soon a fix is needed based on reach, impact and workaround.
- Evidence — relative links to sanitized screenshots of the input, outcome and source.
- Retest date, build, outcome and regression case IDs —

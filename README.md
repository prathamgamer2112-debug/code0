# Code0 QA assessment

**Partial run • 20 December 2026** — 32 cases designed. Three installation checks and the no-folder onboarding check passed. The remaining 28 cases are blocked. [Setup screenshots](Evidence.md) show the workspace restriction and Frigga sign-in requirement. Live AI verification is pending.

## What this project does

Code0 helps developers explore code inside Visual Studio Code. This assessment asks whether its explanations agree with a specific public repository. The sample is [p-limit v3.0.0](https://github.com/sindresorhus/p-limit/tree/0038c559658ad75445de4b3a8c6e0167129e813c), a JavaScript library that limits simultaneous tasks. This repository contains a manual QA suite and an optional offline notebook. No server, database, paid service or package installation is needed to read the suite.

|File|Purpose|
|---|---|
|[Code0-Retest.xlsx](Code0-Retest.xlsx)|Excel test cases and live coverage matrix. Changes in the offline notebook stay separate.|
|[Environment.md](Environment.md)|Versions, reference links and independently checked facts|
|[Tests.md](Tests.md)|Original 32 test cases and scenario coverage matrix|
|[Notebook.html](Notebook.html)|Local form for stepping through cases, recording results and exporting Markdown|
|[Evidence.md](Evidence.md)|Sanitized command output and scope of evidence|
|[Findings.md](Findings.md)|Five planned usage examples, regression procedure and defect template|
|[Interview.md](Interview.md)|Practice questions and plain-language explanations|

## Install and run

1. Install [VS Code](https://code.visualstudio.com/) and [Git](https://git-scm.com/downloads) if missing. Open PowerShell in a folder outside this assessment. On the original machine the sample is already open in VS Code. Skip cloning if using that window.
2. To reproduce the setup elsewhere, run these commands. Check the SHA against Environment.md. The pinned version keeps the comparison fair.

```powershell
code --install-extension frigga.code0@2.3.5
code --list-extensions --show-versions | Select-String frigga
git clone --depth 1 --branch v3.0.0 https://github.com/sindresorhus/p-limit.git
git -C p-limit rev-parse HEAD
code -n p-limit
```

3. Open CodeZero in the Activity Bar. Sign in privately to Frigga if prompted. Use an authorized test organization and an available chat provider. Record the provider and model. Never paste credentials into the notebook.
4. In CodeZero Files, check whether p-limit is already present. Add only that public checkout if needed and authorized. Indexing can make the graph visible to the organization. Use Ctrl+Shift+P and select **Code Zero: Show Indexing Status**. Wait for completion. No npm install is needed.
5. Download or open Notebook.html locally in a browser. GitHub displays the file as source. Keep VS Code beside it. Select a case, perform the steps in CodeZero and replace the default blocked note with the exact observation. Open the expected result and check the linked code.
6. Record the evidence filename and a sentence explaining the comparison. Choose Pass if the criteria are met, Fail for an observed mismatch, or Blocked if testing cannot proceed. For a first demonstration run TC08, TC20 and then TC23 in the same conversation. Add TC13 and TC17 for five examples.
7. Capture the prompt, answer and relevant source with Windows Snipping Tool. Save reviewed screenshots under an evidence folder using names such as TC20-run1.png. Exclude account names, private repositories, email, tokens and unrelated tabs.
8. Download the results as Results.md into this folder. Inspect the count totals, examples and links. Update this summary, Evidence.md and Findings.md with the final run. Preserve Tests.md as the initial record. Create individual reports only for reproduced issues.

## How to check the notebook

Open the local file and confirm the initial counts on first use. Navigate forward and back. Check that an unchanged blocked note cannot be marked Pass. After entering a real result, reload the same file in the same browser and verify the note. Export and open Results.md to check the matrix. Browser storage can be unavailable or cleared, so export regularly. The notebook does not connect to Code0, upload data or attach screenshots.

## GitHub and submission

1. Review all files and screenshots for private information. The local repository already has history. Its commits use a neutral local author. Before new commits you can set your own repository-local Git name and GitHub no-reply email.
2. Create an empty repository at [GitHub New](https://github.com/new) named code0-qa-assessment. Leave README, license and gitignore unchecked. Use visibility permitted by the recruiter and make sure the reviewer can open it.
3. Open PowerShell inside the folder containing this README. Run the following after saving the final results. Replace YOUR-USERNAME. Stage only reviewed files. Add any bug reports separately by filename.

```powershell
git status
git add README.md Results.md Findings.md Evidence.md evidence/
git diff --cached --stat
git commit -m "Record live Code0 results and evidence"
git remote add origin https://github.com/YOUR-USERNAME/code0-qa-assessment.git
git push -u origin main
```

4. Complete GitHub sign-in privately if prompted. Open the repository link and check that the results and evidence are accessible. Share your assessment URL, not only the p-limit URL. Include the p-limit link as the test environment.
5. Use the actual recruiter email or submission form within 72 hours of receipt. The supplied text contains a placeholder for the destination. If Drive is required, upload the reviewed reports and evidence, grant the reviewer access and test the link. Do not include the hidden .git folder in a Drive upload.

## Known limitations

Desktop access recovered. The workspace restriction cleared. Both windows prompted for Frigga sign-in. The notebook logic was checked with simulated controls in Node.js. Visual layout, clipboard behavior, browser persistence and actual download still need a browser check. No live AI answers or graph interactions were captured. Source predictions alone cannot support a bug claim or a completed usage reflection.

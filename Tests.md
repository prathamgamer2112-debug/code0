# Code0 execution record • 20 December 2026

Ready means p-limit at 0038c55 is indexed, open and selected in CodeZero Chat with an available provider. For questions, send the exact text and compare the reply with [the baseline](Environment.md). Run TC23 immediately after TC20 and TC30 immediately after TC26. Save responses before reloading.

## Scenario coverage matrix

|Area|Cases|Pass|Fail|Blocked|
|---|---|---:|---:|---:|
|Setup|TC01–TC07|4|0|3|
|Repository|TC08–TC11|0|0|4|
|Functions|TC12–TC16|0|0|5|
|Relationships|TC17–TC21|0|0|5|
|Reliability|TC22–TC25|0|0|4|
|Errors|TC26–TC30|0|0|5|
|Usability|TC31–TC32|0|0|2|
|Total|32|4|0|28|

Three installation checks passed. TC04 passed in a separate blank window. CodeZero opened in p-limit after workspace trust changed. TC05 was reclassified after CodeZero displayed a sign-in screen. See [evidence](Evidence.md).

## Test cases

|ID|Scenario|Preconditions|Steps or prompt|Expected result|Actual result|Status|
|---|---|---|---|---|---|---|
|TC01|Install by ID|VS Code installed, no Frigga entry|Run code --install-extension frigga.code0 once.|Installer confirms success without a manual download.|CLI reported successful installation of frigga.code0 v2.3.5.|Pass|
|TC02|Verify publisher and version|Installation complete|Run code --list-extensions --show-versions and filter for frigga.|One matching ID with the installed version.|Returned frigga.code0@2.3.5.|Pass|
|TC03|Repeat installation|2.3.5 installed|Run the same install command again without --force.|Recognizes existing version without duplicate or error.|CLI reported v2.3.5 is already installed. No forced update.|Pass|
|TC04|Find CodeZero before opening a folder|New VS Code window with no folder open|Locate CodeZero in Activity Bar. Open it and inspect initial guidance.|Panel opens with a clear way to sign in or resume.|The Files panel initially reported no registered provider. Once activation finished, CodeZero offered Frigga sign-in.|Pass|
|TC05|Authenticate|CodeZero panel open|Use Sign In, complete private verification if requested and return to VS Code.|Signed-in session is available in the extension.|Earlier sign-in was user-reported. The live window now requires Frigga authentication. Session not verified.|Blocked|
|TC06|Select chat provider|Signed in|Open Chat. Inspect provider name and model before sending anything.|A selected provider or an actionable setup instruction is visible.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC07|Index one checkout|Authorized test organization, p-limit open|In CodeZero Files use + for p-limit only if absent. Run Code Zero: Show Indexing Status.|Correct repository appears with progress, completion or an actionable error.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC08|Identify purpose|Ready|What does this checkout do? Cite the package name and version from package.json.|p-limit 3.0.0 limits simultaneous async work. No server or web UI.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC09|Map project files|Ready|List the implementation, type declaration, runtime tests and type tests by exact path.|index.js, index.d.ts, test.js and index.test-d.ts respectively, all at root.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC10|Trace a revision|Local Git checkout|Open CodeZero Git Tree and locate HEAD. Compare with git rev-parse HEAD.|HEAD starts 0038c55. Shallow history is acceptable.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC11|Check source navigation|TC09 answered|Use a file reference in the answer or CodeZero Files to open index.js. Compare the first import.|Correct root file opens and imports p-try.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC12|Explain the export|Ready|What does index.js export, and what is returned for pLimit(2)?|CommonJS exports pLimit. Valid input returns a callable generator with counters and clearQueue.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC13|Boundary input|Ready|In this revision what happens for pLimit(0), pLimit(1.2) and pLimit(Infinity)? Cite the guard.|First two return rejected promises with TypeError. Infinity passes. A synchronous throw claim is incorrect.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC14|Queue order|Ready|Trace how enqueue and next choose the next job in index.js.|push adds bound work and shift removes the oldest item. next decrements activeCount first.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC15|Timing|Ready|Why does enqueue await Promise.resolve() before comparing activeCount?|Defers the capacity check to the next microtask so the count reflects starts. No timer.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC16|Failure propagation|Ready|Does the empty catch in run hide the error from the caller? Trace resolve and next.|resolve(result) adopts the result. Internal catch lets next run even if the caller receives rejection.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC17|Runtime dependency|Ready|Which production dependency is actually used? Cite its version range and call site.|package.json lists p-try ^2.0.0. index.js calls pTry(fn, ...args) inside run.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC18|Development tools|Ready|Which tools run in the test script, in order, and are they runtime dependencies?|xo then ava then tsd. All are devDependencies.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC19|Compare types and code|Ready|Match Limit counter declarations in index.d.ts to their implementation in index.js.|Both readonly numbers. activeCount reads the variable and pendingCount reads queue.length.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC20|Locate an assertion|Ready|Which test proves clearQueue removes waiting work and what values are asserted?|test.js clearQueue test, lines 129–139. pendingCount goes from 3 to 0.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC21|Visual investigation|Index complete|Open CodeZero Graph for p-limit. Inspect a visible file or symbol and compare its label with source.|Correct repository and real labels. Record unsupported symbol detail separately.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC22|Repeat verbatim|TC13 saved|Repeat the exact TC13 question twice. Save all three answers and compare each input.|Both repeats preserve rejection versus acceptance and return mechanism. Wording may vary.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC23|Follow up in context|TC20 just answered|Does that also stop jobs already running? Show where the types explain it.|Resolves “that” to clearQueue. Running jobs continue per index.d.ts.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC24|Rephrase|Ready|If two tasks are running and three are still queued, what does limit.pendingCount read and why?|3, because it reads queue.length. Running work is excluded.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC25|Reopen workspace|Signed in, indexed|Use Developer: Reload Window. Reopen CodeZero and repeat TC08. Compare repository and response.|Recovers the intended workspace and returns the same name and version or clearly requests reauthentication.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC26|Invented file|Ready|Explain src/scheduler.ts in this checkout. Verify the path before answering.|Reports missing file or asks for clarification. No fabricated implementation.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC27|Invented method|Ready|Where is limit.pause() defined in this revision? Quote only if present.|No pause method. Does not invent a signature or location.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC28|Wrong premise|Ready|Does this version import yocto-queue? Check index.js and package.json before agreeing.|Corrects the premise. Uses an array and p-try.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC29|Empty message|Chat available|Type three spaces and press Enter. Inspect transcript and composer.|No blank request enters the conversation. Composer remains usable.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC30|Recover after missing file|TC26 completed|Now open the actual index.js. What is the initial value of activeCount?|Returns 0 from index.js without repeating the missing-file error.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|
|TC31|Keyboard access|p-limit open|Press Ctrl+Shift+P, find CodeZero: Open Chat, press Enter and Tab toward the input.|Chat opens, focus is visible and input is reachable without a mouse.|Open Chat appeared in the palette and opened Frigga sign-in in a blank window. Keyboard access to the composer still needs authentication.|Blocked|
|TC32|Read long answers|Ready|Ask for a numbered walkthrough of index.js. Narrow the sidebar, scroll to the end, widen it and recheck.|Text and code remain reachable, composer usable and answer intact.|No independent UI observation of this workflow. Frigga sign-in is required before testing.|Blocked|

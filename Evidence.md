# Evidence log

Selected lines from the 20 December 2026 session. Paths, device identifiers and unrelated extensions are omitted. These are text excerpts, not screenshots.

```text
code --version
1.148.0
661626d0e72f97806550790a98fb87116c9db825
x64

TC01   code --install-extension frigga.code0
Extension 'frigga.code0' v2.3.5 was successfully installed.

TC02   code --list-extensions --show-versions (Frigga match)
frigga.code0@2.3.5

TC03   code --install-extension frigga.code0 (repeat, first sentence)
Extension 'frigga.code0' v2.3.5 is already installed.

code --status
Window (Welcome - p-limit - Visual Studio Code)
Folder (p-limit): 14 files

git rev-parse HEAD
0038c559658ad75445de4b3a8c6e0167129e813c
```

TC05 was confirmed by the user as “Signed in and ready”. Provider, model, account flow and chat availability were not independently observed.

Repeated desktop capture attempts failed during Windows runtime registration with 0x80070005 (Access is denied). This prevented interactive execution and screenshot capture. It is a testing environment blocker. No Code0 failure follows from this observation.


## Desktop retest on 20 December 2026

Desktop access recovered. In the p-limit window, opening Extensions and searching for @id:frigga.code0 showed CodeZero AI IDE 2.3.5. VS Code displayed Restricted Mode and reported that it disabled the extension because the workspace was untrusted. Rechecking the same window showed the same message. This supersedes the initial capture blocker for this workspace. TC04 and the remaining interactive checks still need an enabled extension. TC05 records the earlier user report only.

[View the VS Code restriction and installed version](evidence/restricted.jpg)

## Onboarding with no folder open

In a new VS Code window, CodeZero appeared in the Activity Bar. Files briefly displayed a missing data provider message while extensions were activating. Ctrl+Shift+P located [CodeZero: Open Chat](evidence/open-chat.jpg). Enter opened [the Frigga sign-in screen](evidence/frigga-sign-in.jpg) and the sidebar recovered. This is a transient usability observation. No persistent fault was reproduced.

TC04 passed in the blank window. TC05 changed from user-reported Pass to Blocked for this session. TC31 remains blocked at the composer step. No login failure was observed.
After workspace trust changed, the CodeZero tab appeared in the p-limit window. Its accessibility tree exposed the Sign in with Frigga button. Workspace restriction resolved. Authentication still pending.

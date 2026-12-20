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


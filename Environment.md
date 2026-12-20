# Code0 test environment

Windows 11 Home Single Language, 64-bit, 10.0.26300. VS Code 1.148.0 x64 (661626d0e72f97806550790a98fb87116c9db825) was already installed. Git 2.45.1.windows.1. The extension inventory initially returned no Frigga entry. VS Code reported successful installation of [frigga.code0](https://marketplace.visualstudio.com/items?itemName=frigga.code0) and a separate inventory query returned frigga.code0@2.3.5.

## Reference repository

[p-limit v3.0.0](https://github.com/sindresorhus/p-limit/tree/0038c559658ad75445de4b3a8c6e0167129e813c) limits how many asynchronous jobs run at once. This revision has a short implementation, separate type declarations and named tests. It supports precise checks of Code0 without running any application code. Only Code0 is under test.

## Independent baseline

- [index.js](https://github.com/sindresorhus/p-limit/blob/0038c559658ad75445de4b3a8c6e0167129e813c/index.js) exports pLimit. Lines 4–7 reject invalid limits. Lines 12–33 release slots even after failures. Lines 35–49 defer starting work by one microtask. Lines 51–64 expose the counters and queue reset.
- [index.d.ts](https://github.com/sindresorhus/p-limit/blob/0038c559658ad75445de4b3a8c6e0167129e813c/index.d.ts) declares the callable Limit and explains that clearing pending work leaves running jobs alone.
- [package.json](https://github.com/sindresorhus/p-limit/blob/0038c559658ad75445de4b3a8c6e0167129e813c/package.json) lists p-try as the sole runtime dependency. AVA and tsd are development tools.
- [test.js](https://github.com/sindresorhus/p-limit/blob/0038c559658ad75445de4b3a8c6e0167129e813c/test.js#L95-L140) checks counters and clearQueue. These are reference points for checking AI answers.

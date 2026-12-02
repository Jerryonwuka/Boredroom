# Boredroom for Windows, Stage 1: plan

Written 2 December 2026. Owner decision: go ahead with Stage 1.

## What Stage 1 is

A Windows app that does what most staff use every day:

- The Boredroom dashboard in its own window, signed in once.
- Brenda in a small pill at the top centre of the screen: chat, her cards, her voice replies.
- Hold-to-talk voice (speech turned into text on the PC, as on the Mac).
- The timer card on the desktop.
- A tray icon with the same menu as the Mac's menu-bar icon.
- Downloads from the dashboard into the Downloads folder.
- Quiet automatic updates with "Restart to update".
- An installer people download from boredroom.cc/download.

## What Stage 1 leaves out (Stage 2)

These use Apple-only systems and must be rewritten for Windows, so they are off in the Windows app and their settings are hidden, not shown broken:

- Brenda Look (seeing the screen) and the look keys.
- Brenda doing things on the computer (clicking, typing, opening apps, window and volume control).
- The Files helper and file work on local folders.
- Brenda by the pointer, the ring and the outline.
- The link to the Chrome extension.

## How it will be built

The Mac app is about 50,000 lines. It is built on Tauri, which runs on Windows, and the Mac-only code is already marked off in most files. The approach:

1. **One codebase, one version number.** Windows is the same app built for a second system, not a copy. The next release (0.5.0) ships for both.
2. **The Mac app must not change.** Every Mac-only module stays as it is behind a "Mac only" switch. The Mac's tests run on every change, and a Mac build is made before anything is released.
3. **Brenda's pill reuses the notch.** The notch is already one transparent panel at the top centre with the island drawn by the page, so the same page works on Windows. What changes is underneath: reading the pointer position, click-through outside the pill, and hiding when an app is full screen, each written with Windows' own calls.
4. **The dashboard window gets a normal Windows title bar first.** The Mac's floating sidebar and custom title bar are Mac-specific; a Windows-styled version can follow once the basics work.
5. **Sign-in hand-back.** The browser returns to the app through a `boredroom://` link. On Windows this needs the link registered by the installer, and a second launch must pass the link to the app already running. Two standard Tauri plugins do this (deep link, single instance).
6. **Voice.** The same on-device model. The talk shortcut needs a different key on Windows: Alt+Space opens Windows' own window menu. Proposed: Ctrl+Alt+Space, to confirm on a real PC.

## Building and testing

I can't build or run a Windows app on this Mac, so:

- **Builds:** GitHub's build servers make the Windows installer on every push to a `windows` branch (a GitHub Actions workflow, `windows-latest`). Each build takes roughly 15 to 25 minutes. Test builds need no secret keys.
- **Testing:** someone must install each milestone's build on a real Windows 10 or 11 PC and go through a short checklist I write. Without that I can only say "it builds", not "it works".
- **Release builds** need the update-signing key as a GitHub secret. The owner adds it; I never see or handle it.

## Milestones

Each ends with something the tester can check. I report after each one.

| # | Milestone | Done when |
|---|---|---|
| W0 | It builds | GitHub produces a Windows installer from the shared code; Mac tests and Mac build unchanged. Nothing to see yet. |
| W1 | Window, sign-in, tray | Install on a PC, sign in by email and by Google, the dashboard opens, tray menu works, quitting and reopening keeps you signed in. |
| W2 | Brenda's pill and the timer card | The pill sits top centre, clicks pass through around it, chat works, cards show; the timer card appears, drags, pauses and stops. |
| W3 | Voice | Hold the shortcut, speak, the text arrives; Brenda's reply is spoken. The model downloads once with progress. |
| W4 | Installer, updates, download page | One `Boredroom-Setup.exe`; an older test build updates itself; boredroom.cc/download offers Mac or Windows by the visitor's system. |
| W5 | Test round and release | Full checklist on Windows 10 and 11, fixes, then 0.5.0 published for Mac and Windows together. |

W0 is the one that tells us the real size of the job: it shows how much of the shared code compiles on Windows as it stands.

## Changes outside the desktop app

- **Release script and update feed:** the feed file (`latest.json`) must list Mac and Windows in one file. From 0.5.0 a release is only complete with both, or one system stops getting updates.
- **Website:** the download page, the "You're not on a Mac" note, and wording that says "Boredroom for Mac" where it should say "the desktop app".
- **Server:** check the desktop sign-in routes for anything that assumes a Mac (device names shown in settings, for example).

## Known risks

- **Transparent, always-on-top pill on Windows** behaves differently from macOS (focus stealing, full-screen games and videos, multiple monitors with different scaling). This is the likeliest source of rework.
- **Voice build:** the speech model's library must compile on GitHub's Windows server. If it fights us, voice moves to after the first release instead of blocking it.
- **Unsigned installer:** Windows shows "Windows protected your PC" until the installer is signed with a paid code-signing certificate. Acceptable for a first group; needed before a wide launch.
- **Mac regressions:** guarded by rule 2 above.

## Supported PCs

Windows 10 (version 21H2 or later) and Windows 11, 64-bit Intel/AMD. ARM PCs later. The installer adds Microsoft's WebView2 if the PC lacks it. Installs for the current user; no administrator password.

## Decisions needed from the owner

1. **Who tests, on what PC?** Needed from W1 onward.
2. **Talk shortcut on Windows:** Ctrl+Alt+Space, or another.
3. **GitHub build minutes:** none needed. The Boredroom repository is public, so GitHub builds it free of charge.
4. **Code-signing certificate:** now, or after the first test group.

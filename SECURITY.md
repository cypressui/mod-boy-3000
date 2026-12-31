# Security

## Report a problem
If you found a way in which Mod-Boy 3000 could harm somebody's PC, game or saves, please **[tell us privately](https://github.com/cypressui/mod-boy-3000/security/advisories/new)**. You need a free GitHub account. Only you and we can read it.

Please don't open a normal issue for it: everyone can read those, also before there is a fix.

Say what you did, what happened, and which version you have (it is at the top of the window). This is a free-time project, so an answer can take a few days. We tell you when it is fixed, and thank you in the release notes if you like.

Other mistakes in the app or in a mod are no secret. Use **REPORT** in the app or the [normal form](https://github.com/cypressui/mod-boy-3000/issues/new/choose).

## Which versions get fixes
Only the newest one. The Updates tab in the app gets it for you.

## How the app protects you
- **Signed downloads.** Every release has a list of its files with their SHA-256 (a fingerprint that changes when a file changes). The list is signed with a key that only we have. The app checks the signature and the fingerprint before it opens anything, and uses nothing that doesn't match.
- **No way back to old versions.** The app refuses a list that is older than one it has seen, even if it was really ours.
- **Nothing without you.** While it is open, it looks at this page for new versions. It downloads and changes nothing else until you press a button.
- **No administrator rights.** The app never asks for them.
- **No data about you.** It sends nothing about you or your game. GitHub sees your internet address, as every website does. Only when you press the button in REPORT, your browser opens a form on GitHub with your text, the mod and the version filled in; others can read it once you send it there.

## What it can't protect you from
- **The very first download.** The app has no paid Windows certificate, so Windows says "Unknown publisher". Get it only from [this page](https://github.com/cypressui/mod-boy-3000/releases/latest). To check the file you got, open PowerShell from the Start menu, type the line below, and compare the result with the SHA-256 that GitHub shows next to the file in the release. Capital or small letters make no difference.
  `Get-FileHash "$HOME\Downloads\Mod-Boy-3000-Setup.exe"`
- **Copies from other pages.** We only publish here.
- **Harmful programs that are already on your PC.** They can change the app's files, as they can change everything else of yours.

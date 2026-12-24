# Agent guide for Project-Goofish

Read this file, README.md and CONTRIBUTING.md before changing code.

## Project structure

- `prototype/`: browser-only UI prototype using mock data; not the UWP application.
- `src/`: earlier C#/XAML source snapshot without a standalone buildable project.
- `v2/GoofishMobile/`: current UWP application and package metadata.
- `v2/GoofishMobile/Services/`: account, MTOP, IM, parser and cache services.
- `docs/Xianyu_API_Documentation.md`: reverse-engineering research, not an official API contract.

## Build and test

Open `v2/GoofishMobile.sln` with Visual Studio UWP tools and SDK 15063. Build Debug/x86
for desktop development or Release/ARM for the phone package path. CI builds unsigned
ARM, x86 and x64 packages. No standalone automated test project exists; use synthetic
or explicitly authorized test accounts and record manual checks.

Required validation: build affected architectures; verify login, browse/search, detail,
favorites and chat flows that changed. Do not place orders or use payment flows in CI.

## Technical constraints

- Declared UWP minimum: 10586; SDK 15063; ARM, x86, x64.
- Preserve package identity `ProjectGoofish.GoofishMobile`, Publisher `CN=ProjectGoofish`,
  account/session persistence paths and the existing portable Newtonsoft.Json reference.
- This is an unofficial third-party client. Do not represent reverse-engineered endpoints
  as supported public APIs or add payment/financial behavior.
- Original project code/docs are MIT; retain third-party terms.

## Do not

- Do not commit cookies, tokens, QR-login secrets, certificates, chat data or user profiles.
- Do not run production account transactions, payments, orders or automated abuse.
- Do not force-push, reset shared branches or submit store releases without approval.

## Rollback boundary

Preserve account/session and cache compatibility. Revert focused commits after checking
concurrent work; do not clear user data as a rollback shortcut.

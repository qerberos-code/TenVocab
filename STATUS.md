# Ten Vocab: status

_Last checked: Dec 28, 2026. Older notes in this repo may be out of date._

## Now

| | |
|---|---|
| Live on the App Store | 1.2 (build 14) |
| Next version | 1.2.1, created in App Store Connect, waiting for a build |
| App Store ID | 6806895467 |
| Bundle ID | `com.qerberos.wordwise` |
| Expo project | `wordwise`, owner `chentail` (moving to `qerberos`) |
| Code layout | One Expo SDK 54 app at the top level. No server of its own. |

## Build and release

1. Check that `version` in `app.json` is higher than the live version. It is set to 1.2.1.
2. Check types with `npm run typecheck`.
3. Follow the build policy in `CLAUDE.md` when choosing where to build.
4. Test scanning on a real iPhone. It doesn't work in Expo Go or on the web.
5. Submit in App Store Connect after approval.

## Watch out for

- **Expo SDK 54 apps built with Xcode 27 crash at launch** ([expo issue 46664](https://github.com/expo/expo/issues/46664)). Whichever way you build, choose Xcode 26. This repo's `ci_post_clone.sh` does not check for it yet; Tripkept's does and is the model to copy.
- Word scanning runs on the device. Keep it that way, because the permission text says images never leave it.
- **Keep this repo public until 1.2.1 is live.** The live 1.2 listing uses its GitHub page as the support link.
- Keep https://wordwise.expo.app running until the App Store privacy link points somewhere else.

## Open items

- [ ] Release the streak fix and wording cleanup (pull request #7, merged Dec 28, 2026). It goes out in 1.2.1.
- [ ] Before submitting 1.2.1, publish https://www.qerberos.com/support, then move the privacy link to qerberos.com.
- [ ] After 1.2.1 is live, make this repo private.
- [ ] Move the Expo project to `qerberos`, then change `owner` in `app.json`.
- [ ] Three dependency update pull requests are open: #4, #5, #6.

## Rules

- **Ask the owner before** submitting to App Review, releasing, merging to the main branch, or spending money.
- Keep keys, passwords and signing files out of this repo.
- Never use em dashes in anything you write, and leave personal names out of pull request titles and commit messages.
- Update this file in the same pull request as any release or change of status.

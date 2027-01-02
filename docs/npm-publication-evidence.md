# npm publication evidence — @thanhtrung14j/dsh-agent-teams@0.5.0

Recorded from live registry and clean-install readback on 2027-01-02 (Asia/Saigon). The fork package is **published, public, and latest on npm**. This record is repository-only and is not part of the published tarball.

## Registry identity

- Package and version: `@thanhtrung14j/dsh-agent-teams@0.5.0`.
- Registry: <https://registry.npmjs.org/>; package page: <https://www.npmjs.com/package/@thanhtrung14j/dsh-agent-teams>.
- `dist-tags.latest` is `0.5.0`. The verified release time is `2027-01-02T03:02:28.692Z` (10:02:28 Vietnam time); metadata modified `2027-01-02T03:02:28.833Z`.
- Author: `thanhtrung14j (https://github.com/trung1560x2)`. Contributor credit: `程序员阿江 <relakkes@gmail.com> (Relakkes)`. Maintainer: `thanhtrung14j <trungbui435@gmail.com>`.
- Homepage: <https://github.com/trung1560x2/dsh-agent-teams#readme>. Repository: `git+https://github.com/trung1560x2/dsh-agent-teams.git`. Issues: <https://github.com/trung1560x2/dsh-agent-teams/issues>. License declaration: `SEE LICENSE IN LICENSE`; original upstream license files retained.
- The earlier `@nanmicoder/*` scope belongs to upstream and was not used for this publication.
- npm's new-package staged-publishing flow created an internal holding version `0.0.0-stage` at `2027-01-02T02:54:18.304Z`. It is not this release and must not be installed. After maintainer approval the real `0.5.0` became `latest`, as shown by the registry and confirmed by the account holder's npm package-page screenshot.

## Tarball identity

Registry tarball: <https://registry.npmjs.org/@thanhtrung14j/dsh-agent-teams/-/dsh-agent-teams-0.5.0.tgz>

| Property | Verified value |
| --- | --- |
| Size | 7,728,493 bytes |
| Files | 414 |
| Unpacked size | 18,332,599 bytes |
| npm `dist.shasum` (SHA-1) | `3a29f7e9876910ea6fe25e4a56cfcd0b63b4518c` |
| npm `dist.integrity` (SHA-512, base64) | `sha512-e1aBjTaVFaLHgw563lkiJ81Z2EUdpbv2qxys0jp3JapwcnjyUTo993N49BTqiZo732FkV8OZ0wiX4YhQ1rFX4g==` |
| SHA-256 of local npm-packed tarball | `befe3c56422f498263a7a84ffa725dff5df7d7094869d940b608cc9329e25c2c` |
| SHA-256 of tarball downloaded back from registry | `befe3c56422f498263a7a84ffa725dff5df7d7094869d940b608cc9329e25c2c` |

The registry-reported SHA-1 and SHA-512 match the local tarball byte-for-byte, and the independent public download matches its SHA-256 and size. npm returned two registry signatures for the published integrity.

Local publication artifact: `artifacts/thanhtrung14j-dsh-agent-teams-0.5.0.tgz`. Independent registry download: `artifacts/registry-thanhtrung14j-dsh-agent-teams-0.5.0.tgz`.

## Verification before publication

- Windows x64, Node 24.24.0, SQLite 3.54.1, pnpm 10.6.0/npm 11.18.0. The rename changes package identity strings, localized plugin descriptions, metadata, generated bundle names/artifacts, documentation and test fixtures; the v0.5.0 product implementation is unchanged.
- `pnpm typecheck` exit 0; `pnpm build` exit 0; the complete `pnpm verify` exit 0 in 333.4 s. All 32 Node summary blocks: **992 tests, 988 passed, 4 skipped, 0 failed, 0 cancelled**. The four skips are pre-existing platform-conditioned POSIX probes. README/package metadata gates, real Harness runtime e2e and `verify:git-artifact` passed.
- Full verification log: `artifacts/npm-v050-verify.log` (SHA-256 `aca41f51254acfbab59992650cc3c47c799345012975ceb46b954add51d79f8a`).
- After the final documentation edits, `pnpm verify:plugin-meta` and `pnpm verify:readme` passed again before packing.
- Publication used `npm pack --ignore-scripts` after these gates, then published that exact verified tarball with npm; the registry integrity matches it. Hosted CI remains non-green for the fork and Linux/macOS/live-provider coverage is not claimed.

## Clean registry install readback

Installed into the isolated prefix `artifacts/npm-install-check-v050` with a fresh npm cache and `--ignore-scripts --prefer-online`:

```text
npm install --prefix artifacts/npm-install-check-v050 --ignore-scripts --no-audit --no-fund --prefer-online @thanhtrung14j/dsh-agent-teams@0.5.0
added 1 package in 13s
```

`npm ls --depth=0` resolved exactly `https://registry.npmjs.org/@thanhtrung14j/dsh-agent-teams/-/dsh-agent-teams-0.5.0.tgz` at version `0.5.0`. Installed manifest author is `thanhtrung14j`, repository points to `trung1560x2/dsh-agent-teams`, and `FORK_NOTES.md` is present. The installed CLI ran `--help` with exit code 0 and 9,602 help-text bytes; the earlier pipeline exit 1 was PowerShell's `Select-Object -First` closing the pipe, not a CLI failure.

| Installed file | SHA-256 | Equal to verified local source/build |
| --- | --- | --- |
| `lib/index.js` | `724a39de32890f3824148b520d3d92c43d96bce46674848859e67633a23318d0` | yes |
| `lib/client.js` | `156a59d9076a61097820554e65e51385a09d4672416042328dc6a5c2998cffe3` | yes |
| `lib/cli.js` | `0364c6c00f16c405bd4178a71273f691047799e589bfef4a70e8f3ac102f0ae3` | yes |
| `FORK_NOTES.md` | `652f600ec2c1a2e15424cc0848d13ab53feda04689e14c6e5effc1e63e833d04` | yes |
| `README.md` | `7221242162f09c42232cc2ad6528ce8261eb3688a476dba4de7eb7df17d75d66` | yes |
| `locale/en.json` | `67aef7f07830c036fd58e3b8686b3c8d9115f26f7d8992d2849c698e3ef7e959` | yes |
| `locale/zh.json` | `3825cba59662d3506d84f814a314ab29a18401196088d29c9d2f57bc6a609b39` | yes |
| `cordis.patch.yml` | `48b97c21f624e453ecf6f090d1570eb70503ac971efbb6a77e3310f5f31c93bd` | yes |

## Source delivery

- Source commit: `58ae058e34465d3ed6c9bd9bfb2c0af6002bd4ac` (`chore(release): publish maintained fork under npm scope @thanhtrung14j`).
- Push target: `fork` → <https://github.com/trung1560x2/dsh-agent-teams.git>, `main` updated `025fc3a..58ae058`. No upstream remote was pushed. This evidence file is added in a subsequent docs commit.
- The user's existing Desktop profile was not reinstalled or overwritten during this npm publication; it was already running the verified 0.5.0 build. Future clean installs should use the public npm package named above.

# AgentTeams 0.5.1 — locale hotfix and publication evidence

Date: 2027-01-02 (Asia/Saigon). Scope: installed DSH Desktop 0.4.1-alpha.2 on Windows and maintained fork `@thanhtrung14j/dsh-agent-teams`.

## Symptom and cause

Version 0.5.0 was installed and enabled, and the backend AgentTeams tools loaded, but the GUI launchers were missing. An isolated diagnostic using the real packaged Desktop with physically copied profile dependencies exposed the web-boot failure: `@thanhtrung14j/dsh-agent-teams: failed: Error: locale "vi" is already registered`. Another installed Vietnamese language plugin already owned that locale id, so AgentTeams aborted activation while registering it.

## Fix

`registerVietnameseLanguage` in `src/client/index.tsx` checks the host locale snapshot first, and also tolerates the exact duplicate-registration error as a no-op. Missing hosts (`addLanguage` absent) remain a no-op and unrelated errors are rethrown. Regression coverage is in `scripts/client-harness-migration.test.mjs`. The package version is 0.5.1; metadata, install pins and fork notes were updated. Source commit: `8a2e16e` on `trung1560x2/dsh-agent-teams` main.

## Verification

- `pnpm typecheck` and `pnpm build`: passed.
- Targeted README, plugin metadata, release, harness-contract (28 tests), compatibility, doctor and git-artifact checks: passed.
- Full `pnpm verify`: exit 0. Log: `E:/Projeccctt/artifacts/npm-v051-verify-final.log`, raw SHA-256 `c13722b20e6c33770701897b5946ec09a754abaf8454b472133784eb33f59072`. 32 Node test summaries reported 994 tests: 990 passed, 4 skipped by platform conditions, 0 failed.
- Earlier compatibility failure caused only by unescaped non-ASCII contributors after a JSON rewrite was fixed; checked-in manifest is ASCII escaped again.
- Real packaged Desktop 0.4.1-alpha.2 launched in an isolated diagnostic home with copied profile dependencies and patched client: web boot included `@thanhtrung14j/dsh-agent-teams`, DOM contained the `AgentTeams` and `Templates` launcher buttons and the `Đội` sidebar label. Evidence: `E:/Projeccctt/artifacts/diag-profile-gui/report.json`. This is an isolated real-host check, not the final running profile.

## Package and Windows profile installation

- Tarball: `E:/Projeccctt/artifacts/thanhtrung14j-dsh-agent-teams-0.5.1.tgz`, 7,729,507 bytes, 414 entries.
- File SHA-256 `e3e3ee7fd71b03c2799686b9c1ae61537530c1376782c55ee667dfd1bdef425a`; npm shasum `285a11816cf331010f838ef8c21a589c7278ff1d`; integrity `sha512-EqURN4FZCxw9TPQpcy5EtQURoSeRWlUA1pkJ4NKh2JLbczG2yheoXSEthm04eJMDXbxjzkACMmy3LprGJD5Yow==`.
- Backed up profile files to `E:/Projeccctt/artifacts/desktop-profile-backup-before-v0.5.1` before changing the dependency and lockfile.
- Installed in `C:/Users/Trung/.dsh/profiles/desktop` with the Desktop bundled pnpm, version 0.5.1; installed manifest matches the repository. Client bundle SHA-256 `df3c6ab3e22c88356ccc4e39194db39347cee54367fb2764563680c7fb755e40`, backend `724a39de32890f3824148b520d3d92c43d96b46674848859e67633a23318d0`.

## npm publication

Published as `@thanhtrung14j/dsh-agent-teams@0.5.1` on the public npm registry. The authenticated interactive `npm publish ... --auth-type=web --ignore-scripts --access public --tag latest` accepted the tarball; registry confirmation completed at `2027-01-02T04:35:02.156Z`.

- Live `npm view --prefer-online`: version `0.5.1`, dist-tag `latest` = `0.5.1`, 414 files, unpacked size 18,336,039 bytes.
- Registry shasum `285a11816cf331010f838ef8c21a589c7278ff1d` and integrity `sha512-EqURN4FZCxw9TPQpcy5EtQURoSeRWlUA1pkJ4NKh2JLbczG2yheoXSEthm04eJMDXbxjzkACMmy3LprGJD5Yow==` match the local packed tarball.

## Desktop deployment and restart

- The real desktop profile dependency and lockfile point at the verified 0.5.1 tarball; the installed backend SHA-256 is `724a39de32890f3824148b520d3d92c43d96b46674848859e67633a23318d0`, matching the repository build.
- The authorized restart helper logged termination of the old tree rooted at PID 58144 and launched the fresh Desktop process PID 56156 on 2027-01-02 at 11:36:01 +07:00; it was alive after 12 seconds. The fresh Desktop host reports 0.4.1-alpha.2, AgentTeams tools are registered, and the installed `lib/client.js` SHA-256 is `df3c6ab3e22c88356ccc4e39194db39347cee54367fb2764563680c7fb755e40`.
- Verification boundary: the visible AgentTeams launchers and active web-boot entry were captured on the real packaged Desktop 0.4.1-alpha.2 in the isolated diagnostic above using the same patched client bundle. The final live profile was verified by running process, installed hashes, registered tools and GUI server availability, not by a native screenshot of that final process.

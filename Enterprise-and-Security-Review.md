English | [한국어](기업-보안-검토)

# Enterprise and security review

This page is for a security or procurement reviewer who has to fill in a questionnaire about cozzle. It answers the usual questions in one place and links to the page that holds the detail. Every statement was checked against the code and workflows on `main`.

Check a download in two commands (details [below](#verify-a-download)):

```sh
gh attestation verify cozzle-v0.21.0-macos-universal.zip -R teamBuzzle/cozzle
openssl pkeyutl -verify -pubin -inkey update-key.pem -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
```

## What cozzle is

cozzle runs on the user's computer. It has no account, no cloud service of its own and no telemetry (usage data collection). The source is public under the MIT license.

## Data that leaves the computer

cozzle's own code starts network requests only through `curl` (update check, update download, avatars), through the user's `gh`, `glab` or `tea` command (pull requests and issues), and through `git` and `ssh` (Git remotes and remote folders). It does not call any HTTP library itself.

| Feature | Host | What is sent | Can be turned off |
|---|---|---|---|
| Update check: 10 seconds after launch, every 6 hours, and on **Check for Updates…** | `api.github.com` (`/repos/teamBuzzle/cozzle/releases/latest`) | Nothing about you. No sign-in; the header `User-Agent: cozzle/<version>` | Setting `updateCheck`, or the `updateCheck` policy |
| Update download (user clicks **Update Now**) | `github.com`, `release-assets.githubusercontent.com`, `objects.githubusercontent.com` | Nothing | The `updateCheck` policy |
| Update of a build from source (user clicks **Install**) | `raw.githubusercontent.com`, then the hosts above | Nothing | The `updateCheck` policy |
| Avatars in the Git graph | `www.gravatar.com` | The MD5 hash of the commit author's email | Not a setting; the Git graph tab requests them |
| Avatars for GitHub authors | `avatars.githubusercontent.com`, `github.com`, `api.github.com` | Repository name and commit hashes, never an email. If `gh` is installed and signed in, cozzle asks it first, so the request carries the user's `gh` sign-in; otherwise `curl` sends it without sign-in | Not a setting |
| Pull requests, issues, checks | The host of the repository's remote, through `gh`, `glab` or `tea` | What those commands send, with the user's own sign-in | Only used when the user opens those panels |
| Remote folders | The host the user names, through the system `ssh` | What `ssh` sends | The `remoteWorkspaces` policy |
| Browser tabs | Whatever sites the user opens; a text that is not an address goes to the chosen search engine (Google by default) | What a web page normally gets | The user decides which pages to open |
| Agent CLIs (Claude Code, Codex and others) | Their own services | cozzle does not proxy or read this traffic | The `allowedAgents` policy limits which agents cozzle integrates with, not which programs run |

What cozzle never sends:

- Telemetry or usage statistics. A search of `src/` and `Cargo.toml` finds no analytics or telemetry code.
- Crash reports. A panic or a hang writes a text file in a local folder (macOS `~/Library/Logs/cozzle`, Windows `%LOCALAPPDATA%\Cozzle\Logs`, Linux `$XDG_STATE_HOME/cozzle/logs`). The newest 20 are kept. The user chooses whether to attach one to an issue.
- Claude Code or Codex sign-in tokens. cozzle never reads or stores them.

Every request follows `HTTPS_PROXY`, `ALL_PROXY` and `NO_PROXY`; see [For organizations](For-Organizations#proxy-and-company-root-certificates). The full list with the exact URLs is in [Security and privacy](Security-and-Privacy#outbound-network-requests).

## Data on the computer

- Settings, session state, logs and caches are plain files under the user's home folder. The table of every file is in [Security and privacy](Security-and-Privacy#what-stays-on-disk).
- Saved browser logins: on macOS the passwords and two-factor secrets are in the Keychain, as cozzle's own items (service `Cozzle Browser Login`). On Linux and Windows they are in `~/.config/cozzle/logins.vault`, encrypted with ChaCha20-Poly1305 under a key derived from a master password with Argon2id. cozzle never gives saved passwords to agents.
- Saved SSH logins: the same storage, with the Keychain service `Cozzle SSH Login`. The system's `ssh` gets the secret only after the server showed the host key you allowed ([details](Security-and-Privacy#saved-ssh-logins)).
- Browser cookies and site data stay in the operating system's web view store, as in any browser. cozzle itself saves only session cookies, so that sign-ins survive a restart: on macOS in a file with mode 600 and no encryption, on Windows encrypted with DPAPI, on Linux encrypted with a key in the user's keyring. A program running as the user can read them ([details](Security-and-Privacy#session-cookies)). The user can clear everything in Settings.
- An optional local audit log of agent actions (off by default) can be forced on by policy. Nothing is sent anywhere. See [For organizations](For-Organizations#audit-log).

## Process model and trust boundaries

- One app process (the window and the browser web views), one `cozzle-cli pty-host` process that holds the terminals so they survive a restart, and the programs that run inside the terminals.
- The app listens only on `127.0.0.1`. Every request needs a random 48-character token that only cozzle terminals receive. The token is inherited by every program in a cozzle terminal, so such a program can drive the app.
- Agents run with the user's own permissions. Text from web pages, files and other agents is handed to an agent as data, which is a rule the agent follows, not a block cozzle enforces. Agents can run in a container that sees only the workspace folder.
- No remote control from phones, no relay server, no open port beyond `127.0.0.1`.

Details and the limits of each protection: [Security and privacy](Security-and-Privacy) and [Agents in containers](Agent-Containers).

## Admin controls

IT sets a managed policy that users cannot override: a configuration profile for the domain `tools.buzzle.cozzle` on macOS (deliver it with your MDM), the registry key `HKLM\Software\Policies\Buzzle\cozzle` on Windows, or `/etc/cozzle/policy.json` on Linux (only when owned by root and not writable by others).

| Policy key | What it does |
|---|---|
| `updateCheck` | Turns off the automatic and the manual update check. Deploy versions with your own tools |
| `updateHour` | Moves the automatic update check to one hour of the day (`0` to `23`, local time) |
| `bypassPermissions` | Forces **Run without permission prompts** and **Allow agents without permission prompts at once** off |
| `allowedAgents` | Limits which agents cozzle integrates with |
| `extensions`, `userScripts` | Turn off browser extensions and user scripts |
| `savedLogins`, `agentLoginConfirm` | Turn off saved logins, or force a question before agents use them |
| `loginVaultLock` | Cap how long the saved-login vault stays open on Linux and Windows |
| `editorAgentActions`, `designMode` | Turn off sending code or page picks to agents |
| `remoteWorkspaces` | Turns off remote folders |
| `agentTabInput` | Stops agents from typing into terminal tabs they did not create |
| `chromiumEngine` | Keeps browser tabs on the system web view; the optional Chromium engine cannot be downloaded or started |
| `agentContainers` | `"off"`, or `"required"` so worktree agents start in a container |
| `fanOut` | Limits how many agents one run may start (`0` turns it off) |
| `auditLog`, `auditLogPath` | Forces the local audit log on or off and sets where it is written |

Example and the full reference: [For organizations](For-Organizations). Check on one computer with `cozzle settings --scope policy`.

## Supply chain

| Evidence | What it is | Where |
|---|---|---|
| Signed update checksums | `SHA256SUMS.txt` signed with the team's Ed25519 key (`SHA256SUMS.txt.sig`). The release fails instead of publishing unsigned files | [Update signatures](Security-and-Privacy#update-signatures) |
| Sigstore signature | `SHA256SUMS.txt.sigstore.json`: the checksums are also signed keylessly with cosign by the release workflow's GitHub identity and recorded in the public Rekor transparency log | [Reliability and supply chain](Reliability-and-Supply-Chain) |
| GitHub build provenance | A signed statement that each release file was built by this repository's release workflow | `gh attestation verify` |
| SLSA Build Level 3 provenance | `cozzle-<tag>.intoto.jsonl` from the SLSA generic generator, a reusable workflow | `slsa-verifier` |
| SBOM | `cozzle-<tag>.cdx.json`, CycloneDX 1.5, every Rust dependency with version, license and package URL and the code that is in no crate, covered by the signed checksums | Release assets |
| Dependency policy | cargo-deny on every push and weekly: RustSec advisories, a license allowlist, crates.io only. The terminal engine is not a crate and is compared with its published security advisories in the same check. `osv-scanner.toml` lists the few transitive advisories with no fix upstream, each with a reason | [Reliability and supply chain](Reliability-and-Supply-Chain#dependency-rules) |
| Static analysis | CodeQL for the Rust code | [Reliability and supply chain](Reliability-and-Supply-Chain) |
| OpenSSF Scorecard | Weekly score of the repository's practices, shown as a badge in the README | [Scorecard](https://scorecard.dev/viewer/?uri=github.com/teamBuzzle/cozzle) |
| OpenSSF Best Practices | Passing badge for project 17648, and Baseline Level 1 at 100% | [bestpractices.dev](https://www.bestpractices.dev/projects/17648), [Baseline Level 1](https://www.bestpractices.dev/en/projects/17648/baseline-1) |
| REUSE | CI checks that every file states its copyright and license (`REUSE.toml`, license texts in `LICENSES/`): cozzle is MIT, the vendored `gpui-component` and one vendored agent skill are Apache-2.0 | [REUSE.toml](https://github.com/teamBuzzle/cozzle/blob/main/REUSE.toml) |
| VEX | [OpenVEX document](https://github.com/teamBuzzle/cozzle/blob/main/docs/vex.openvex.json) stating for each dependency advisory why cozzle is not affected. It is in the repository, not a release file | [docs/vex.openvex.json](https://github.com/teamBuzzle/cozzle/blob/main/docs/vex.openvex.json) |
| Release gate | cargo-deny and the engine checks run again on the tagged source before publishing; a release with a known vulnerability or a dependency outside `deny.toml` is not published | [release.yml](https://github.com/teamBuzzle/cozzle/blob/main/.github/workflows/release.yml) |
| Assurance case | Threat model, secure design principles and countermeasures | [docs/ASSURANCE_CASE.md](https://github.com/teamBuzzle/cozzle/blob/main/docs/ASSURANCE_CASE.md), [docs/ARCHITECTURE.md](https://github.com/teamBuzzle/cozzle/blob/main/docs/ARCHITECTURE.md) |
| Property tests and fuzzing | Random input for the parsers of outside data runs in `cargo test`; fuzz targets in `fuzz/` are run by maintainers before releases that touch the parsers, not by CI | [MAINTAINING.md](https://github.com/teamBuzzle/cozzle/blob/main/docs/MAINTAINING.md) |
| Protected main branch | Every change goes through a pull request approved by a team member other than its author, after CI passes | [Reliability and supply chain](Reliability-and-Supply-Chain) |
| Pinned actions | Every third-party GitHub Action is pinned to a commit hash, except the SLSA generator, which its verification requires to be referenced by a version tag | `.github/workflows/` |

No SPDX document is published; the SBOM format is CycloneDX.

### Verify a download

1. Download the file, `SHA256SUMS.txt`, `SHA256SUMS.txt.sig` and `cozzle-<tag>.intoto.jsonl` from the [release page](https://github.com/teamBuzzle/cozzle/releases).
2. Check the GitHub build provenance:

   ```sh
   gh attestation verify cozzle-v0.21.0-macos-universal.zip -R teamBuzzle/cozzle
   ```

3. Check the SLSA provenance with [slsa-verifier](https://github.com/slsa-framework/slsa-verifier):

   ```sh
   slsa-verifier verify-artifact cozzle-v0.21.0-macos-universal.zip \
     --provenance-path cozzle-v0.21.0.intoto.jsonl \
     --source-uri github.com/teamBuzzle/cozzle --source-branch main
   ```

4. Check the signed checksums. The public key is the block between `BEGIN PUBLIC KEY` and `END PUBLIC KEY` in `scripts/install.sh`. It needs OpenSSL 3 (not the `openssl` that comes with macOS):

   ```sh
   curl -fsSL https://raw.githubusercontent.com/teamBuzzle/cozzle/main/scripts/install.sh \
     | sed -n '/BEGIN PUBLIC KEY/,/END PUBLIC KEY/p' > update-key.pem
   openssl pkeyutl -verify -pubin -inkey update-key.pem -rawin \
     -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
   grep ' cozzle-v0.21.0-macos-universal.zip$' SHA256SUMS.txt | shasum -a 256 -c
   ```

5. Or check the checksums with [cosign](https://github.com/sigstore/cosign) and the Sigstore bundle, which needs no key file:

   ```sh
   cosign verify-blob SHA256SUMS.txt --bundle SHA256SUMS.txt.sigstore.json \
     --certificate-identity-regexp '^https://github.com/teamBuzzle/cozzle/.github/workflows/release.yml@refs/heads/main$' \
     --certificate-oidc-issuer https://token.actions.githubusercontent.com
   ```

Replace `v0.21.0` and the file name with the release and the file you downloaded.

## Vulnerability handling

- Report privately through GitHub private vulnerability reporting. A public issue is not used.
- We reply within 7 days to confirm the report and aim to release a fix within 30 days, sooner for an actively exploited issue.
- After the fixed release is out, we publish a GitHub security advisory and credit the reporter unless asked not to.
- Only the latest release (and `main`) gets security fixes. The app offers a fix as **Update Now**, and policy `updateCheck` stops that on managed computers, so deploy the new version yourself.
- Dependencies: RustSec advisories fail the build; see [Dependency rules](Reliability-and-Supply-Chain#dependency-rules). Advisories that do not affect cozzle are explained in the [VEX document](https://github.com/teamBuzzle/cozzle/blob/main/docs/vex.openvex.json).
- Every change, including a fix, is reviewed and approved by a team member other than its author before it is merged.

## Project governance

Roles, decisions, access continuity and the code of conduct: [GOVERNANCE.md](https://github.com/teamBuzzle/cozzle/blob/main/GOVERNANCE.md) and [CODE_OF_CONDUCT.md](https://github.com/teamBuzzle/cozzle/blob/main/CODE_OF_CONDUCT.md). Plans and known gaps: [ROADMAP.md](https://github.com/teamBuzzle/cozzle/blob/main/ROADMAP.md).

## License

cozzle is under the [MIT License](https://github.com/teamBuzzle/cozzle/blob/main/LICENSE): internal or commercial use, changes and redistribution, with no fees and no copyleft. The condition is to keep the copyright and license notice. Dependencies must fit the license allowlist in `deny.toml` (MIT, Apache-2.0, BSD, ISC, Zlib, Unicode, CC0, Unlicense, BSL-1.0, MPL-2.0, CDLA-Permissive-2.0), with two exceptions: the embedded JetBrains Mono font under OFL-1.1, and a bzip2 library (bzip2-1.0.6) that only a build script uses and no program contains. Every file states its license under the [REUSE](https://reuse.software) rules, checked in CI. The per-dependency list with licenses is the SBOM attached to each release, and the full license texts are in `THIRD-PARTY-NOTICES.txt` in every download. Open source license compliance and security assurance practices are described in [docs/openchain](https://github.com/teamBuzzle/cozzle/blob/main/docs/openchain/PROGRAM.md).

Claude Code, Codex and other product names are trademarks of their owners. cozzle is not affiliated with them.

## Known limitations

- **macOS is not notarized.** Releases are not signed with an Apple Developer ID. They are signed with the project's own self-signed certificate when the repository has one, otherwise ad hoc. Gatekeeper blocks the first launch of a downloaded dmg. The install script clears the quarantine flag, and for a dmg the user chooses **Open Anyway** in System Settings → Privacy & Security or runs `xattr -dr com.apple.quarantine /Applications/cozzle.app`. An administrator can do the same with a script or an MDM, or build and sign cozzle with the organization's own certificate from source.
- **Passkeys** need Apple's passkey entitlement, which only a Developer ID build has, so they are not available in the current releases.
- **Windows binaries are not code-signed.** SmartScreen may warn on first launch (**More info → Run anyway**). An administrator can allow the file after checking it with the steps [above](#verify-a-download).
- **No Linux package signing.** The Linux `.tar.gz`, `.deb` and `.rpm` files are covered by the signed checksums, but the packages carry no signature of their own, so check one with the steps [above](#verify-a-download) before you deploy it. The install script checks the signature when `openssl` can read Ed25519 keys.
- **The macOS install script checks only the checksum**, not the signature, because the `openssl` that comes with macOS cannot read Ed25519 keys; the app's own **Update Now** always checks the signature.
- **Agents are not sandboxed by cozzle** unless you use [Agents in containers](Agent-Containers) or your own sandbox. They have the user's permissions.
- **Fuzzing is not part of CI.** Maintainers run the fuzz targets by hand before releases that touch the parsers.
- **Only the latest release is supported.** There is no long-term support branch.

## Sources

- [README.md](https://github.com/teamBuzzle/cozzle/blob/main/README.md)
- [src/update.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/update.rs)
- [src/avatar.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/avatar.rs)
- [src/crash.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/crash.rs)
- [src/policy.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/policy.rs)
- [src/github.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/github.rs)
- [src/remote.rs](https://github.com/teamBuzzle/cozzle/blob/main/src/remote.rs)
- [.github/workflows/release.yml](https://github.com/teamBuzzle/cozzle/blob/main/.github/workflows/release.yml)
- [SECURITY.md](https://github.com/teamBuzzle/cozzle/blob/main/SECURITY.md)
- [deny.toml](https://github.com/teamBuzzle/cozzle/blob/main/deny.toml)

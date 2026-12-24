47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
<h1 align="center">XDroid360</h1>

<p align="center">An unofficial, experimental Xbox 360 emulator for Android, built on Xenia.</p>

<p align="center">
  <a href="https://github.com/TheCafeGuy/XDroid360/releases/latest">Download the latest release</a> ·
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#building">Building</a>
</p>

XDroid360 runs Xbox 360 games on Android phones over Vulkan. Snapdragon phones with an Adreno GPU are
the main target, using either the system driver or a Turnip (Mesa) driver. It is a fork of
[Xenia Edge](https://github.com/has207/xenia-edge), which is based on
[Xenia Canary](https://github.com/xenia-canary/xenia-canary) and the original
[Xenia](https://github.com/xenia-project/xenia). Android-specific code lives in `xdroid-core/`
(native) and `xdroid-app/` (Kotlin app). The rest of the tree stays close to Xenia Edge.

## Status

**Experimental.** The project started because Ace Combat 6 would not run well in any Android
emulator. The first goal is one game on one phone, played start to finish at a stable 30 FPS, with no
glitches, audio dropouts or crashes even when the phone is hot. More games and phones come after that.

| | |
|---|---|
| Target game | Ace Combat 6 (title ID 4E4D07D1). Other games are untested; reports are welcome. |
| Tested phone | OnePlus 12 (Snapdragon 8 Gen 3, Adreno 750) with a Turnip driver |
| Current result | Missions hold the game's 30 FPS cap |

Expect bugs, crashes and missing features. See [Known issues](#known-issues).

## Features

### Playing
- **On-screen controls**:
  - two analog sticks, D-pad, A/B/X/Y, bumpers, triggers, Back and Start, plus a menu button that
    opens the quick menu;
  - multi-touch, and each stick is centered where your finger lands;
  - vibration on press, and double tap a stick to click it (L3/R3).
- **Touch layout editor**: drag any control, resize it, hide it, set the opacity, or reset to the
  default layout. Your layout is saved.
- **Physical controllers** map to the Xbox 360 layout automatically. On-screen controls hide while a
  controller is connected and come back when it disconnects.
- **Controller remapping**: assign any controller button to any Xbox 360 input, or go back to
  automatic.
- **Quick menu**:
  - opens with Select+Start, the controller's Back button, the on-screen menu button, or by holding
    the ⚑ flag;
  - shows live performance stats, and holds the controls settings and game exit;
  - the PS/Home button toggles fast forward.

### Your games and data
- **Game library** with search, recent games, a per-folder or whole-folder scan, and optional box art
  downloaded by title ID.
- **DLC and title updates** install from the app.
- **Backup and restore**: export game saves, emulator settings and controls to a `.zip`, and import
  them on the same phone or another one. On import, pick **Merge** to keep your other saves, or
  **Replace** to clear those games' saves first.
- **Global and per-game settings.**

### Graphics and performance
- **Custom GPU drivers**: install a Turnip (Mesa) driver `.zip` from the Driver tab, or keep the
  system driver.
- **Game-specific fixes**, starting with Ace Combat 6. For example, a fix for one-frame HUD garbage:
  missing glyphs, a broken radar, and text drawn as blocks.
- **Adapts the screen refresh rate to the game**, for example 30 Hz content instead of a 120 Hz panel,
  to save power.
- **Tells Android how much CPU the game needs** (ADPF performance hints), so clocks match the real
  demand instead of running at full speed.
- **AMOLED tone mapping** option.
- **Device check**: phones whose CPU cannot run the native code get a clear message instead of a crash.

### Reliability
- **Session reports**: if a session ends in a crash, the app finds it on the next start, which makes
  bug reports easier.
- **In-game glitch report**: tap the ⚑ flag to mark the moment a glitch happens.

### PC mirror (experimental)
- **Play on a Windows PC over the USB cable**, with sound. The phone encodes the game picture and our
  own viewer shows it; the phone screen goes black and its speaker mutes while the viewer is
  connected.
- Turn on **PC mirror (experimental)** in the library (every game then starts with the mirror on,
  handy with a controller connected) or in the in-game menu, and start `xdroid-viewer.exe` on the PC,
  in either order. The viewer is an optional download in each release (unsigned, SHA-256 in the
  release notes); its full source is in `xdroid-viewer/` if you prefer to build it.
- Needs USB debugging on the phone and Google's platform-tools (`adb`) on the PC.

## Planned

On the way, roughly in this order:

- touch controls that feel and look closer to a real controller: dead zones, a floating stick,
  analog triggers, stronger vibration, 360-style buttons, presets per screen size, per-game layouts,
  and an optional fast-forward button;
- a redesigned quick menu with tabs, usable with a controller or touch;
- controller and touch settings available from the start screen;
- a per-game auto-tuner, dynamic 60/40/30 FPS, and better behavior when the phone is hot.

## Requirements

- Android 10 (API 29) or newer, arm64.
- A Snapdragon phone with an Adreno GPU and an ARMv8.2 or newer CPU. Older CPUs (Snapdragon 835, 660,
  665, 680 class) are not supported.
- Vulkan. Adreno 7xx with a Turnip driver is the tested path.
- Your own legally dumped games (`.iso`, `.xex`, `.zar`). None are provided.
- PC mirror only: a Windows 10 or 11 PC, a USB cable, USB debugging on the phone and `adb` on the PC.

## Install

1. Download the `.apk` from [Releases](https://github.com/TheCafeGuy/XDroid360/releases).
2. Install it. New versions update the old one in place and keep your settings.
   The package id is `io.github.thecafeguy.xdroid360`.
3. Optional: check the file's SHA-256 and the signing certificate listed in the release notes.

## Known issues

- Audio can crackle when the phone is hot.
- The hangar in Ace Combat 6 can crash when you scroll the aircraft list very fast.
- Some textures can appear late or be missing.
- Ace Combat 6 can start without music (about 2 of 36 starts). Restart the game if the title screen
  is silent.
- The PC mirror is experimental: short stalls and tearing are possible.

To report a problem, open an issue with your phone model, Android version, the game and what you saw.
A screenshot or a short video helps.

## Legal

- XDroid360 is not affiliated with, endorsed by or sponsored by Microsoft, Xbox, or any game publisher.
  "Xbox" and "Xbox 360" are trademarks of Microsoft Corporation. Game names are trademarks of their
  respective owners and are used only to describe compatibility.
- XDroid360 contains no Microsoft code, firmware or SDK material, and no copyrighted game content.
- Piracy is not supported. Use only games you own and dumped yourself from your own discs or console.
  Do not ask for, link to or share game files, keys or firmware in this repository.
- **Box art** is fetched from Microsoft's public marketplace image host by title ID, only when you
  choose to download it.

## License

- Xenia and XDroid360 code: BSD 3-Clause, see [LICENSE](LICENSE).
- Third-party components keep their own licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md);
  the app also shows them under About › Open-source licenses.
- FFmpeg and libmspack (LGPL 2.1) are statically linked. Their source, and the XDroid360 source needed
  to relink the app against modified versions, are available from this repository at the commit each
  release was built from.
- Portions of `xdroid-core/` are derived from [AC6_recomp](https://github.com/sal063/AC6_recomp)
  (BSD 3-Clause). Each such file carries its notice.

## Building

See [docs/building-android.md](docs/building-android.md): Gradle, NDK 29 and CMake 3.30, Windows host
for now. Desktop builds of the upstream tree are described in [docs/building.md](docs/building.md).

## Contributing and security

- [Contributing guide](.github/CONTRIBUTING.md): information sourcing rules (no XDK material), code
  layout, and how to report bugs.
- [Security policy](SECURITY.md): report vulnerabilities privately.

## Credits

XDroid360 exists thanks to the work of others:

- the [Xenia](https://github.com/xenia-project/xenia) team and contributors;
- the [Xenia Canary](https://github.com/xenia-canary/xenia-canary) and
  [Xenia Edge](https://github.com/has207/xenia-edge) maintainers;
- [AC6_recomp](https://github.com/sal063/AC6_recomp) (rexglue);
- the Mesa / Turnip developers, and [libadrenotools](https://github.com/bylaws/libadrenotools) for
  custom driver loading;
- every project listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Made by TheCafeGuy.

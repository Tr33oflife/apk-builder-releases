# APK Builder

**Signed Android builds, on this PC.**

APK Builder is a small Windows program that builds apps on your own machine — no cloud build minutes, no uploads, nothing metered. Flutter and Gradle projects become signed Android APKs; Go projects become Windows programs; Flutter projects can also build as Windows bundles. Your source, your keystore and your passwords never leave the PC. The app only touches the network when you ask it to: GitHub sign-in, publishing, update checks, and tool downloads.

**Runs on:** Windows 10/11 · **Builds:** Android APKs · Windows programs

📥 **[Download the latest release](https://github.com/Tr33oflife/apk-builder-releases/releases/latest)** — installer or portable ZIP, same program · [All releases](https://github.com/Tr33oflife/apk-builder-releases/releases) · [Source (MIT)](https://github.com/Tr33oflife/apk-builder)

![A build in progress: the eight build stages on the left with their states, the live build log streaming on the right](docs/images/build.png)
*A build running. Eight stages — pre-flight, source, dependencies, codegen, tests, signing, build, verify — with the live log beside them.*

---

## What you need

- A **Windows PC**.
- The toolchains your project uses — Git, a JDK, the Android SDK, Flutter. The built-in health checklist tests each one and can download what's missing.
- For signed release APKs, **your keystore**. The app reads it locally at build time; passwords are typed per build and never stored.
- Optionally, a **GitHub account** — for publishing releases and for watched build drops.

## What it does

### Four build routes

- **Flutter → Android APK** — split per ABI (armeabi-v7a, arm64-v8a, x86_64), with dart defines, codegen and test commands from the profile.
- **Gradle → Android APK** — the project's own Gradle build, using its pinned wrapper.
- **Go → Windows program** — a single version-stamped `.exe`, cross-compiled from Go source.
- **Flutter → Windows bundle** — the Release folder, zipped, ready to run.

### Pick a source, set it up, build

Three steps. Drop a project folder or a zip onto the app, give it a Git address, or connect GitHub and pick the repo from a list. Everything about a project — branch, ABIs, signing, output folder, publish target — is saved as a **profile**, so the next build of the same app is two clicks. A plain-language ready line on the setup screen tells you what's still missing before you press Build.

![The build setup screen: ABIs, output folder, dart defines, codegen and test commands, the signing box, and the ready line at the top](docs/images/setup.png)
*Setting up a build. The red line at the top is the ready check doing its job — it names what's missing instead of letting the build fail later.*

### Sign in to GitHub — no token pasting

The **Connect GitHub** button signs you in through your browser (a short code, approved on github.com). The token is kept in the Windows Credential Manager and is used for the repo picker and for publishing.

### Signing stays home, and the result is checked

Signing material is read on this PC, at build time, and removed again when the build ends. The Verify stage then checks the finished APK's signer fingerprint against the expected SHA-256 and reads back its version — a build that signed with the wrong key fails loudly instead of shipping quietly.

### Built for long, heavy builds

- A **warm working tree** per project, so repeat builds skip the clone-and-fetch churn.
- **Fast resume** — unchanged sources skip dependencies, codegen and tests.
- **Quick build** — a 32-bit-only APK for a fast smoke test.
- A **build queue**, and an automatic one-ABI-at-a-time retry if the compiler runs out of memory.

### When something fails, it says why

The toolchain health checklist (in Settings) tests Git, Flutter, Java and the Android SDK and offers the fix for whatever fails — including downloading the missing piece. Build failures come with plain-language guides matched to the error, not just a raw log.

![The toolchain health checklist: Git, Java and the Android SDK pass; Flutter fails, with a one-click download offered as the fix](docs/images/toolchain.png)
*The health checklist catching a broken Flutter install — and offering the download that fixes it.*

### After the build

Publish straight to a GitHub releases repo (the app reads the release back afterwards to prove the upload landed), install the APK on a TV over ADB, open the output folder, or export the log. Every finished build lands in Recent builds with its per-step timings and its artifacts listed.

![Recent builds: a succeeded build with its per-step timing bars, the two APKs it produced with their signer check, and the Publish button](docs/images/history.png)
*Recent builds. Per-step timings, the artifacts, the signer check — and Publish, right on the card.*

### Watched build drops

Point a **watch** at a repository and this PC becomes its builder: push an `apk_builder.yaml` manifest — or a release tag, depending on the watch — and the app queues the build, parks it if it needs a signing password, and posts the receipt back as a GitHub commit status when it's done.

### Processes

One room lists every running build, the tool processes it spawned, and other long-running programs — including which ones have gone quiet and are probably wedged — with a force-stop for the stuck ones.

### Housekeeping

Backup and restore for profiles and settings, a Clean up room for caches and old outputs, a disk-space line that warns before a build runs the drive dry — and **in-app updates**: the app checks this repo and offers new versions itself.

---

## Downloads

Grab the newest build from the **[Releases page](https://github.com/Tr33oflife/apk-builder-releases/releases)**. Each release carries:

| File | For |
|---|---|
| `apk-builder-v<version>-windows.zip` | Windows 10/11 — unzip anywhere and run `ApkBuilder.exe` |
| `version.json` | The update manifest the app checks — you don't need this by hand |

The app is unsigned, so Windows will warn on the first run: **More info → Run anyway**. After that, updates arrive inside the app.

---

## Changelog

### v1.3.9 — Republish an already-published build to stable

A build published to beta now shows a "Publish to Stable" button in History, and a build published to stable shows "Publish to Beta". History remembers a publish per channel, so a build published to both shows both destinations. Publishing from History uploads the build's local artifacts, so it never downloads anything from GitHub and a stale API response can't block the move to stable. Carries 1.3.8 whole.

### v1.3.8 — A visible Publish to Beta button

History rows for succeeded, unpublished builds now show "Publish to Beta" beside "Publish to GitHub" when the profile has a beta repo set. It publishes straight to the beta repo as a prerelease — no confirm after it, the button names the destination. Same button on the Home inbox "not published" items. Also fixes a 1.3.7 defect where opening a profile in the editor threw an error and the publish fields never filled in. Carries 1.3.7 whole.

### v1.3.7 — Re-read the signer from the keystore

A "Re-read from keystore" button now sits next to the Expected signer field in the profile editor and the wizard. It reads the fingerprint off the attached keystore with keytool and overwrites the field — no hand-pasting, no new key generated, nothing in the keystore changed. It closes the gap behind the Calibre Reader 0.1.1 Verify failure, where the fingerprint and the keystore had come from two different generations. If the read fingerprint already matches, it says so and changes nothing. Carries 1.3.6 whole.

### v1.3.6 — Publish to beta channels

A profile can now carry a second publish target — a beta repo beside the stable one (the TavV profile ships with tavv-beta-releases). Every Publish button asks Stable or Beta, naming the repo and channel, only when the profile has a beta repo — otherwise it behaves exactly as before. A beta publish creates a prerelease in the beta repo; stable publishes are unchanged. Queue jobs carry a publish channel (default stable). History and the inbox show where a build was published (repo + channel). Carries 1.3.5 whole.

### v1.3.5 — Stale work folders no longer kill the build

A work folder that exists without its .git (leftover from an interrupted build) used to die at Source — git refuses to clone into a non-empty folder. The builder now moves it aside to a timestamped backup next to it (nothing deleted) and clones fresh, logging the backup path. The dirty-tree guard for real clones is untouched. The health panel now tells the three clone states apart (present / missing / exists-but-not-a-clone) instead of calling a stale folder "no clone yet". Same handling at the watch paths. Carries 1.3.4 whole.

### v1.3.4 — Dismiss the "Waiting on you" list

Every row on Home's "Waiting on you" section gets an X, plus a Dismiss all in the header. Dismiss hides the row from Home only — nothing is deleted and nothing is unpublished: the build stays in History with its Publish to GitHub button, and a dismissed parked build stays parked in Watches → Remote queue. A new park after a dismissal makes the line come back. When everything is dismissed, the section hides. Carries 1.3.3 whole.

### v1.3.3 — Keys at creation, refresh that survives failure, a Queue room

The token refresh was written and wired but failed silently — one bad response deleted the stored refresh token and recorded nothing, which is how the token died on Dec 18. A failed refresh now never deletes the refresh token or its expiry (only disconnect/reconnect clears them); failures are recorded with time and error and shown in token health and the sidebar; refresh starts when under an hour remains and retries after a failure. And the key for a new project now exists before any build ever runs: a profile created with signing on and no key material gets its keypair generated at creation — queue recipe, wizard, or editor — so a remote push for a brand-new app builds and publishes with no clicks and no profile made by hand. Queue-claim parks get the same auto-key as a backstop, and a parked queue row gets a "Create a signing key and release" button. Queue gets its own sidebar room with a live badge (queued + parked), and queued jobs can take their password in advance (stored locally only, never sent to the Worker). Carries 1.3.2 whole.

### v1.3.2 — Automatic signing keys + a real discovery check

When a build parks NEEDS PASSWORD against a profile with no key attached at all, the app now creates the pair itself — a random 24-character password and a keytool keystore (RSA 2048, 27 years) — under the storage base's keys folder for that profile, attaches it in keyfile mode so later builds sign unattended, and releases the parked build. A parked entry gets a "Create a signing key and release" button on its History record, no new push needed. The password is recoverable from the generated key.properties and never appears in logs or notifications. The Watches room also gains a "Check for new projects now" button that forces an account-watch discovery cycle past the 5-minute throttle and reports what it found — the old "Check now" only ever polled watches that already exist, so it is relabeled "Check watched repos now". Carries 1.3.1 whole.

### v1.3.1 — One button clears every work folder

The owner cleared the TavV work folder by hand three times in one night: the per-profile "Clean outputs" button only removes build/ and .dart_tool/, while the generated registrant files and untracked folders that block the pull survive it. The Clean up screen now has a single Clear all work folders button — it deletes every repo profile's whole work folder (the local clone) in one tap, with a confirmation, and reports how many folders were cleared and how much was freed. Local-source profiles are never touched, and it refuses while a build is running. Carries 1.3.0 whole.

### v1.3.0 — When a build fails, it says why

Four builds in a night died on an empty "Flutter exists but did not run: " — so now every toolchain probe keeps its diagnostics (exit code or timeout, elapsed time, the tail of the tool's output) and the failure line prints them; pre-flight retries a failed-to-run probe once after 5 seconds and takes the second check as the verdict. The Keys screen grows an Export bundle button per profile (keystore + key.properties as one ZIP — complete for key file profiles; keystore profiles carry a README in the bundle stating their passwords are typed per build and not included) and a stray-keys list: keystores found on disk in the keys folder, profile source folders, and work folders that no profile references. Carries 1.2.0 whole.

### v1.2.0 — The completeness pass

GitHub token health: the sidebar now says "Token expired" or "Token expiring" with the reason, backed by a live probe, instead of a false "Connected". A Signing keys inventory (the Keys screen): every profile's signing arrangement, whether the keystore is actually on this PC, its expected signer, and a backup nag until you confirm it's backed up. Optional Play app bundle (.aab) output on the Flutter and Gradle routes. A Rust build route (Cargo.toml projects: cargo build --release, managed rustup install, health check included). Release notes generated from the commit log when a repo carries no RELEASE_NOTES.md. The app version now also shows in the sidebar footer and on the Settings screen. Carries 1.1.0 whole.

### v1.1.0 — Watch the whole account

A third kind of watch: turn on the GitHub account watch and the app lists your repositories every few minutes, checks the new or changed ones for an `apk_builder.yaml` manifest, and offers each hit — Watch it, Build now, or Ignore — on the Watches screen and in the Home inbox. An optional auto mode turns discoveries into watches on sight (they still baseline first, so nothing builds until the next push). Carries 1.0.3 whole.

### v1.0.3 — The design, transcribed

The approved 1.0 mockup, implemented from the mockup itself this time: top bar with version chip, sidebar Profiles list with lit watch dots and the GitHub Connected block, "Ready to build" Home with the toolchain sentence and source bar, tag-pill project cards with Watching and Last lines, the build's name over a dotted step list, History as rows in one panel, and the build bar at the bottom of the window with its gold-to-green progress track. The quiet palette now covers every screen. Carries 1.0.2 whole (wizard, stale-update fix, and the 1.0.0 release pass).

Full notes live on each [release](https://github.com/Tr33oflife/apk-builder-releases/releases); the headlines:

### v1.0.2 — The design, implemented
The approved design is now actually in the app: source builds front and centre (hero drop zone, Open a folder / Open a .zip), lit status dots on project cards, raised gradient cards and bars, and History rows that name each build's source. Also fixed: the update banner could offer a downgrade (a stale verdict from an older install) — it can't any more.

### v1.0.1 — Start a watched project from the app

- **New watched project wizard** (Watches screen): one form — repo typed or picked from your GitHub account, name, branch, route — creates the project profile and its bound build watch together. No more building the profile first and registering the watch second.
- Duplicate repo+branch watches and project-name collisions are refused with an explanation; an existing profile for the repo is reused.

### v1.0.0 — The general release

- **Installer or portable ZIP** — the same program, your choice of install.
- **Demo build** on Home: a tiny public project builds end-to-end in about two minutes.
- **Crash recovery**: interrupted builds are recorded, their Gradle daemons stopped, and Retry rebuilds them.
- **Disk discipline**: per-project retention prunes old build files automatically; low disk warns at pre-flight.
- **Self-update safety**: the previous version is kept and restored automatically if an update fails to start.
- **Retry semantics, concurrency guardrail, plain-English failure summaries, a diagnostics ZIP export, the Home "Waiting on you" inbox, log filter/copy/follow-pause, and a full design pass** (one icon set, designed empty states, plainer labels).
- **Source is public** under MIT, with FAQ and a support policy (latest release only). No telemetry, ever.

### v0.9.44 — The build title names the version

- The build bar, status banner and build toasts now read "TavV v2.26.0 (1324)" instead of just the profile name: the run carries the project version from the moment any stage learns it — the request, the Source step's project read, or the first built APK's identity for Gradle projects.

### v0.9.43 — Queue jobs can bring their own profile

- A remote-queue job may carry a profile recipe (repo, route, publish target, branch); when the named profile does not exist on the PC, the app creates it from the recipe and builds — new apps no longer need a watch or a hands-on profile setup before their first queued build.

### v0.9.42 — Disconnect GitHub exists now

- A Disconnect GitHub button in the sidebar footer, shown exactly when a token is set and wired to the token-delete endpoint that previously had no UI control at all — with a token stored, the connect form hides itself, so a dead token left no way back in.

### v0.9.41 — House Remote can publish again

- The release-asset upload URL query-escapes the asset name: House Remote's APK filename contains spaces and plus signs, and sent raw the upload request was malformed — GitHub's upload edge never answered and auto-publish died at the timeout on 1.4.0 and 1.4.1, while TavV's clean-named assets published fine.

### v0.9.40 — Publish is visible, bounded, and honest

- The step list gains a Publish step (running while the chain publishes, then ok / failed / skipped), the publish attempt logs its start, and the GitHub API timeout drops from 10 minutes to 2 — a stalled upload no longer sits invisible at "Verify ok" for a quarter of an hour. Cancel build / Refresh report their result in the page, and Go-route builds can publish at all (their verified artifact record never carried the file's path).

### v0.9.37 — Paired builds (Settings toggle)

- When the new toggle is on, a pinned-commit build whose profile names an also-build target starts that target at the same time instead of chaining it after success. The paired build publishes only if the main build succeeds.

### v0.9.36 — Personal build gains built-in repo watches

- No changes for standard installs. The owner's personal build now seeds bound git watches for his other app repos (House Remote, Harbor, Recipes), each landing when its profile exists.

### v0.9.35 — Open output folder on every History card

- Every History record — published, failed, or cancelled — now has an Open output folder button that answers in the card (previously it appeared only on unpublished successes).

### v0.9.34 — Test buttons for notifications, and saves that prove themselves

- Settings gains Test ntfy, Test Discord, and Test relay buttons: each saves what is on screen, fires one test event, and prints the channel's own answer beside the button.
- Token saves (relay, queue, GitHub paste) now verify themselves — stored, read back, compared — and every save in Settings reports its outcome in words instead of failing silently.

### v0.9.33 — Retry keeps the original build's publish intent

- Every build record stamps the publish intent its dispatch carried; Retry build re-applies it, so a retried build publishes (or doesn't) exactly as the original dispatch did — closing the gap that left TavV 1309 and 1310 built but unpublished.
- Records from older versions carry no stamp; retrying a watch or folder build from one uses that dispatcher's publish-by-default.

### v0.9.32 — Changelogs are back on auto-published releases

- A build whose commit carries RELEASE_NOTES.md at its root publishes with that file's exact contents as the release body — read from the built commit itself, never from loose files on disk.
- No notes file (or an empty one) publishes exactly as before; a notes file can never fail a build or a publish.

### v0.9.31 — Builds stop refusing on Flutter's own files, and build news leaves the PC

- The dirty-tree guard heals the plugin-registrant files Flutter regenerates on every build; real edits still stop a build, named.
- The failure line is written into the build log itself, and failed git probes quote git's own words.
- Optional outbound notifications (Settings): ntfy phone notifications and Discord webhook posts for grabbed / started / succeeded / failed, plus finished builds posted — outcome and full log — to a results relay.

### v0.9.30 — The Windows build finds the right SDK, and GitHub stays logged in
- Windows-bundle builds now run their steps with the pinned Windows Flutter's folder first on the PATH. Project scripts locate their SDK from the first flutter.bat on PATH; with the Android Flutter first, the patched-engine script read the wrong SDK's engine stamp and refused good builds.
- GitHub sign-in keeps the login's refresh token and renews the access token in the background before it lapses. Connect once more after updating so the refresh token is on file.
- Git failures now quote git's own last lines instead of a bare "exit status 128".

### v0.9.29 — Build folders live on the storage drive
- The seeded profiles (TavV, House Remote, TavV Windows) hardcoded their work and output folders under the home folder, ignoring the storage base in Settings — on a machine with a small C: drive, the build trees landed there anyway. The seeds now follow the storage base like everything else.


### v0.9.28 — Retry build, right on the failure
- Failed and cancelled builds in History carry a **Retry build** button: one click re-dispatches the same profile, branch and pinned commit — watcher-dispatched builds included. Records now stamp their commit and origin (older records retry at the branch head), and a profile that signs with a typed password points at the Build screen instead of retrying blind.

### v0.9.27 — A dirty work folder names its files
- The Source step's dirty-tree refusal now lists the changed files (the check always ran git status — it threw the list away). Untracked copies of the builder's own staged signing files, left behind when a build is interrupted, are cleared automatically with a note in the log; anything else is named and never touched.


### v0.9.26 — The personal build sets up the TavV Windows chain itself
- A version bump for the public build (behaviour unchanged from v0.9.25). In the owner's personal build, a first-run seed now points the TavV profile's "Also build" at the TavV Windows profile and binds its Drive delivery — the v0.9.25 chain with no manual setup.


### v0.9.25 — Build the Windows version with the APKs
- Profiles can chain: an **"Also build after this one"** picker in the profile editor. When a build of the profile succeeds, the chosen profile builds right after it, from the same commit — watch builds included, one level deep, each profile publishing by its own settings (point a Windows-bundle profile at the same publish repo and its zip lands on the same release as the APKs).


### v0.9.24 — Edit watches in place

Each watch row has an Edit button that loads the watch into the form — poll rate included — and saving preserves its polling history, so a rate change never re-baselines or misses a push. No more delete-and-re-add.

### v0.9.23 — The watch poll timer is yours

The watch form's poll field is a dropdown — 30 seconds to 30 minutes — and the default drops from 5 minutes to 2, so existing watches pick up the faster rate on update with no action needed.

### v0.9.22 — Warm pipeline trees

Watched builds no longer clone fresh for every commit: a build whose repo is the profile's own runs in the profile's own warm work folder, and every other watch reuses one folder per watch — so Gradle's up-to-date checks, the codegen cache and the Dart tool state survive between pushes. A reused watch folder left dirty is re-cloned automatically; profile folders are never wiped.

### v0.9.21 — Builds can no longer stall on a GitHub sign-in window

The build's git and the branch listing authenticate as the GitHub account connected in the app, and every process the app starts runs with credential prompts disabled — a background build can never again wait on an account-picker click.

### v0.9.20 — The app lives in the system tray

Closing the window hides APK Builder to the tray instead of quitting — the watches, the queue and running builds keep going. Double-click the tray icon to reopen; right-click for Open / Quit. A Settings toggle restores X-quits.

### v0.9.19 — A sound when a build is grabbed

- The **Windows Asterisk sound** plays when a watcher, folder drop or queue job grabs a build — started, queued behind the running build, or parked for its signing password. It follows your Windows sound scheme and volume, and has its own Settings toggle beside the notification one.

### v0.9.18 — Windows notifications + live views

- **Tray notifications** when a watcher, folder drop or queue job grabs a build, when any build finishes, and when one parks for its signing password (mutable in Settings). Plus **Refresh buttons** on the Progress and History views, a **currently-building card** at the top of History, and **2-second auto-refresh** on both views while open.

### v0.9.17 — Background builds are visible

- A **now-building bar** (profile, current step, elapsed, origin — git watch / folder drop / remote queue / started here — plus the waiting queue and a waiting-for-password chip) and **toasts** when a background build starts, finishes, fails, or parks. Clicking the bar opens the live steps-and-log view. Background builds no longer run invisibly until they land in History.

### v0.9.16 — Folder build drops + watcher git-auth fix

- A **.zip with `apk_builder.yaml`** dropped into a watched folder is now a build request, dispatched through the watch ledger with delivery of the finished APKs back into the same folder. And git watches on private repos now poll with the app's own GitHub token — no more stalls on the PC's git credential helper. (Includes v0.9.15.)

### v0.9.14 — Folder watches (Drive delivery + landings)

- Profiles can **deliver finished APKs into a watched folder** (a Google Drive sync folder is the classic), and every APK that lands in a watched folder — from any source — is **verified and logged** in a landings ledger once it has finished syncing.

### v0.9.13 — The remote build queue

- APK Builder now **polls a small Cloudflare Worker queue** for build jobs posted over HTTPS and builds them with the profiles on the PC — hands-free, no Actions/Codemagic caps. Results report back automatically; jobs needing signing passwords park in the Watches room for a local release. (Also carries v0.9.12's cmd-flash hotfix.)

### v0.9.11 — A real Windows window, and the fast-resume fix

- APK Builder opens in **its own window** now (WebView2) — no console, no browser tab; closing it cancels any running build and leaves nothing behind. Fast Resume verifies the generated plugin linkage before trusting a skip, so the io.sentry failure can't recur silently.

### v0.9.10 — Keystore generation asks where to save, and fills the fields

- A **Save to folder** field with a **Browse** button in the dialog, prefilled with the managed default — pick any folder (for example on D:) before generating. The pair is filled into the setup and the loaded profile automatically; no hunting for the files afterwards.

### v0.9.9 — Hotfix: the keystore dialog's buttons work again

- In v0.9.7/v0.9.8 the Generate-a-keystore dialog opened but its buttons were dead — its markup sat after the app's script tag, so the startup wiring never reached it. Moved, and the order is now guarded by a test.

### v0.9.8 — Password generators

- Generate buttons beside the keystore dialog's password fields: strong 20-character passwords, look-alikes removed, shown in plain text so they can be saved.

### v0.9.7 — Generate a keystore

- No keystore yet? **Generate one on this PC** from Step 2 or the Profiles editor — keytool makes the keystore, a matching key.properties comes with it, the signing fields are filled in, and the new certificate's SHA-256 fingerprint is shown (and offered as the expected signer).

### v0.9.6 — GitHub sign-in

- **Connect GitHub** (device sign-in in the browser) replaces pasting a personal access token; the token lives in the Windows Credential Manager either way.

### v0.9.0 — Windows builds

- New route: **Flutter → Windows bundle**, alongside the Android routes.
- Publishing now attaches APKs and the Windows bundle to the same release when both were built for a version.

### v0.8.0 — Processes room

- See every running build, its tool children, and wedged processes — and stop the stuck ones.

### v0.7.0 — Watched build drops

- Git watches: a pushed manifest or tag becomes a build on this PC, with receipts posted back to GitHub.

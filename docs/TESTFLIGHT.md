# Our TestFlight build

Fork: https://github.com/stuV2/duo-desktop

Bundle ID: `com.stuv2.duodesktop`. Minimum iOS: 27.0.

App Store Connect name: **Duo Desktop by Stu** (the original name was unavailable).
App ID: `6839305832`. [App Store Connect record](https://appstoreconnect.apple.com/apps/6839305832/distribution).

Includes Mac screen sharing, SSH Terminal, Windows RDP, and JetKVM.
iCloud sync and unfinished basic VNC are off by default.

Build 0.1 (2) includes upstream through `8249be0` (upstream build 97):
reduced idle rendering, Mac Input and Emoji shortcuts, the refreshed icon,
and KVM web consoles alongside JetKVM. Our build numbers are independent
of upstream's. The new CloudKit `kvm` field is not needed with sync disabled.

## Build

Install Xcode 27.2, XcodeGen, CMake, and Rust via rustup. Set a Rust default
toolchain before building. The scripts fetch and verify the upstream dependencies.

From `app/`, create `signing.local.env` (ignored by Git):

```sh
DEVELOPMENT_TEAM=YOUR_TEAM_ID
```

Then run:

```sh
scripts/testflight.sh simulator
scripts/testflight.sh archive
```

## Upload

Sign into the paid developer team in Xcode. The iOS app record and explicit bundle
identifier are already registered. Run:

```sh
scripts/testflight.sh upload
```

Apple must finish processing the build before it becomes available in TestFlight.
Configure testers in App Store Connect. External testing may require beta review.
Increase `CURRENT_PROJECT_VERSION` in `app/project.yml` before each subsequent upload.

Signing details, generated projects, dependencies, archives, and export settings
stay local. Keep the bundled upstream licence notices intact.

For Mac connections, install the Duo Desktop fork's compatible Glass Act Host
as described in [INSTALL.md](INSTALL.md).

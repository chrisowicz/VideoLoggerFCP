# GitHub Releases

The repository is [chrisowicz/VideoLoggerFCP](https://github.com/chrisowicz/VideoLoggerFCP). Release assets contain complete macOS app bundles for Intel and Apple Silicon.

## Prepare the assets

```sh
sh Scripts/package-release.sh x86_64
sh Scripts/package-release.sh arm64
```

Each command builds a Release app, packages it with ditto, checks ZIP CRCs, extracts a temporary copy, verifies the signature and architecture, compares the full app tree and writes/verifies SHA-256. The version and build number come from Resources/Info.plist.

Build 105 outputs under ignored dist/Intel and dist/Apple-Silicon:

- VideoLoggerFCP.app
- VideoLoggerFCP-1.0.0-build105-macOS-Intel.zip and its .sha256 in Intel
- VideoLoggerFCP-1.0.0-build105-macOS-Apple-Silicon.zip and its .sha256 in Apple-Silicon

The archives include the executable, icon, license and English/Polish resources. Source projects, media and local diagnostic files stay outside the assets.

## Publish an authorized release

Commit and push the verified source changes. Create the tag v1.0.0-build105 at that source commit, create a draft release, and upload the two ZIP files with their matching SHA-256 files. Verify uploaded asset sizes and hashes before publishing. Release notes should state the tested scope, macOS 15 minimum and ad-hoc signature.

The packaging scripts only prepare local files. Publishing requires user authorization. Build artifacts remain release attachments and are ignored by Git.

## Install and verify

Extract the correct archive and copy VideoLoggerFCP.app to Applications. The packages are ad-hoc signed and are not notarized. On first launch, macOS may require System Settings → Privacy & Security → Open Anyway. See [Apple's opening guidance](https://support.apple.com/en-gb/102445).

With both the archive and checksum in one directory:

```sh
shasum -a 256 -c VideoLoggerFCP-1.0.0-build105-macOS-Intel.zip.sha256
```

Use the Apple-Silicon filename when checking that archive.

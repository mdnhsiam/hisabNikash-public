# HisabNikash — public distribution bundle

The free [HisabNikash 0.1.11 public preview](https://github.com/mdnhsiam/hisabNikash-public/releases/tag/v0.1.11) is available on GitHub Releases. Read the release's backup and restore instructions before replacing an older installation. It uses a new release signing key.

This repository hosts public distribution files and the information site. The source code stays in the separate private repository.

Core app use is free, offline and has no ads/subscription. Current public candidate offers local encrypted folder backup and readable PDF export. Public Google Drive is unavailable until production OAuth/certificate/provider testing is complete. A user's document provider may have its own storage/charges; this app buys nothing for them.

## Candidate status — 2026-10-31

Latest prepared app:0.1.10/code11. Local debug214/release215 JVM tests, both lint/build variants and APK alignment checks passed. Reports/statements load on demand; calculations/sorting use a worker dispatcher; immutable transaction filters reuse results. Phone performance is unmeasured.

The owner confirmed that a permanent release key has not yet been created. There is no public installable production APK or public download link. The debug test APK is not being uploaded as production. Keep one prominent latest-download link here after a signed artifact is verified; preserve normal version/update identity. Never upload private app source/history or signing material.

GitHub public releases can distribute the final APK; GitHub Pages can host these static information pages under GitHub Free within service limits. Keep APKs in release assets, not Pages/source history. No paid domain, paid Actions, server, card or billing linkage is needed for this path. Play/Android full-distribution registration is not included because it costs money. Country/device sideload requirements may still apply.

## Before enabling a download

1. Owner creates/backups a release keystore outside source and signs using the local helper or Android Studio. Never upload the key/password.
2. Verify exact non-debug certificate, package, version, min/target, APK digest, alignment and actual phone tests including backup/restore and native PDF.
3. Owner confirms the exact public-only repository/page/APK exposure. Do not change private source visibility.
4. Publish the signed APK with checksum/certificate and tested limitations. Replace the pending notice in `index.html` with the verified release link and update this page's status. Do not link a debug build as production.
5. Enable Pages only after reviewing these policy/support contents. Static pages collect no user data; the hosting provider handles normal web requests under its policy. No Google OAuth domain ownership is claimed merely by preparing files.

Support: mail.nhsiam@gmail.com. No signing key, private code, credentials, real financial data, tracking or third-party runtime scripts belong here.

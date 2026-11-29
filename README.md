# Household Finance — signed Android downloads

This public repository distributes the signed Android application and update manifest. Current release: **3.0.2 (Build 38)**, published November 29, 2026.

Use the app's **Check updates** feature, or open the [latest releases](https://github.com/ThePotato6801/HouseholdBillsWidget-Releases/releases). The updater checks the version, package, SHA-256 and original signing certificate before Android requests permission to install. It is not a silent installer.

## Distribution safety

The private source repository owns CI, APK compilation and exact owner-approved publishing. Only a successfully tested, non-debuggable APK signed with the existing application certificate may be released. The public asset must exist and be verified before update.json is changed. A public distribution repository never contains private source, bank/Sheet data, credentials, signing keys or account details.

The installed application needs no GitHub or Play Store login to receive an update. Preserve its existing package and signer so upgrades do not require uninstalling the app. Earlier releases remain available for recovery and upgrade verification.

The release manifest is the machine-readable authority for the currently offered version. This README does not authorize a new release.

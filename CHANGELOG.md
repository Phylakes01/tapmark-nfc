# Changelog

All notable releases of **Tapmark** (`com.tapmark.nfc`) are documented here. Compiled Android `.apk` packages for every version are archived on [GitHub Releases](https://github.com/Phylakes01/tapmark-nfc/releases).

---

## [v2.0.0] — Latest Stable (2026-11-30)

Major modernization replacing the Terminal workflow with native Android Host Card Emulation (Phone as Card).

### Added
- **Emulate Tab (Phone as NFC Card):** Full GUI for creating, selecting, activating, and stopping virtual NFC cards using Android `HostApduService`.
- **NFC Forum Type 4 Tag & Custom ISO-DEP Engine:** Serves standard Type 4 NDEF v2.0/v1.0 (`D2760000850101` / `D2760000850100`) and custom ISO-DEP applications (`F05441504D41524B01` or user-configured `F0`–`FF` AIDs).
- **One-Tap Tag Cloning:** Clone compatible NDEF tags and non-payment ISO-DEP cards directly from the Scan screen, Saved History, or inside the Emulate tab.
- **Virtual Card Templates:** Built-in GUI editors for Web Links (URL), Text/Notes, Wi-Fi Credentials (WSC), Contacts (vCard 3.0), and Custom ISO-DEP Badges.
- **Compatibility Guardrails:** Automatically inspects scanned cards to allow supported NDEF/ISO-DEP cloning while transparently blocking unsupported EMV payment cards and Crypto1/static-UID chips with clear GUI explanations.
- **Live Reader Monitor & Handshake Self-Test:** Real-time reader interaction log, tap counter, optional lockscreen protection (`Require Unlocked Screen`), and an in-app ISO 7816-4 handshake verifier.
- **Hardware Status Indicators:** Clear UI feedback for `Emulating`, `NFC Ready`, `Reader Only`, `NFC Off` (with NFC Settings shortcut), and `No NFC`.

### Changed
- Replaced the `Terminal` tab with `Emulate` while preserving all v1.0–v1.3 scanning, 3D card tilt/flip, 34 bank card artworks, EMV ledger, and Saved History features.
- Coordinated foreground NFC Reader Mode vs HCE Preferred Service switching so the phone reliably switches between scanning cards and acting as a card.

### Removed
- Removed the v1.4 Terminal checkout/keypad workflow and QR checkout dependency.

---

## [v1.4.0] — Deprecated (2026-11-24)

*Marked **Deprecated**: The Hybrid Payment Terminal workflow in `v1.4.0` has been superseded by `v2.0.0` Host Card Emulation.*

- Added Hybrid Payment Terminal tab with QR Ph / Hosted Checkout and NFC Tap-to-Pay Sandbox Demo.
- Retained all v1.3 card inspection and 34 bank card artwork features.

---

## [v1.3.0] — Legacy Stable (2026-11-23)

- Added custom vector card artwork themes across 34 issuers (19 Philippine banks & e-wallets and 15 global banks).
- Added flippable 3D Card Back with EMVCo CVV2/CVC2 protection explanation and chip cryptographic security fields.
- Added horizontal sample switcher chips on the Scan screen.

---

## [v1.2.0] — Legacy (2026-11-22)

- Compressed offline BIN database (`bin_db.tsv.gz`) for reduced APK footprint.
- Added animated copper-coil opening intro overlay.
- Expanded EMV chip transaction log discovery and decoding.

---

## [v1.1.0] — Legacy (2026-11-22)

- Added bundled global BIN database and privacy-safe 6-digit-BIN issuing bank resolver.

---

## [v1.0.0] — Initial Release (2026-11-22)

- Initial Tapmark release featuring Copper-Coil NFC scanner, EMV/NDEF/MIFARE inspection, tactile 3D card preview, and local Saved History.

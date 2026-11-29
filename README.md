# Tapmark

**Tapmark** (`com.tapmark.nfc`) is an Android NFC Card Inspector and Host Card Emulation (Phone-as-Card) app built in a warm archival paper and copper-coil design.

> **Distribution Repository Notice:** This public repository provides compiled, signed Android release packages (`.apk`), screenshots, and release notes only. Source code and development assets are maintained privately.

---

## App Preview

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/02-scanner-idle.png" width="190" alt="Copper Coil Scanner" /><br /><sub><b>Copper Coil Scanner</b></sub></td>
    <td align="center"><img src="docs/screenshots/07-emulate-active.png" width="190" alt="NFC Card Emulation" /><br /><sub><b>Phone Card Emulation (v2.0.0)</b></sub></td>
    <td align="center"><img src="docs/screenshots/08-scan-clone-ready.png" width="190" alt="One-Tap Tag Cloning" /><br /><sub><b>Clone Compatible Tag to Phone</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/03-bpi-card.png" width="190" alt="BPI Card Artwork" /><br /><sub><b>BPI Card Artwork &amp; EMV</b></sub></td>
    <td align="center"><img src="docs/screenshots/04-bdo-card.png" width="190" alt="BDO Card Artwork" /><br /><sub><b>BDO Mastercard Artwork</b></sub></td>
    <td align="center"><img src="docs/screenshots/05-gcash-card-back.png" width="190" alt="3D Card Back" /><br /><sub><b>3D Card Back &amp; Chip Security</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/06-transaction-history.png" width="190" alt="EMV Ledger" /><br /><sub><b>EMV Ledger &amp; Chip Logs</b></sub></td>
    <td align="center" colspan="2"><sub><b>Tapmark v2.0.0 Highlights</b><br />NFC Host Card Emulation (Phone as Card) &bull; Tag-to-Phone Cloning<br />Live Reader &amp; APDU Monitor &bull; Hardware Compatibility Guardrails<br />34 Bank Card Artwork Themes &bull; Offline + 6-Digit BIN Bank Lookup<br /><br /><i>Made by Jeremiah Temporado</i></sub></td>
  </tr>
</table>

---

## Key Features (`v2.0.0`)

- **NFC Card Emulation (Phone as Card)**
  - Uses standard Android **Host Card Emulation (HCE)** over ISO/IEC 14443-4 so your NFC-equipped phone acts as a virtual NFC card when presented to compatible readers.
  - **One-Tap Tag Cloning:** Clone compatible NDEF smart tags (`NTAG213`/`215`/`216`, MIFARE Ultralight NDEF, Web URLs, Wi-Fi credentials, vCard contacts, Plain Text, Smart Posters) straight from Scan or Saved History into an active virtual card.
  - **GUI Virtual Card Builder:** Create virtual Web Link, Text/Note, Wi-Fi Network, Contact vCard, or Custom ISO-DEP badges directly in the app—no command-line tools required.
  - **Activation, Lock Protection & Live Monitor:** Activate or pause card emulation with one tap, optionally require the screen to be unlocked before responding, run an in-app ISO 7816-4 handshake self-test, and inspect live reader activity in the GUI.
- **Contactless Card & Tag Inspection**
  - Reads EMV contactless payment cards (PPSE, AFL, PAN masking with tap-to-reveal, ATC, PIN try counter, chip transaction logs, and chip security fields).
  - Resolves issuing banks across 34 custom vector card artwork themes (19 Philippine banks & e-wallets and 15 global banks) using offline BIN tables and privacy-safe 6-digit-BIN lookup.
  - Inspects NDEF messages (URLs, Wi-Fi WSC, vCard, JSON, Android Application Records) and read-only MIFARE / ISO 15693 / FeliCa / Type 2 tag metadata.
- **Clear Hardware & Status Feedback**
  - Live top-bar and screen status indicators for `Emulating`, `NFC Ready`, `Reader Only`, `NFC Off` (with direct Android NFC Settings button), and `No NFC`.

---

## Smartphone NFC Emulation Compatibility Matrix

Tapmark enforces honest Android OS and NFC hardware boundaries instead of faking unsupported card cloning:

| Card / Tag Type | Emulation Support | Details |
| :--- | :--- | :--- |
| **NFC Forum Type 4 NDEF Tags** (URLs, Wi-Fi, vCard, Text, Smart Poster, cloned NTAG/Ultralight NDEF) | **Supported** | Broadcast via standard NFC Forum Type 4 Tag v2.0 & v1.0 HCE; readable by Android, iOS, and desktop NFC readers. |
| **Custom ISO-DEP Virtual Badges** (Proprietary `F0`–`FF` AIDs) | **Supported** | Served over ISO 14443-4 APDU (`SELECT AID` FCI, `READ BINARY`, `GET DATA`). |
| **MIFARE Classic with NDEF** | **Partial (NDEF Only)** | Readable NDEF records can be cloned to Type 4 HCE; Crypto1 encrypted sectors and static UIDs cannot be cloned. |
| **EMV Bank Payment Cards** (Visa, Mastercard, Amex, BPI, BDO, GCash, Maya) | **Not Supported** | Blocked with GUI explanation. EMV private keys reside inside non-exportable Secure Element silicon and sign each tap dynamically. |
| **Static-UID Doors / Encrypted Transit Cards** (MIFARE Classic Crypto1, FeliCa, ISO 15693) | **Not Supported** | Unrooted Android HCE operates at ISO 14443-4 and randomizes the low-level RF UID on every tap. |

---

## Releases & Downloads

Download verified APK builds from the [**GitHub Releases**](https://github.com/Phylakes01/tapmark-nfc/releases) page:

| Version | Status | Package | Highlights |
| :--- | :--- | :--- | :--- |
| **`v2.0.0`** | **Latest Stable** | [`Tapmark-v2.0.0.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v2.0.0) | Replaces Terminal with NFC Host Card Emulation (Phone as Card), tag cloning, virtual card builder, live APDU monitor, and compatibility guardrails. |
| `v1.4.0` | **Deprecated** | [`Tapmark-v1.4.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v1.4.0) | Legacy Hybrid Terminal experiment (superseded by `v2.0.0` HCE card emulation). |
| `v1.3.0` | Legacy Stable | [`Tapmark-v1.3.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v1.3.0) | 34 custom bank card artworks, flippable 3D card back, and EMV chip security inspection. |
| `v1.2.0` | Legacy | [`Tapmark-v1.2.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v1.2.0) | Animated launch intro, compressed offline BIN database, and EMV chip transaction logs. |
| `v1.1.0` | Legacy | [`Tapmark-v1.1.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v1.1.0) | Added global BIN lookup and privacy-safe 6-digit-BIN issuer resolver. |
| `v1.0.0` | Legacy | [`Tapmark-v1.0.apk`](https://github.com/Phylakes01/tapmark-nfc/releases/tag/v1.0.0) | Initial Tapmark NFC Card Inspector & Saved History release. |

See [CHANGELOG.md](CHANGELOG.md) for detailed release notes and [SHA256SUMS.txt](SHA256SUMS.txt) for package checksums.

---

## Installation (Android 8.0+ / API 26+)

1. Download **`Tapmark-v2.0.0.apk`** from the [Latest Release](https://github.com/Phylakes01/tapmark-nfc/releases/latest).
2. *(Optional)* Verify the SHA-256 checksum against `SHA256SUMS.txt`:
   - `Tapmark-v2.0.0.apk`: `44dc6e008a2f69e513e6715f418bbed084dae3f5ecfff94a0051a67a54161691`
3. Open the downloaded `.apk` on your Android device and allow installation from your browser/files app if prompted.
4. Enable **NFC** in Android Settings to use physical card scanning and Phone Card Emulation.

---

Made by Jeremiah Temporado

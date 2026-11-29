<div align="center">

<img src="app_logo.png" alt="MetaShieldZ logo" width="72" height="72">

# MetaShieldZ

**Inspect, sanitize, camouflage, and audit file metadata locally on your PC.**

Scan files for active traps and privacy leaks before sharing, strip hidden metadata without losing image quality, substitute identifying traces with plausible Ghost profiles, and run read-only forensic audits—all offline on Windows.

<p>
  <a href="https://github.com/Nightmare13123/MetaShieldZ/releases/latest">
    <img src="https://img.shields.io/badge/Download_for_Windows-Latest_Release_%28.exe%29-059669?style=for-the-badge&amp;labelColor=047857&amp;logo=windows&amp;logoColor=white" alt="Download MetaShieldZ for Windows from GitHub Releases" width="481" height="36">
  </a>
</p>

**Windows 10 / 11 (64-bit) · Free and ad-free · Local processing · English & Spanish**

[Download](#download-and-install) · [Clean & Threat Radar](#clean-metadata-and-threat-radar) · [Ghost Mode](#ghost-camouflage) · [Forensic Detection](#forensic-detection) · [Supported Formats](#supported-formats) · [Advanced Protection](#advanced-protection-and-settings)

</div>

## Download and install

1. Open the [latest release](https://github.com/Nightmare13123/MetaShieldZ/releases/latest).
2. Under **Assets**, download **`MetaShieldZ-Setup-<version>.exe`**.
3. Run the installer and open **MetaShieldZ**. During setup you can optionally add **Clean with MetaShieldZ** and **Audit with MetaShieldZ** to the Windows Explorer right-click menu. Drag files or folders into any tab to begin.

MetaShieldZ is a desktop application built with **PySide6 (Qt)**. All file scanning, sanitization, Ghost camouflage, OCR, and forensic auditing run locally on 64-bit Windows 10 or 11 with no account, cloud upload, or telemetry. An internet connection is used only for GitHub update checks, in-app installer downloads, and optional GitHub Issues feedback. Available in **English and Spanish** (auto-detected from Windows, with live switching inside the app).

| Release asset | What it gives you |
| --- | --- |
| `MetaShieldZ-Setup-<version>.exe` | The Windows desktop application, including bundled offline RapidOCR models for Ghost Render and Advanced Forensic Detection. Start here for a new installation or update. |

## Clean metadata and threat radar

- **Early-Warning Threat Radar:** Drag and drop files or folders to classify findings into **HOSTILE**, **CRITICAL**, **MEDIUM**, and **SAFE** before you open or share them. Detects active traps (IP loggers, webhooks, canary tokens, UNC/SMB NTLM traps, Moniker links, PDF execution actions, Office VBA/XLM macros, OLE packages, remote templates, DDE formulas, SVG scripts/XXE, and hidden trailing payloads) as well as passive leaks (emails, exact GPS coordinates, local paths, hardware serials, API keys, and hidden EXIF thumbnails).
- **Three protection strategies:**
  - **Total Wipe:** Removes personal metadata, comments, revision history, hidden document data, and disarms active executable vectors.
  - **Ghost Camouflage:** Neutralizes threats and replaces identifying metadata with plausible fictitious device or document profiles.
  - **Disinfect Only (Surgical):** Disarms macros, scripts, and hostile vectors while keeping genuine authors, dates, and document properties intact, with configurable Office macro policies (**Ask**, **Disarm**, or **Keep**).
- **Non-destructive workflow & Diff Auditor:** Originals are never overwritten—save to a `_clean` subfolder (default), same folder with a `_clean` suffix, a custom folder, or prompt every time. Inspect every removed key side by side in the **Diff Auditor**, reveal outputs in Windows Explorer, or click **Audit result in Forensic Detection** to verify the cleaned output against the original in one click.
- **Guided Mode & Threat Pedagogy:** Hover over risks for plain-language summaries or click any finding for a 3-part breakdown (*What is it?*, *How can it affect you?*, *Recommendation*), toggleable between **Guided Mode** and **Clean Mode**.

## Ghost camouflage

| Capability | What you can do |
| --- | --- |
| **157 device & document presets** | Choose from **54** modern smartphones, cameras, cinema rigs, and drones plus **103** document suites (Microsoft Office, Apple iWork, LibreOffice, and PDF publishing), paired with **58** global metropolises using Gaussian GPS jitter. |
| **Zero tool fingerprinting** | Avoids synthetic tool markers (no zero-filled `MakerNote` stubs), generating plausible family- and time-of-day-matched camera optics, civil timezone offsets, synchronized pixel dimensions, and automatic `Display P3`/desktop DPI cleanup when switching brands. |
| **Time windows & Release Year Guard** | Pick **Recent** (`5–60 days`), **Annual** (`3–18 months`), or **Historical** (`2–10 years`) timestamps—automatically bounded so dates never precede the chosen device's release year. |
| **Anti-Correlation Randomizer** | Assign a unique plausible device or suite, jittered coordinates, and dispersed timestamps to every individual file in a batch across **High Fidelity**, **Classic & Specialized** (`27` vintage/specialized rigs), or **Hybrid** modes. |
| **Custom Mode** | Manually specify camera make, model, software, exact GPS coordinates (latitude, longitude, altitude), EXIF timestamps, and author/artist tags. |

## Forensic detection

Inspect files in a dedicated **100% read-only** workspace—files are never opened for writing, and SHA-256 chain-of-custody hashes are verified before and after analysis.

| Area | What it detects and reports |
| --- | --- |
| **Views & analysis depth** | Switch between **OSINT Summary & Correlation** (consolidated entities, four-pillar profile, and tentative alias hypotheses) and **Forensic Audit (Advanced)** (full finding ledger, timeline, and recovered artifacts). Run in **Balanced** (<50 ms) or **Advanced** mode (adds bundled offline RapidOCR, local QR decoding, and optional ExifTool/C2PA checks). |
| **Explainable dual-axis scoring** | Separates **Exposure** (re-identification entropy bits across 6 dimensions + active-compromise floor for live credentials and hostile vectors) from **Tampering / Integrity** (conservative Bayesian LLR model with exculpatory integrity signals such as valid C2PA signatures, coherent OEM fingerprints, intact PDF IDs, and verified clean files). |
| **Images, PDFs & Office/ODF** | Detects thumbnail-vs-photo mismatches, trailing/aCropalypse data, multi-segment JPEG C2PA JUMBF, ordered ICC profiles, quantization mismatches, ELA maps, PDF incremental revisions and deleted text, orphan xref objects, solid-color fake redactions (black, white, or any color hiding live text), CMS/PKCS#7 X.509 certificates, Office/ODF tracked changes, `people.xml`, MSIP tenants, printer DEVMODE, and hidden sheets/text. |
| **De-obfuscation & regional PII** | Unpacks multi-layer Base64/Base32/hex/ROT13/zlib/gzip/XOR strings, zero-width canary watermarks, homoglyphs, credentials/keys/Luhn cards/IBAN, and checksum-validated **CURP/RFC** (MX), **DNI/NIE** (ES), **RUT** (CL), and **CUIT/CUIL** (AR). |
| **Cleaning audit & Case Mode** | **Compare with original** verifies whether any identifying value survives in parsed metadata or raw bytes/streams of a cleaned copy. **Multi-File Case Mode** correlates folders/batches across hardware serials, document lineage (`w14:docId`, `rsidRoot`, `OriginalDocumentID`), `LivePhotoUUID`/`BurstUUID`, Apple boot sessions (±3 s), GPS proximity (<100 m), and shared identities/infrastructure, with self-contained **HTML**, **Markdown**, and **JSON** exports. |

*A “no findings” result means only that the applied offline checks found nothing—it never claims a file is completely safe. High-false-positive methods requiring external references (such as PRNU attribution or blind statistical LSB steganalysis) are intentionally excluded.*

## Supported formats

| Category | Formats | Capabilities |
| --- | --- | --- |
| **Images** | JPEG, PNG, WebP, TIFF, GIF, SVG, HEIC/HEIF, AVIF | Threat scan, lossless cleaning, Ghost Mode (JPEG, PNG, WebP, TIFF, GIF, SVG), read-only forensic audit |
| **Documents** | PDF, DOCX, XLSX, PPTX, DOCM, XLSM, PPTM, ODT, ODS, ODP, RTF | Threat scan, deep cleaning, Disinfect Only, Ghost Mode, Ghost Render (PDF), read-only forensic audit |
| **Audio & Video** | MP3, MP4/MOV, M4A, WAV, FLAC, Ogg Vorbis/Opus, Matroska/WebM | Threat scan, cleaning, Ghost Mode (MP3, MP4/MOV, M4A, WAV, FLAC, Ogg), read-only forensic audit (streaming seek audit above `128 MiB`) |
| **Read-only audit** | Windows `.lnk`, `.eml`, `.msg`, Camera RAW (`.dng`, `.cr2`, `.cr3`, `.nef`, `.arw`), AVI, RF64 | Read-only forensic inspection only—originals are never modified |

## Advanced protection and settings

- **Preset modes:** Switch between **Standard** (fastest, 100% lossless metadata cleanup and `Zone.Identifier` removal), **Balanced** (recommended default, adding filesystem timestamp neutralization), **Extreme** (enables Anti-pHash and Ghost Render with Anti-MIC & OCR), and **Custom** (configure every option manually).
- **Lossless cleaning & container normalization:** Strips EXIF, XMP, IPTC, comments, and hidden document traces without re-encoding image pixels (preserving JPEG orientation by default), while automatically normalizing Office/ODF ZIP packaging, PDF trailer `/ID`s, and embedded font paths.
- **Perceptual decorrelation (Anti-pHash):** Optional reverse-image-search evasion (**Subtle**, **Balanced**, **Aggressive**) using adaptive perimeter micro-cropping, subpixel Lanczos resampling, and imperceptible dithering to alter 2D-DCT perceptual hashes while keeping photos visually natural.
- **Ghost Render & Anti-MIC (PDF):** Optional blind PDF flattening at 150, 300, or 600 DPI to permanently remove fake redactions, hidden layers, and scripts, neutralize laser printer yellow tracking dots (MIC), and optionally rebuild a searchable text layer offline using bundled RapidOCR models (with automatic GPU/CPU detection).
- **Windows tracks & daily use:** Strips NTFS `Zone.Identifier` Alternate Data Streams and neutralizes file timestamps, supports optional JSON metadata backups, offers per-user Windows Explorer context-menu integration during setup, checks GitHub Releases for updates with in-app SHA-256-verified installer downloads, and includes built-in feedback via GitHub Issues.

---

MetaShieldZ is developed by **NightmareZDev** and is part of **NightmareZProtocol**. If the app helps with your work, you can [support its development on Ko-fi](https://ko-fi.com/nightmarezdev).

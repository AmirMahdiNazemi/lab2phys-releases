<p align="center"><img src="assets/header.svg" alt="LAB2PHYS" width="100%"></p>

<p align="right"><span dir="ltr"><a href="README.md"><strong>English</strong></a> | <a href="README.fa.md">فارسی</a></span></p>

<p align="center"><img src="assets/chip-status.svg" alt="STATUS ACTIVE" height="30"> <img src="assets/chip-platform.svg" alt="PLATFORM ANDROID" height="30"> <img src="assets/chip-release.svg" alt="RELEASE v1.0.1" height="30"></p>

<img src="assets/sec-01-manifest.svg" alt="01 MANIFEST" width="100%">

```text
NAME     ::  LAB2PHYS
MAKER    ::  Aion Technologies
PACKAGE  ::  ir.lab2phys.webpoc
PLATFORM ::  Android 8.0+ (arm64-v8a) آ· Windows 10/11 x64 (desktop)
RELEASE  ::  Android v1.1.0 آ· Desktop v1.1.1 (production-signed)
CHANNEL  ::  Signed releases via the in-app updater
```

LAB2PHYS is an **offline physics laboratory** for Android and Windows desktop: circuit experiments with real calculations, code-to-PDF, a circuit generator, and real LaTeX compilation — all on the phone, no server involved.

This repository carries **releases only**: the APK plus the Ed25519-signed `update-manifest.json` (+ `.sig`) that the in-app updater consumes, and the optional downloadable Tectonic module. No application source code lives here — the source is maintained in a separate private repository. A mirror of this repository is kept at [AmirMahdiNazemi/lab2phys-releases](https://github.com/AmirMahdiNazemi/lab2phys-releases), and the app falls back to it automatically.

**Stable channel.** Releases published here are production-signed stable builds for everyday use; the in-app updater installs them only after signature, size and SHA-256 verification. One-time note: installations signed with the earlier debug test certificate cannot update in place — uninstall once and fresh-install; your PDFs in Download are preserved.

<img src="assets/sec-02-arsenal.svg" alt="02 ARSENAL" width="100%">

- **Circuit experiments.** Equivalent resistance between any two nodes, KVL/KCL loops, capacitors and more — computed genuinely on-device, with comparison against measured lab values.
- **Offline tools.** Code-to-PDF with syntax highlighting, and a circuit generator whose source you can edit in-app; edits persist across restarts.
- **Real TeX.** An optional downloadable **Tectonic module** (26 MB) compiles genuine LaTeX to PDF fully offline after install — English and Persian (xepersian with Vazirmatn) included. Without the module the TeX tool stays honestly disabled; nothing is faked.
- **Honest updates.** The in-app updater verifies the Ed25519-signed manifest, then the exact size and SHA-256 of the download, before anything is installed. The system installer always asks first — nothing updates behind your back.
- **Offline first.** One APK, on-device Python, no account, no server, no uploads.

<table>
<tr>
<td width="33%" valign="top"><img src="assets/card-01.svg" alt="Circuit experiments" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-02.svg" alt="Offline tools" width="100%"></td>
<td width="33%" valign="top"><img src="assets/card-03.svg" alt="Real Tectonic module" width="100%"></td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/shot-01-home.svg" alt="LAB2PHYS home screen on Android" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-02-code.svg" alt="LAB2PHYS editable experiment code screen" width="100%"></td>
<td width="33%" valign="top"><img src="assets/shot-03-tools.svg" alt="LAB2PHYS tools screen with code-to-PDF" width="100%"></td>
</tr>
</table>

<p align="center"><strong>WINDOWS DESKTOP</strong></p>

<table>
<tr>
<td width="33%" valign="top"><img src="assets/desktop-01-home.svg" alt="LAB2PHYS Windows desktop home screen" width="100%"></td>
<td width="33%" valign="top"><img src="assets/desktop-02-board.svg" alt="LAB2PHYS breadboard guide on Windows desktop" width="100%"></td>
<td width="33%" valign="top"><img src="assets/desktop-03-compiler.svg" alt="LAB2PHYS compiler (Studio) on Windows desktop" width="100%"></td>
</tr>
</table>

<img src="assets/stack.svg" alt="Stack" width="100%">

<img src="assets/sec-03-get-it.svg" alt="03 GET IT" width="100%">

**Android 8.0+**

1. Download the APK from [the latest release](releases/latest) (or [v1.0.1](releases/tag/v1.0.1)). The other two assets (`update-manifest.json` + `.sig`) are for the in-app updater — a normal install only needs the APK.
2. Open it on Android 8.0 or newer and follow the standard installer. If Android asks, allow "install unknown apps" for your browser first.
3. Optional: verify the download against the `apk_sha256` recorded in `update-manifest.json`.


**Windows 10/11 (desktop, x64)**

1. Download `LAB2PHYS-Setup-x64.exe` from the [desktop v1.1.1 release](releases/tag/desktop-v1.1.1) (currently published in the personal mirror; the primary channel follows). SHA-256: `101DDE6478E902C8AAB7A84AD22121470C92E2B866B8E7C5DEA3E34D93DEC9DB`
2. Run the installer â€” per-user, no administrator rights needed, and you can choose the install folder. Your data always stays in `%LOCALAPPDATA%\LAB2PHYS\data`, even if you install elsewhere.
3. The desktop build is **unsigned**: Windows SmartScreen may warn ("Windows protected your PC") â€” choose **More info â†’ Run anyway** after verifying the SHA-256 above.
4. Desktop updates are checked against the `desktop-updates` branch of this repository (Ed25519-signed manifest; the app verifies the signature before installing). Tectonic is bundled inside the desktop app, so TeX compiles work fully offline.
Already installed? LAB2PHYS checks these Releases for newer signed builds — from the Home tab, the **Update** card → **Check for updates**. Downloads are size- and SHA-256-verified on-device before install.

**Tectonic module (optional, 26 MB)**

1. In the app: Home tab → **Tectonic** module card → **Download & install**. This is the only step that needs network.
2. The module is the `module-tectonic-v1.0.0` prerelease here plus the signed `module-catalog.json` on this repo's `main` branch. Signature, hash, ABI and version are all verified before extraction; uninstalling it never deletes your PDFs.
3. After install, TeX compilation works completely offline (Tools → **TeX compile (Tectonic)**).

**How the updater trusts this**

- `update-manifest.json` (and `module-catalog.json` for the module) is signed with **Ed25519**. The app embeds only the public key and verifies the signature over the exact file bytes before acting on it. The private key is never published.
- Every asset URL is **HTTPS** and carries an exact `size` and `sha256`; the app re-checks both after download and refuses a mismatch.
- Android additionally requires an update to carry the **same signing certificate** as the installed app, so a release from a different key can never replace your installation.

<img src="assets/sec-04-signal.svg" alt="04 SIGNAL" width="100%">

Questions, bugs or ideas about the app: use the app's support channel. For everything else Aion Technologies builds, visit the [organisation page](https://github.com/AION-Industries).


**Third-party licenses**

LAB2PHYS bundles open-source components under their own licenses (full texts in `THIRD-PARTY-LICENSES.txt` in this repository): Tectonic (MIT), the Vazirmatn font (SIL Open Font License 1.1), and DejaVu Sans Mono (free license). No affiliation or endorsement implied.

<p align="center"><img src="assets/footer.svg" alt="End of transmission" width="100%"></p>

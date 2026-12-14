# Changelog

## [Unreleased]

No additional changes documented.

## [2.0.1] - 2026-12-14

Windows companion fix release. The iPhone and Android apps stay at 2.0.0 and need no
update.

### Added

- Windows tells you once when a new version is available. Click the notification to open
  the update. Nothing is downloaded or installed until you choose to.
- Help for PCs that only use Windows Hello: the password window shows how to set up the
  Microsoft account password if it was never used on this PC. PIN, fingerprint and facial
  recognition keep working as usual.

### Fixed

- The icon next to the clock was almost invisible on a light taskbar. It is now dark on a
  light taskbar and white on a dark one.
- When Windows refuses a password, the real reason is shown, for example that the account
  is locked or disabled, or that the password has expired.
- After renaming the PC, another phone can be paired again. Phones already paired keep
  working.
- A pairing code disappears from the screen once a phone has used it.
- Changing the PC's date or time no longer affects a pairing code: it is valid for five
  minutes.
- xHydra Unlock starts on a new installation when the PC's name contains accents or
  letters from another alphabet.
- **Activity** no longer calls a pairing request that couldn't be verified an expired
  code, and the update window no longer says the installer is unsigned.

On PCs with an ARM processor (such as Snapdragon), Home now says that phone unlock may
not work: it isn't built for or tested on ARM yet.

## [2.0.0] - 2026-12-07

Windows companion update, released with xHydra Unlock 2.0.0 for iPhone and Android.

### Added

- **Apps and routines.** The new **Automation** page lists the apps, games, documents
  and websites your phones may start on this PC, and routines built from apps and waits
  (or from the **Gaming Mode** and **Work Mode** templates). A routine can wake the PC
  and unlock it first, also at the sign-in screen after a restart or a full shutdown.
  Remote automation stays off until you turn it on. Apps open as you, in your normal
  session, never as administrator. Every run is approved on the phone (Face ID,
  fingerprint or screen lock) and checked by the PC. Routines need a Premium or
  Business plan in the phone app.
- **Phones** page: permissions per phone for PC controls, apps and routines; replacing
  a phone can carry its permissions over.
- **What's new** after an update, **How it works** in Settings, and optional signed
  **announcements** from xhydra.fr (checked once a day, nothing about you or this PC is
  sent; a switch in Settings turns them off).

### Changed

- **Phone security update.** The saved Windows password is now also protected by each
  paired phone's own hardware key (Secure Enclave on iPhone, Android Keystore). It
  still never leaves the PC. Unlock or use a PC control once from each phone with the
  2.0 app within 90 days; the Phones page shows each phone's status and the date.
  Phones that miss it need to pair again.
- **Activity** explains every request, including routines, and "Too many failed
  attempts in a row": 10 failures pause a phone for 2 minutes, then longer; any success
  clears it.
- New layout across the app.

Older phone apps keep unlocking until the 90-day date; apps, routines and the phone
security update need xHydra Unlock 2.0.0 for iPhone or Android. Installed 1.x copies
offer this update from **Settings › Software update**, and keep their pairings,
settings and saved sign-in.

## [1.3.1] - 2026-11-30

Windows companion update.

### Fixed

- A phone unlock now signs you in at the Windows sign-in screen after a restart or a
  full shutdown, when nobody is signed in yet. It signs in the account saved in xHydra
  Unlock. 1.3.0 and earlier refused it ("Not accepted") until the PIN or password was
  typed once. It also works at the "switch user" screen.

Unlocking a locked PC is unchanged, and a request is still refused while someone is
using the PC. Every sign-in still needs a fresh one-time approval from a paired phone
with Face ID, fingerprint or the phone's screen lock, on a trusted network; Windows
checks the password itself. This Windows release does not include Android or iOS
changes.

## [1.3.0] - 2026-11-15

Windows companion update.

### Added

- **Activity** page (Ctrl+4): every unlock, PC control and pairing attempt from your
  phones, with the phone's name. A refused request shows the reason in plain words, for
  example that the PC wasn't locked, that Windows marks the network as Public, that the
  phone isn't allowed to restart this PC, or that the approval arrived after the PC's
  15-second window.
- When a setting is the cause, the entry links to it: Network, Phones, Home or Windows
  sign-in.
- **Copy** puts the recent activity on the clipboard, with phone names instead of
  internal IDs, to share when asking for help.
- Windows sign-in setup names the exact password for your account: your Microsoft
  account password (with its email, including a local account linked to a Microsoft
  account), your work or school password, your domain password, or your Windows
  password, with a link to reset that password.

### Changed

- Entering something that looks like a Windows Hello PIN (only digits) asks for
  confirmation before it is checked, because every wrong try counts toward Windows
  locking the account; a rejection explains that a PIN can't be used and which password
  to enter.

- Repeated identical attempts are grouped into one line with a count. The page covers
  the last 14 days, up to 100 entries.
- Refused PC controls are now recorded with the phone that asked, and each accepted
  control is recorded once.

Phones are still told only that a request wasn't accepted; the detailed reason stays on
the PC. This Windows release does not include Android or iOS changes.

## [1.2.1] - 2026-10-31

Windows companion update for the Microsoft Store.

### Changed

- Every program file in the installer is signed, including the third-party QR code
  library, as the Microsoft Store requires.
- The publisher in **Settings › Apps** shows **xHydra**, with links to the website and
  help.

No functional changes.

## [1.2.0] - 2026-10-16

Windows companion update.

### Added

- The MSI and the Windows programs it installs (service, sign-in tile, app) are now
  **Authenticode-signed** by Taha Laachari (Certum certificate), with an RFC 3161
  timestamp.
- Home shows network problems above the status cards: a Public network, a Public VPN
  adapter, or private VPN access turned on with no trusted network. **Make private…** is
  offered once, in the warning.
- An optional, advisory "likely company-managed" hint for the phone apps (Active Directory
  or Microsoft Entra join, Domain network, managed policy). It contains no domain, tenant,
  company or user identifiers.

### Changed

- One **Allow access over private VPN** setting replaces the separate VPN permissions for
  unlock and PC controls. Existing settings carry over without turning off an access that
  was on, and settings managed by your organization are respected.
- Private VPN access recognises the private address ranges used by common VPNs, including
  Tailscale (100.64.0.0/10). Public addresses and Public Windows networks stay blocked.
- The installer no longer forces a restart. The app starts right after installation, and
  starting it again shows the running window instead of a second tray icon.

### Fixed

- **Sleep** now works on Modern Standby PCs.
- Paired phones learn the PC's addresses while on the local network, so they can find it
  over a private VPN later.

This Windows release does not include Android or iOS changes.

### Distribution

- Windows MSI: `xHydraUnlock-1.2.0.msi` (58,310,656 bytes).
- SHA-256:
  `58AE30E6FE170ABB1B5C2F23D91CC255FEE2EF090D231B9AB78A7B0C4B6D8901`.
- Signed: `CN=Taha Laachari`, issued by Certum Code Signing 2021 CA.

## [1.1.1] - 2026-10-04

Windows companion fixes and pairing improvements:

- Fixed Windows pairing persistence consistency: a failed persistence write no longer changes the live trusted-device state.
- Made pairing QR nonce consumption atomic, preventing concurrent reuse of one pairing nonce.
- Added “Don't have the mobile app? Get xHydra Unlock” to the Windows pairing UI, linking to [xHydra Unlock](https://xhydra.fr/products/xhydra-unlock).
- Bumped the Windows version to 1.1.1.

This Windows release does not include Android or iOS changes.

### Distribution

- Windows MSI: `xHydraUnlock-1.1.1.msi`.
- SHA-256:
  `9F21EF037BCB6FEE7B4532F71B8A130F297BDAED5CCDF8661808A810E7FAA953`.
- The installer is still not signed with a publicly trusted Authenticode certificate.
  SHA-256 verifies integrity only; it is not publisher authentication.

## [1.1.0] - 2026-10-01

Major Windows companion and mobile-experience update.

### Added

- Phone controls for **Lock, Sleep, Restart, and Shut down**.
- Wake-on-LAN support.
- Redesigned Windows companion interface.
- Improved pairing and paired-PC management.
- OS device-authentication fallback when biometrics are unavailable.
- Separate VPN permissions for unlock and PC controls.
- Help, feedback, share, and review entry points in the mobile apps.

### Security and reliability

- Hardened Windows service / Credential Provider IPC boundaries.
- Added stronger local service/client identity checks.
- Tightened Windows session targeting before credential delivery.
- Hardened local application-data directory handling.
- Added challenge/resource bounds and connection limits.
- Added slow-client protections.
- Bounded audit-log growth.
- Reduced unauthenticated exposure of Wake-on-LAN metadata.
- Sanitized security-relevant logging.
- Updated TLS dependencies and release-pipeline checks.

### Distribution

- Published Windows MSI: `xHydraUnlock-1.1.0.msi`.
- SHA-256:
  `8A0CE4752466B618D9F49005163157B3ECD6D81D10FC9066ADEE265067BDC886`.
- The Windows installer is currently not signed with a publicly trusted Authenticode
  certificate; Windows SmartScreen may show an Unknown publisher warning.

## [1.0.0] - 2026-07-16

Initial public Windows companion release.

The package was refreshed before the mobile-store rollout with:

- final Windows dashboard and uninstall discoverability polish;
- an explicit **Allow unlock over VPN** setting, disabled by default;
- service-enforced RFC1918/IPv6 ULA source restrictions;
- dedicated Private/Domain Windows Firewall rules that exist only while VPN unlock is
  enabled; and
- backward-compatible VPN capability reporting for the iPhone and Android apps.

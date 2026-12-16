# MYs GRANDEE: official downloads

Shop management for **MYs GRANDEE, Fabrics & Stitching**, Bhikhi Sharif, near Aki Mor. Phone and WhatsApp: 0348 6176044.

**Version 1.0.0 (build 8), 16 December 2026.** You need an account from the shop owner to sign in.

| Platform | Download | Size |
|---|---|---|
| **Windows 10/11 (64-bit)** | **[Download for Windows](https://github.com/granddee472-glitch/mys-grandee-downloads/raw/main/MYs-GRANDEE-Windows-Setup-1.0.0-build8.exe)** | 22 MB |
| **Android 7.0 or newer** | **[Download for Android](https://github.com/granddee472-glitch/mys-grandee-downloads/raw/main/MYs-GRANDEE-Android-1.0.0-build8.apk)** | 92 MB |

## What is new in build 8

- **Your limits without the internet** has its own line in Settings (owner). Find a setting now also finds it by limit, had, discount or riayat.

## What came in build 7

- **Signed out everywhere, at once.** When a password is changed or an account is signed out elsewhere, every other device that is online now goes to the sign-in page with its next background sync. Before, it waited for the next tap. Records waiting to upload stay on the device.

## What came in build 6

- **Forgot password? by email.** Enter your email, type the 6-digit code, choose a new password. Set it up once in Settings, My Account, Recovery email. Codes are sent by the shop's own Gmail.
- Illustrated training in Roman Urdu: quick start, a 26-lesson course, every setting and button, and a daily checklist.

## What came in builds 4 and 5

- **You stay signed in.** WhatsApp, a call, the Home button or closing the app no longer signs you out. The app asks for your PIN or password after 4 hours without use (3 hours can be chosen: Settings, Stay signed in).
- **Tailor commission on one page:** Settings, Tailor commission. A usual rate for each suit, a rate for a garment, and each tailor's own rate.
- **New measurements appear on the customer's form.** When you add a measurement, the app asks which garments need it.
- **Payments and corrections** on every order (owner): correct a wrong amount or method, a payment that never arrived, or bad notes.
- **Counter:** loose cloth can be sold even when some of it is on a roll. The quantity box starts fresh for every customer. Orders can be found without typing "GD-".
- **Cutting sheets** show the garment and how many pieces to make.
- **Windows:** clicking the icon again brings the open app forward. It no longer opens a second copy.
- **Find a setting** in Settings, also in Roman Urdu: darzi, naap, tankhwah, raseed.
- The shop server makes an encrypted backup every night by itself and keeps a copy in the owner's Google Drive.

## User manuals (Roman Urdu)

**Start here:** [Quick Start](manuals/0-START-HERE-Quick-Start.pdf) · [Training course, 26 lessons](manuals/5-Training-Course-26-Sabaq.pdf)

[Owner](manuals/1-MYs-GRANDEE-Malik-Owner-Manual.pdf) · [Cashier](manuals/2-MYs-GRANDEE-Cashier-Manual.pdf) · [Tailor and workshop](manuals/3-MYs-GRANDEE-Darzi-Workshop-Manual.pdf) · [Every setting and button](manuals/6-Har-Setting-aur-Button.pdf) · [Daily checklist and problems](manuals/7-Rozana-Checklist-aur-Hal.pdf)

## Check the file (recommended)

| File | SHA-256 |
|---|---|
| `MYs-GRANDEE-Windows-Setup-1.0.0-build8.exe` | `95a401afd8dcb9fa40f45a747487a35f17e17ebff8bb01117e97518ce40387fa` |
| `MYs-GRANDEE-Android-1.0.0-build8.apk` | `1bdba0803122446087ea01a75a8c4cd0edc4ab3aab59f8fbb13849fb3dfc0200` |

On Windows, open PowerShell in the download folder and run `Get-FileHash .\MYs-GRANDEE-Windows-Setup-1.0.0-build8.exe`. The result must be the same as above.

## Install or update on Windows

1. Close MYs GRANDEE if it is open. Download the Windows file and open it.
2. **The installer is not code-signed.** Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**, but only if the SHA-256 is the same as above.
3. Open **MYs GRANDEE**. After an update your data on this computer is still there.

## Install or update on Android

1. Download the Android file on the phone and open it. If Android asks, allow your browser to install apps.
2. To update, install it **over** the old app. **Do not uninstall first:** records that are waiting to upload are only on that phone.

## What to know

- These apps are **not** in Google Play or the Microsoft Store.
- **Not tested with real hardware:** USB barcode scanners, label printers, Bluetooth and network printers, the cash drawer, the phone's camera scanner.
- The encrypted nightly backup is kept on the shop server and in the owner's private Google Drive. It runs even when the shop computer is off.
- The owner sets up each device once (Sync, Set up this device) before it can work without internet.
- Customer credit (Udhaar Khata) is not part of the app.

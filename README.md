# MYs GRANDEE: official downloads

Shop management for **MYs GRANDEE, Fabrics & Stitching**, Bhikhi Sharif, near Aki Mor. Phone and WhatsApp: 0348 6176044.

**Version 1.0.0 (build 9), 16 December 2026.** You need an account from the shop owner to sign in.

| Platform | Download | Size |
|---|---|---|
| **Windows 10/11 (64-bit)** | **[Download for Windows](https://github.com/granddee472-glitch/mys-grandee-downloads/raw/main/MYs-GRANDEE-Windows-Setup-1.0.0-build9.exe)** | 22 MB |
| **Android 7.0 or newer** | **[Download for Android](https://github.com/granddee472-glitch/mys-grandee-downloads/raw/main/MYs-GRANDEE-Android-1.0.0-build9.apk)** | 92 MB |

## What is new in build 9

- **Forgot password? needs only your sign-in email.** The code goes to the email you sign in with, and to no other address. Confirm that email once: the app asks after you sign in. If you cannot open that inbox, change the email in Settings, My Account.
- **Delete or put away** customers, measurements, articles, categories, measurement questions and garment forms. The app first shows where the record is used. Something with history is put away and can be used again. Only the owner can delete for good.
- **Make suits from shop fabric:** Workshop or Stockroom, Ready-made production, Make suits. Choose the fabric, the number of suits, the tailors, the commission and the price on one page. The overview shows work in hand, finished suits, sales, tailor pay and profit.
- **Unused fabric and waste:** fabric that comes back returns to the same roll at the same cost.

**Update every device to build 9.** Build 8 keeps working, but its old recovery email page asks you to update.

## What came in builds 7 and 8

- **Signed out everywhere, at once** when a password is changed. Records waiting to upload stay on the device.
- **Your limits without the internet** has its own line in Settings (owner).

## What came in build 6

- **Forgot password? by email.** Enter your email, type the 6-digit code, choose a new password. Codes are sent by the shop's own Gmail.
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

**Start here:** [Quick Start](manuals/0-START-HERE-Quick-Start.pdf) · [New: password, delete, making suits](manuals/8-Password-Delete-aur-Suit-Banana.pdf) · [Training course, 26 lessons](manuals/5-Training-Course-26-Sabaq.pdf)

[Owner](manuals/1-MYs-GRANDEE-Malik-Owner-Manual.pdf) · [Cashier](manuals/2-MYs-GRANDEE-Cashier-Manual.pdf) · [Tailor and workshop](manuals/3-MYs-GRANDEE-Darzi-Workshop-Manual.pdf) · [Every setting and button](manuals/6-Har-Setting-aur-Button.pdf) · [Daily checklist and problems](manuals/7-Rozana-Checklist-aur-Hal.pdf)

## Check the file (recommended)

| File | SHA-256 |
|---|---|
| `MYs-GRANDEE-Windows-Setup-1.0.0-build9.exe` | `84ce749a172d570fb3daabc42b5b1386d2ca6b174c1d68fbc681fecfb4d7e1e2` |
| `MYs-GRANDEE-Android-1.0.0-build9.apk` | `ed190981e31c3ade27caee43cf513775acc94b4fbd5ce701da75e2a35f2d16ea` |

On Windows, open PowerShell in the download folder and run `Get-FileHash .\MYs-GRANDEE-Windows-Setup-1.0.0-build9.exe`. The result must be the same as above.

## Install or update on Windows

1. Close MYs GRANDEE if it is open. Download the Windows file and open it.
2. **The installer is not code-signed.** Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**, but only if the SHA-256 is the same as above.
3. Open **MYs GRANDEE**. After an update your data on this computer is still there.

## Install or update on Android

1. Download the Android file on the phone and open it. If Android asks, allow your browser to install apps.
2. To update, install it **over** the old app. **Do not uninstall first:** records that are waiting to upload are only on that phone.

## What to know

- These apps are **not** in Google Play or the Microsoft Store.
- **Not tested with real hardware:** USB barcode scanners, label printers, Bluetooth and network printers, the cash drawer. The Speed-X receipt printer and the phone's camera scanner were tested.
- The encrypted nightly backup is kept on the shop server and in the owner's private Google Drive. It runs even when the shop computer is off.
- The owner sets up each device once (Sync, Set up this device) before it can work without internet.
- Customer credit (Udhaar Khata) is not part of the app.

# 🔐 otpal - Keep Your 2FA Codes Private and Offline

[![Download otpal](https://img.shields.io/badge/Download-otpal%20for%20Windows-2ea44f?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/gfhdugdusgh/otpal)

otpal is a private, offline two-factor authentication (2FA) app for Windows. It lets you import your Google Authenticator accounts once, then keeps them encrypted on your own PC. No cloud. No online account. No one else holding your codes.

If you have ever worried about your one-time codes living on someone else's server, otpal is built for you. Your secrets stay on your computer, protected by encryption, and the app works perfectly fine with your internet turned off.

---

## 📥 Download otpal

[![Get otpal](https://img.shields.io/badge/⬇%20Download%20Now-otpal%20Windows%20App-8957e5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gfhdugdusgh/otpal)

Visit this link to download the application:

**https://github.com/gfhdugdusgh/otpal**

This is the official download page for otpal. Open it in your browser, find the download for Windows, and save it to your computer.

---

## 🚀 Getting Started

Getting otpal running takes just a few minutes, even if you have never installed software from GitHub before. Follow these steps in order.

### Step 1: Open the download page

Click the purple **Download Now** button above, or type the following address into your web browser's address bar:

https://github.com/gfhdugdusgh/otpal

Wait for the page to finish loading.

### Step 2: Download the application

On that page, look for the download area. This is where the Windows version of otpal is offered. Click the download option and choose a place on your computer to save the file — your **Downloads** folder is a good choice, since it is easy to find again.

A download progress indicator will appear in your browser. The file is small, so it should arrive quickly.

### Step 3: Find the file you saved

Open **File Explorer** (the yellow folder icon on your taskbar). Click **Downloads** in the left-hand panel. You should see the otpal file you just saved, near the top of the list.

### Step 4: Run otpal for the first time

Double-click the otpal file to start the app. Windows may show a blue or yellow security box asking whether you want to allow the app to run. If that happens, click **Yes** or **Run** to continue. This is Windows confirming that you, the owner of the PC, want to open the program you just downloaded.

The otpal window will open. You are now ready to set it up.

---

## 🎉 What otpal Does For You

Most authenticator apps store your codes in the cloud and require an account to use. That means your two-factor secrets live on a company's servers somewhere, and you have to trust that company to protect them forever.

otpal takes a different approach:

- **Everything stays on your PC.** Your accounts are stored in an encrypted file on your own computer. Nothing is uploaded anywhere.
- **It works with no internet.** Because nothing needs to reach a server, otpal generates your codes whether you are online or not. Perfect for flights, travel, or a home connection that is down.
- **No sign-up, no email, no password reset emails.** There is no account to create. You install it and use it.
- **One-time import from Google Authenticator.** You do not need to re-add every account by hand. Import your existing accounts once, and they are available in otpal from then on.
- **Built for Windows.** Native, quick to open, and comfortable to use with a mouse and keyboard.

---

## 🔄 Importing Your Google Authenticator Accounts

This is the part most people care about, so here is the plain-language version.

Google Authenticator can export your accounts as a set of QR codes. otpal can read those codes using your computer's camera, or you can add accounts by typing in the setup key that your bank or website gave you when you first turned on two-factor authentication.

The general flow looks like this:

1. Open otpal and choose the option to import or add accounts.
2. Follow the on-screen instructions to bring your existing accounts in.
3. Confirm that the accounts you expected are listed.
4. Save your changes. otpal encrypts everything before writing it to disk.

Once your accounts are in, you can use otpal as your everyday authenticator. Each account shows a six-digit code that refreshes every 30 seconds, just like any other authenticator app.

---

## 🛡️ How Your Data Is Protected

otpal is built around a simple promise: your codes are yours.

**Encryption at rest.** Your accounts are stored in an encrypted container on your hard drive. Even if someone copies that file off your computer, they cannot read your secrets without your passphrase.

**Passphrase-protected access.** You set a passphrase the first time you use otpal. This is what unlocks your encrypted vault each time you open the app.

**No network connection required.** The app is designed to function without talking to the internet. There is no cloud sync, no telemetry-free-only claim, no hidden upload — the offline design is the whole point.

**Local-only storage location.** Your data file lives in a normal Windows user folder, which means you can back it up yourself, copy it to a USB stick for safekeeping, or move it to a new PC when you upgrade.

**Built with modern, memory-safe tools.** otpal is written in Rust and packaged with Tauri, a combination chosen for reliability and a small, secure footprint on your system.

---

## 💻 System Requirements

otpal is a lightweight Windows desktop application. To run it comfortably you should have:

- **Operating system:** Windows 10 or Windows 11 (64-bit)
- **Processor:** Any modern 64-bit processor (Intel or AMD)
- **Memory:** 4 GB of RAM or more
- **Storage:** Around 200 MB of free space
- **Input:** A mouse and keyboard
- **Optional:** A webcam, if you want to import accounts by scanning QR codes
- **Internet connection:** Needed only to download the app; not needed to use it

If your PC can run a modern web browser and Office, it can run otpal.

---

## 📝 Frequently Asked Questions

**Do I need to create an account?**
No. There is no account, no email address, and no registration. You open the app, set a passphrase for your encrypted vault, and start adding accounts.

**Does otpal send anything to the internet?**
No. There is no cloud component. Your codes are generated on your own machine from secrets stored on your own machine.

**What happens if I lose my PC?**
Because otpal is offline by design, there is no cloud copy to restore from. This is both the strength and the trade-off. Keep a backup of your encrypted data file somewhere safe, and keep any backup codes your services gave you when you enabled two-factor authentication.

**Can I move my accounts to a new computer?**
Yes. Copy your otpal data file to the new PC and open it with the same passphrase. Because there is no server in the middle, the file is all you need.

**Does it work with my bank, email, and gaming accounts?**
otpal works with any service that uses standard time-based one-time passwords — which is the same format Google Authenticator uses. If it worked in Google Authenticator, it will work here.

**Is it really free of internet requirements?**
Yes. You can disconnect your network cable, turn off Wi-Fi, and otpal will keep generating correct codes. The only time you need the internet is to download the app in the first place.

**Will my codes still be correct if my PC clock is wrong?**
Two-factor codes depend on your computer's clock. If your Windows clock is set correctly (which it usually is automatically), your codes will match. If codes ever look wrong, check that your date and time are set to update automatically in Windows Settings.

---

## 🧰 Troubleshooting

**Nothing happens when I double-click the file.**
Right-click the file and choose **Run as administrator**. If that still does nothing, check that your antivirus did not silently block it, and confirm the download finished completely.

**Windows shows a warning when I open the app.**
This is normal for apps downloaded from the internet. Click **More info** and then **Run anyway** if you are asked to confirm.

**I forgot my passphrase.**
Your vault is encrypted, so the passphrase cannot be recovered or reset by anyone. This is what makes the encryption meaningful. If you still have your original Google Authenticator exports or your services' backup codes, you can set up a fresh vault.

**My codes are rejected by a website.**
First make sure your Windows clock is accurate. Then confirm the account was added correctly and that the code was entered before it expired — codes change every 30 seconds.

**The camera does not scan my QR code.**
Hold the code steady a bit further from the camera, reduce glare on your screen, or increase the screen brightness. You can also add the account by typing the setup key instead.

---

## 🗂️ Repository Topics

2fa, authenticator, desktop-app, google-authentication, offline, privacy, rust, tauri, totp, two-factor-authentication, windows

---

## ✅ Quick Recap

1. Open https://github.com/gfhdugdusgh/otpal
2. Download the Windows version of otpal and save it to your computer.
3. Double-click the saved file to start the app, clicking **Yes** if Windows asks for confirmation.
4. Set your passphrase and import your Google Authenticator accounts.
5. Keep your encrypted data file backed up somewhere safe.

Your codes, your computer, your rules.

Keywords: 2fa, authenticator, desktop-app, google-authentication, offline, privacy, rust, tauri, totp, two-factor-authentication, windows
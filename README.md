# DROPLY

Browser-based direct and bulk peer-to-peer file sharing app built with HTML, CSS, JavaScript, and PeerJS (WebRTC).

https://droply-file-share.onrender.com/

## Why Use Droply
- **Free to Use:** No paid tiers or subscription walls to create rooms or transfer files.
- **Easy & User-Friendly:** Clean step-by-step screens, simple 5-character room codes, clear labels, and instant buttons without complex setup.
- **No Permanent Cloud Gallery:** Streams files directly between connected peers over WebRTC / PeerJS during the session instead of keeping a permanent public media gallery.
- **Practical & Reliable Controls:** One-by-one file queue with live progress and ETA, hold/skip options, bulk sharing for up to 10 users, automatic direct saving for files over 1 GB, and easy report/info screens.

## Works On
- Modern web browsers on mobile and desktop (Chrome, Edge, Firefox, Safari) with WebRTC support.
- Static hosting like GitHub Pages, Render, or Cloudflare Pages.

## How To Use
1. **Enter Name & Mode:** Type your name and pick **Share File**, **Receive File**, **Send File (Bulk)**, or **Receive File (Bulk)**.
2. **Select Files (Senders):** Choose up to 10 files (add more with **Select More Files** or remove with `✕`), tap **Confirm**, and share the generated 5-character code.
3. **Join Room (Receivers):** Enter the 5-character room code and stay on the screen while files transfer one by one.
4. **Bulk Room Control:** Once at least 1 user joins a bulk room, tap **Confirm to Share** at the top to start (up to 10 users), and tap any user to **Hold / Resume** or **Remove**.
5. **During Transfer:** Use **Hold (`❚❚`)** or **Skip / Cancel (`✕`)** if needed, keep a stable network and close background apps for heavy files, and do not turn off the phone or close the app.

## Features
- **One-by-One Queue:** Sends up to 10 files sequentially with live progress, ETA, tick marks (`✓`), and status labels.
- **Single & Bulk Rooms:** 1-receiver locked room (max 10 files) or bulk room for up to 10 receivers.
- **1 GB+ Auto-Save:** Files over 1 GB automatically save straight to Downloads with a notice to keep a stable network and close background apps.
- **Review / Save All:** For smaller files, toggle **Don't receive file directly** to review and save one by one or via **Save All**.
- **Info & Error Report:** Includes **How To Use**, **Privacy Policy**, **Contact Us**, light/dark theme toggle, and a **Send Report to Admin** prompt on system failures.

## Author
Copyright reserved by **Riyanshu Sinh** (2026-27) — `riyanshusinh@gmail.com` | [Instagram](https://www.instagram.com/riyanshu_1233/)

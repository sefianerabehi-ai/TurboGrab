# TurboGrab & TurboGrab Browser Integration

**TurboGrab** is a fast, lightweight, multi-threaded desktop download manager and web video grabber for Windows, paired with **TurboGrab Browser Integration** for seamless download interception and media capture directly from your browser.

---

## Key Features

- **Multi-Threaded Downloads:** Accelerates direct file downloads with pause/resume support and automatic filename/size detection.
- **Seamless Browser Integration:** Automatically intercepts supported file downloads and forwards download URLs along with active session cookies and `Referer` headers to prevent HTTP 403 errors.
- **One-Click Video & Stream Grabber:** Adds a floating download button on supported video pages (such as YouTube) and context-menu actions to send links straight to TurboGrab's quality selector.
- **Strictly Local & Private:** Communicates exclusively over your local loopback interface (`http://127.0.0.1:48200`). Zero external tracking, zero ads, and no third-party servers.
- **Multilingual Windows Installer:** Easy setup on Windows with automatic browser extension bridge configuration.

---

## Architecture & How It Works

```text
[Browser Extension (Firefox / Edge / Chrome)]
        │
        │  Local HTTP POST (127.0.0.1:48200)
        ▼
[TurboGrab Desktop App (Windows)]
        │
        ▼
[Multi-Threaded File & Video Downloader]

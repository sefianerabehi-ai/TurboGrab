# Privacy Policy for TurboGrab Browser Integration

**Last Updated:** December 2026

## 1. Overview
**TurboGrab Browser Integration** ("the Extension") is a local companion extension designed exclusively to connect your web browser with the **TurboGrab** desktop download manager running on your own Windows computer. Your privacy is fundamental to our design: **we do not collect, store, transmit, sell, or share any personal data or browsing history with external servers.**

## 2. How Data Is Handled (Strictly Local Communication)
All communication performed by the Extension occurs strictly locally on your machine via the loopback address (`http://127.0.0.1:48200` / `http://localhost:48200`).
- **No Cloud or Third-Party Servers:** The Extension never connects to any remote API, analytics service, advertising network, or third-party server.
- **No Persistent Tracking:** The Extension does not log or store your browsing history.

## 3. Explanation of Browser Permissions
To function properly as a download bridge, the Extension requests the following permissions, used solely for local handover to the TurboGrab desktop app:
- **`downloads` & `webRequest`:** Used to detect supported file downloads and forward the direct download URL to TurboGrab locally.
- **`cookies` & `<all_urls>`:** Used exclusively when initiating a download to read the active session cookies and `Referer` header for that specific download URL and pass them locally to `127.0.0.1:48200`, preventing HTTP 403 authentication errors on protected files (such as documents or direct media links).
- **`tabs` & `activeTab`:** Used to retrieve the current page URL/title when you click the floating video download button or use the toolbar popup.
- **`contextMenus`:** Used to add right-click menu options (e.g., "Download with TurboGrab").
- **`storage`:** Used locally via `browser.storage` / `chrome.storage` to save your extension preferences (such as enabling/disabling download interception or the floating video button).

## 4. Third-Party Websites
When you use the Extension on websites (such as video platforms or file hosts), those websites remain subject to their own respective privacy policies. The Extension only reads the page or media URL locally upon your interaction.

## 5. Changes to This Policy
If future updates introduce new features that affect data handling, this Privacy Policy will be updated accordingly in our official repository.

## 6. Contact
If you have any questions regarding this Privacy Policy or the Extension's security, you can contact the developer at:
- **Email:** rabehisefiane@gmail.com

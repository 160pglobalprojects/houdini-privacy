# Privacy Policy for Houdini

**Effective Date:** November 26, 2026
**Contact:** 160PGlobalProjects@gmail.com

Houdini is a 100% local, offline Chrome extension designed to organize open browser tabs without collecting, transmitting, or tracking user data.

## 1. Data Collection and Transmission
Houdini collects **zero** personal data and makes **zero** network requests. No browsing history, tab URLs, page titles, analytics, telemetry, crash reports, or identifiers ever leave your computer or are sent to any developer or third-party server.

## 2. How Tab Data Is Handled
- When you click Houdini to organize tabs, the extension reads only the URLs, titles, pinned states, and group IDs of open Chrome tabs on your current device strictly in ephemeral local memory.
- Houdini does **not** inject content scripts into webpages and cannot read page content, form inputs, passwords, or cookies.
- Houdini does **not** request access to browsing history, bookmarks, or synced tabs from other devices.
- All temporary tab arrays and grouping plans are explicitly cleared from memory immediately after Chrome Tab Groups are created.

## 3. Local Storage on Your Device
Houdini uses Chrome's local-only storage (`chrome.storage.local`, never synced) strictly for:
1. Two boolean preferences: whether to consolidate all windows (`organizeAllWindows`) and whether to learn from your manual tab-group edits (`learnFromManualGroups`).
2. **Optional Privacy-Hardened Learning:** When `learnFromManualGroups` is enabled and you manually drag a non-incognito tab into a named Chrome Tab Group, Houdini stores only a **salted one-way SHA-256 cryptographic hash** of the bare domain mapped to your chosen group title and color. No readable domain names, full URLs, page titles, visit counts, or timestamps are stored. Incognito tabs are never learned.
3. You can disable learning at any time or click **Clear All Learned Rules** in Houdini's Options page to permanently delete all stored hashes and the random local salt.

## 4. Third-Party Services
Houdini uses no third-party SDKs, no remote scripts, no analytics providers, and no external APIs.

## 5. Contact
If you have questions about this privacy policy, contact **160PGlobalProjects@gmail.com**.

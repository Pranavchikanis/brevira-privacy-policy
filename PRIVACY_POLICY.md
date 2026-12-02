# Privacy Policy for Brevira — Article Summarizer

**Effective Date:** December 2, 2026  
**Document Status:** Release Policy for Chrome Web Store Version 0.1.3  
**Extension Version:** 0.1.3  
**Contact:** support@brevira.app  
**Hosting URL:** https://pranavchikanis.github.io/brevira-privacy-policy/  
**Repository:** https://github.com/Pranavchikanis/brevira-privacy-policy  

---

> [!NOTE]  
> **Summary for Readers:** Brevira is an on-device reading assistant. When you choose to summarize or simplify web text, the extension extracts the text and processes it entirely on your computer using either Chrome's built-in artificial intelligence (Gemini Nano) or Brevira's automatic local extractive fallback (TF-IDF). Brevira does not transmit your articles, highlighted passages, summaries, URLs, or browsing history to external servers, third-party AI clouds, or analytics providers. On initial install and uninstall, Brevira opens static, parameter-free pages on `https://www.brevira.app/welcome` and `https://www.brevira.app/goodbye` without sending any extension data, install IDs, or tracking tokens. When you intentionally use optional external actions (such as sharing the extension link, sending feedback via email, submitting the optional exit survey on `/goodbye`, or joining our community Discord), those actions are initiated solely by you and remain completely separate from the zero-data extension.

---

## 1. Scope and Purpose

This Privacy Policy explains how the **Brevira — Article Summarizer** browser extension ("Brevira", "the extension", "we", "us") handles information when you install and use the extension.

Brevira is designed to help you read and digest long-form web articles (such as news reports, essays, blog posts, and research papers) by generating structured key-point summaries within the browser's native Side Panel and providing in-place text simplification for highlighted paragraphs.

This policy applies strictly to the Brevira browser extension. It does not apply to third-party websites you visit, nor does it govern underlying browser operations (Chrome, Brave, or Edge) or independent third-party platforms (such as your email provider or Discord). Optional feedback you voluntarily submit on `https://www.brevira.app/goodbye` or send via email is initiated by you outside the extension's zero-data processing boundary.

---

## 2. Information Accessed and Processed

Brevira only accesses webpage content when you explicitly initiate an action (by clicking the Brevira toolbar icon, clicking the "Summarize Article" button in the side panel, or highlighting text and triggering the Brevira Simplify floating popup).

When invoked, the extension accesses and processes the following information locally from the active browser tab:

- **Article Content & Highlighted Selections:** Either the primary narrative text of the webpage (isolated from peripheral website elements such as advertisements, navigation menus, sidebars, and comments) or the specific paragraph you highlight when using Floating Context Simplifier.
- **Article Metadata:**
  - The document or article title.
  - The author byline (if provided in the webpage markup).
  - The article excerpt or description (if provided).
  - The webpage URL and domain name (used strictly locally to associate summaries with the corresponding tab, display the source website, or label summaries you choose to save to your local Vault).
- **Processing Metrics:** Operational diagnostics calculated locally in your browser, including character count, substantive heading count, section sampling mode, time-to-first-token, session creation duration, inference duration, and total processing duration. These metrics exist only in volatile memory and developer console output.
- **Voluntarily Submitted Information:** If you choose to contact the developer via email (`support@brevira.app`) or voluntarily submit the optional exit survey on `https://www.brevira.app/goodbye` after uninstalling, you transmit only the feedback fields and optional reply email you explicitly type and submit.

Brevira does **not** access your browsing history, bookmarks, passwords, form entries, cookies, personal account details, or content from tabs where you have not clicked the Brevira icon or invoked simplification.

---

## 3. How Information Is Used

The information accessed by Brevira is used strictly to provide the core functionality you request:

1. **Extraction:** Determining whether a readable article exists on the active page and filtering out boilerplate elements.
2. **Context Adaptation:** Selecting an appropriate summary depth (short, medium, or long) based on the article's length and structural complexity.
3. **On-Device Summarization & Simplification:** Processing extracted text or highlighted passages locally using either Chrome's built-in on-device AI model (Gemini Nano) or, when built-in AI is unavailable or skipped, Brevira's automatic local extractive fallback (TF-IDF) to generate concise bulleted key points or plain summaries.
4. **Display, Navigation & Local Vault:** Presenting the structured summary, article metadata, and source preview inside the browser's Side Panel alongside your active tab, allowing you to toggle between views, and optionally saving summaries you choose to bookmark into your local on-device Vault.
5. **Support & Exit Feedback Communications:** If you send an email to `support@brevira.app` or voluntarily submit feedback via the `/goodbye` exit survey, your message is used solely to respond to your inquiry, troubleshoot reported bugs, or evaluate product improvements.

We do not use your information for advertising, profiling, user tracking, marketing, automated decision-making, or any purpose unrelated to generating on-device summaries and supporting the extension.

---

## 4. Local On-Device Processing

Brevira is built around an on-device architecture. All content extraction, summarization, and text simplification occur locally on your physical machine:

- **Content Extraction:** The webpage document is cloned locally in memory and parsed using Mozilla's open-source Readability library (`@mozilla/readability`). The live webpage DOM is never mutated or modified.
- **Content Truncation & Proportional Sampling:** To protect system stability and fit within local AI context limits (maximum 20,000 characters), long articles are sampled across major headings (`<h2>`, `<h3>`, `<h4>`) so that lead sections, core arguments, and conclusions are represented without sending data off-device.
- **On-Device AI & Automatic Local Extractive Fallback:** On compatible desktop hardware with Chrome's native Summarizer / Prompt APIs (Gemini Nano), inference runs locally inside the browser without external servers. Whenever built-in AI is unavailable (for example on unsupported hardware, unflagged browsers such as Brave or standard Edge setups, or when you choose "Skip & Summarize Locally"), Brevira automatically switches to an instant, deterministic client-side TF-IDF extractive fallback—also running 100% locally in your browser with zero external requests.
- **Sanitization:** Generated summaries and interface copy are converted from Markdown to HTML and sanitized locally using DOMPurify (`dompurify`) to ensure safe rendering in the side panel, while Floating Context Simplifier renders inside an isolated Shadow DOM.

No external cloud large language models (such as OpenAI, Anthropic, or remote Google cloud APIs) are connected to or used by Brevira.

---

## 5. Storage and Data Retention

Brevira is designed with a minimal, local-only data footprint. By default, summaries are kept only in temporary, session-scoped memory—except when you explicitly choose to save a summary into your local Vault:

- **In-Memory Cache:** While the Brevira side panel remains open, active summaries and extracted article structures are kept in volatile JavaScript memory (`Map` objects) so you can switch between tabs without losing progress.
- **Session Storage (`sessionStorage`):** Completed summaries are stored temporarily in browser session storage keyed by tab ID (`brevira_summary_[tabId]`). This allows Brevira to restore your summary if you switch to another tab and return during the same session.
- **Optional Local Vault (IndexedDB):** If you explicitly click "Save to Vault", that article summary, title, and URL are saved strictly locally in your browser's IndexedDB (`BreviraVaultDB`). Vault records remain under your sole control on your device until you delete them or uninstall the extension, and are never uploaded or synced to any server.
- **Data Lifecycle & Cleanup:**
  - **Background Worker Cleanup:** When a tab is closed in the browser, the background service worker listens to `chrome.tabs.onRemoved` and immediately purges that tab's authorization record and in-memory summary cache.
  - **Tab Summary Removal:** When you click "Summarize Another" or trigger a fresh generation on an article, the previous active summary for that tab is removed from both in-memory storage and `sessionStorage`.
  - **Preservation of Extracted Context:** Clicking "Summarize Another" or using "Back to Summary" intentionally retains the extracted article text in volatile memory so you can inspect source text or re-summarize without repeating extraction.
  - **No Remote Sync, Cookies, or Tracking Storage:** Brevira does **not** use browser cookies, remote databases, cross-device sync storage (`chrome.storage.sync`), or third-party cloud storage.
- **Support Email & Optional Exit Survey Retention:** When users voluntarily send email to `support@brevira.app` or submit the optional exit survey on `https://www.brevira.app/goodbye` (delivered to `support@brevira.app` via Web3Forms), the developer receives only the message and optional reply email the user intentionally entered. Support emails are retained in the developer's inbox until manually deleted, handled under the email provider's security policies, and used solely to respond to inquiries or improve Brevira—never for advertising, profiling, or marketing campaigns.

---

## Feature-Specific Data Handling

- **Floating Context Simplifier:** When you highlight text and use the Brevira Simplify floating tool, the text is processed entirely on your local device using either Chrome's Built-in AI or our local algorithmic fallback. We do not transmit, log, or store your highlighted text on external servers.
- **The Vault:** Article summaries, titles, and URLs saved to your Vault are stored locally on your device using native browser storage. You maintain full control over this data, and it is never synced to our servers.

---

## 6. Sharing, External Links, and Network Activity

### What Brevira Does Not Transmit
- **Zero Cloud AI Inference:** Brevira never sends extracted article text or generated summaries to external servers or cloud AI providers.
- **Zero Telemetry or Analytics:** Brevira contains no tracking pixels, analytics SDKs, telemetry beacons, crash reporting libraries, or advertising networks.
- **No Data Monetization:** We do not sell, rent, monetize, or trade your data with third parties.

### User-Initiated External Actions
Brevira includes user-facing convenience actions that interact with external services only upon your explicit instruction:

1. **Share Brevira:**
   - Clicking "Share Brevira" opens the browser's native Web Share API dialog, or copies the extension's official public listing URL to your clipboard if native sharing is unavailable.
   - The share payload is strictly limited to public product information:
     - **Title:** `Brevira — Article Summarizer`
     - **Text:** `Extract and summarize long-form web articles using on-device AI in Chrome's side panel.`
     - **URL:** `https://chromewebstore.google.com/detail/phhpkeahklglmdjigdcllgopkbkbolno`
   - Brevira **never** includes the article title, webpage content, summary text, browsing history, or your personal information in the share payload.

2. **Send Feedback:**
   - Clicking "Send Feedback" allows you to select one of three categories: *Report a Bug*, *Suggest a Feature*, or *Share Your Experience*.
   - Selecting a category generates an editable email draft using a standard `mailto:` link addressed to `support@brevira.app` with a prefilled subject line (e.g., `Brevira — Bug Report`) and a structural starter template.
   - **User-Controlled Transmission:** Brevira does not send the email automatically. The extension opens your default desktop or web email client. You have full control over whether to send the email, what email account to use, and what information to write.
   - **No Automated Data Attachment:** Brevira does not automatically attach article text, generated summaries, active tab URLs, browsing history, or diagnostic system identifiers to the email.
   - A "Copy Support Email" fallback is provided for users without a configured default mail client.

3. **Join Brevira Community:**
   - Clicking "Join Community" opens the official Brevira Discord server invitation (`https://discord.gg/86yTYQw3X3`) in a new browser tab.
   - Discord is an independent third-party service governed by its own Terms of Service and Privacy Policy. Brevira does not transmit any user data, article content, or summaries to Discord.

### Install & Uninstall Lifecycle Pages (`/welcome` and `/goodbye`)
Brevira registers two static, parameter-free web pages strictly for basic onboarding and optional uninstall feedback:
- **Initial Install Onboarding (`https://www.brevira.app/welcome`):** Opened once when you first install the extension (never on updates) to show a short quickstart guide and local interactive sample article.
- **Optional Uninstall Exit Survey (`https://www.brevira.app/goodbye`):** Registered via `chrome.runtime.setUninstallURL` so your browser opens this static page if you uninstall Brevira.
- **Zero Extension Data or Identifiers Transmitted:** Both URLs are completely static and parameter-free—Brevira appends no query parameters, install IDs, version numbers, article content, or tracking tokens, and neither page uses analytics, cookies, or tracking pixels.
- **Voluntary User-Initiated Survey Submission:** Submitting feedback on `/goodbye` is entirely optional and initiated solely by you in your web browser outside the extension's zero-data operation. Any response you choose to send is transmitted directly to `support@brevira.app` via Web3Forms (or your own email client via `mailto:`).

### Distinction from Google Chrome Browser Services
While Brevira's extension code makes no background data transfers, it operates inside your browser (Chrome, Brave, or Edge). Standard browser-level network traffic may occur independently:
- **Optional On-Device AI Model Download:** On supported browsers using Gemini Nano, if Chrome's on-device AI model has not yet been downloaded and you choose to download it, Chrome fetches the model components directly from Google update servers. This download is managed entirely by Chrome's updater; Brevira only monitors progress percentage events to update its UI progress bar.
- **Browser Services:** Google Chrome communicates with Google servers according to your general Chrome settings (e.g. extension safety checks, browser updates, and Google account sync). Brevira has no access to or control over browser-level telemetry.

---

## 7. AI Model Download, Automatic Local Fallback & System Requirements

Brevira supports Chrome's built-in on-device AI capabilities when available, and includes a built-in client-side extractive fallback so you can summarize on any desktop browser immediately:

- **Zero-Friction Extractive Fallback:** If Chrome's built-in AI is unavailable, unsupported on your device/browser, or you click "Skip & Summarize Locally", Brevira generates extractive summaries immediately on-device using TF-IDF scoring with no model download required.
- **Optional First-Time Gemini Nano Setup:** On compatible desktop hardware where you choose to use Chrome's native AI model and it is not already present, Chrome downloads the model components from Google's update servers before generative inference runs.
- **Storage Requirement (Gemini Nano Only):** Chrome's optional Gemini Nano model setup requires an active internet connection and sufficient local disk storage (Chrome requires at least 22 GB of free space on the volume hosting your profile to install the model). No extra storage is required for the local TF-IDF fallback.
- **Chrome-Managed Download:** When triggered via Chrome's native Summarizer API, the download is handled entirely by Google Chrome. Brevira does not host, distribute, or download the model binary directly.
- **Local Execution:** Both Gemini Nano inference and Brevira's TF-IDF fallback run 100% locally on your hardware.

---

## 8. Extension Permissions and Justifications

In compliance with Chrome Web Store permission minimization principles, Brevira requests only four scoped API permissions:

| Permission | Technical Purpose | Plain Language Justification |
| :--- | :--- | :--- |
| **`activeTab`** | Grants temporary host access to the current active webpage only when you explicitly interact with Brevira. | Allows Brevira to read article text from the page you are currently viewing only after you click the toolbar icon. Brevira cannot see pages you do not actively summarize. |
| **`scripting`** | Allows dynamic script injection into the active document. | Used to inject the extraction script (`extract.js`) into the active webpage to identify article text and ignore navigation elements and advertisements. |
| **`sidePanel`** | Grants access to the browser's native Side Panel API. | Allows Brevira to display the reading interface, model status, Vault, and generated summaries in a persistent panel alongside the webpage without cluttering the page itself. |
| **`unlimitedStorage`** | Prevents quota eviction of locally stored IndexedDB records. | Allows summaries you intentionally save to your on-device Vault (`BreviraVaultDB`) to persist reliably on your local computer without network access or remote syncing. |

Brevira deliberately avoids host permissions in `permissions` (such as `<all_urls>` or `https://*/*`) for background tab scraping and does not request `webRequest`, `cookies`, or `identity` permissions. Its lightweight content script listens locally in your active tab solely for text selection when you choose to use Floating Context Simplifier.

---

## 9. Chrome Web Store User Data Policy & Limited Use Compliance

Brevira complies fully with the **Chrome Web Store User Data Policy**, including its **Limited Use** requirements:

1. **Permitted Use:** Brevira only uses information accessed from your browser to provide its primary user-facing feature: extracting, simplifying, and summarizing web articles locally.
2. **No Data Transfers:** The extension itself never transfers, transmits, or discloses user data to third parties or external servers. Optional external actions—such as opening the Discord invitation, sending an email via your email client, or submitting the optional exit feedback form on `https://www.brevira.app/goodbye`—are strictly voluntary and initiated solely by you outside the extension.
3. **No Advertising or Monetization:** We never use, sell, or transfer your webpage content, summaries, or metadata for advertising, retargeting, promotional campaigns, or credit assessment.
4. **No AI Model Training:** Your webpage content and generated summaries are processed strictly locally on your device and are never used to train generalized artificial intelligence or machine learning models.

---

## 10. User Control and Choices

You maintain full control over your data and how the extension operates:

- **Explicit Activation:** Brevira never scans or extracts webpages automatically. Summarization only occurs when you click the extension icon or trigger an explicit action.
- **In-Progress Cancellation:** You can cancel an ongoing extraction, model download wait, or summary generation at any time by clicking the cancellation or reset buttons in the side panel.
- **Navigation Control:** You can use "View Source" to inspect the raw extracted article text and click "Back to Summary" to immediately return to your generated summary without triggering new processing.
- **Regenerating & Resetting:**
  - Clicking **"Summarize Another"** clears the generated summary for the active tab from memory and `sessionStorage` to allow a fresh summary to be created, while intentionally retaining the extracted article text in volatile memory.
  - Clicking **"Analyze New Tab"** resets the active tab's in-memory extraction and summary state.
  - Closing a browser tab prompts the background service worker to purge that tab's authorization and cache entries.
- **Disabling or Removing:** You can disable or uninstall Brevira at any time via your browser's extension management page (`chrome://extensions`). Removing the extension deletes all extension code and local extension storage from your browser.

### User Data Rights

You have the right to access, rectify, or request deletion of your personal data. To exercise these rights, or to submit a formal data request, please contact our support team at support@brevira.app. We will respond to all legitimate requests within the legally required timeframe.

---

## 11. Changes to This Privacy Policy and Contact Information

### Policy Updates
We may update this Privacy Policy from time to time to reflect changes in our implementation, browser API standards, or legal requirements. When updates occur:
- The updated version will be committed to the project repository and published at the public hosting URL with a revised "Effective Date" at the top of this document.
- Users are encouraged to review this policy periodically to stay informed about how Brevira handles data.

### Data Controller

For the purposes of applicable data protection laws (including GDPR, CCPA, and the DPDP Act), the data controller for Brevira is Brevira. If you have questions regarding your data privacy, contact us at support@brevira.app.

### Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or our data practices, please contact us at: support@brevira.app.

- **Project Repository / Issue Tracker:** https://github.com/Pranavchikanis/brevira-privacy-policy
- **Hosting URL:** https://pranavchikanis.github.io/brevira-privacy-policy/
- **Official Discord Community:** https://discord.gg/86yTYQw3X3

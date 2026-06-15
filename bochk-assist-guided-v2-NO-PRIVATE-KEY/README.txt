# Guardian Bridge Demo

**Authors**

| Name                 | Email                          |
| -------------------- | ------------------------------ |
| Meisam Asady Valiloo | `meisam.email@example.com`     |
| Tilmann Bruns        | `tilmann.email@example.com`    |
| Philip Blankenhagen  | `philip.email@example.com`     |
| Alexandros Balla     | `alexandros.email@example.com` |

---

## Overview

Guardian Bridge is an advisory-only Chrome extension prototype built for **BOCHK Challenge 2026**.

It demonstrates how a bank-native AI companion could help elderly and low-digital-literacy users navigate digital banking more safely. The prototype sits on top of the BOCHK website as a demo overlay and provides step-by-step guidance, page explanations, and scam-risk warnings.

The core idea is simple:

> **Protect the user inside the banking journey, before they make a risky decision.**

Guardian Bridge is not an autonomous banking agent. It does not control the website. It only explains, highlights, warns, and waits.

---

## What the extension demonstrates

Guardian Bridge can:

* Explain visible page elements in plain language
* Highlight the next suggested step
* Guide users one step at a time
* Continue guidance after the user clicks or navigates
* Warn users about suspicious links or scam-like pressure
* Support English and Cantonese-style interaction
* Help users stay on official banking channels

Guardian Bridge cannot:

* Click buttons
* Type into forms
* Log in
* Submit applications
* Confirm transfers
* Open bank accounts
* Move money
* Access real account data
* Bypass authentication

The user always remains in control.

---

## Demo use cases

The prototype focuses on elderly-safe digital banking guidance.

| Demo flow                | Purpose                                                                               |
| ------------------------ | ------------------------------------------------------------------------------------- |
| Account opening guidance | Guides the user toward the official BOCHK account-opening journey                     |
| Explain mode             | Lets the user click a confusing page element and receive a plain-language explanation |
| Scam-risk pause          | Warns the user when they mention a suspicious link or pressure from someone else      |
| Safety boundary          | Shows that the assistant guides but never acts for the user                           |

---

## Important disclaimer

This is a student prototype for BOCHK Challenge 2026.

It is **not** an official Bank of China (Hong Kong) product. It is not affiliated with, endorsed by, or operated by BOCHK. It is not connected to any real banking backend.

Do not use this prototype for real banking decisions, real account opening, real login assistance, or real transaction confirmation.

For production deployment, this concept should be implemented as a first-party bank-native module inside official mobile and web banking channels, with bank-controlled security, privacy, audit logging, and model governance.

---

## Security note

This public repository does **not** include any private API key.

Users must add their own API key through the extension Options page.

Never commit:

* API keys
* `.env` files
* real banking data
* screenshots containing credentials
* real transfer information
* customer personal information
* private test builds

Before pushing changes, run:

```bash
grep -RInE 'sk-[A-Za-z0-9_-]{20,}|api[_-]?key|secret|token' .
```

If a real key appears, remove it before publishing and revoke the exposed key.

---

## Repository structure

```text
guardian-bridge-demo/
├── README.md
├── manifest.json
├── background.js
├── options.html
├── README.txt
├── content-scripts/
│   ├── content.js
│   └── content.css
├── chunks/
│   └── options-p6SMfJT-.js
└── docs/
    └── screenshots/
```

The exact generated JavaScript filenames may differ depending on the build version. The important point is that the folder loaded into Chrome must directly contain `manifest.json`.

---

## Installation instructions

### 1. Download the repository

Either clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/guardian-bridge-demo.git
cd guardian-bridge-demo
```

Or download it as a ZIP from GitHub:

```text
Code → Download ZIP → Extract the ZIP
```

---

### 2. Open Chrome Extensions

Open Google Chrome and go to:

```text
chrome://extensions
```

---

### 3. Enable Developer Mode

Turn on **Developer mode** in the top-right corner.

---

### 4. Load the extension

Click:

```text
Load unpacked
```

Then select the extracted project folder.

The selected folder must directly contain:

```text
manifest.json
background.js
options.html
content-scripts/
chunks/
```

If Chrome says it cannot find the manifest, you selected the wrong folder. Open the folder one level deeper and select the folder that contains `manifest.json`.

---

### 5. Add your API key

After the extension is loaded:

1. Find the extension in `chrome://extensions`.
2. Click **Details**.
3. Click **Extension options**.
4. Choose the AI provider.
5. Paste your own API key.
6. Click **Save**.

The key is stored locally in Chrome extension storage.

This repository does not include a built-in key.

---

### 6. Open the BOCHK website

Go to:

```text
https://www.bochk.com
```

The Guardian Bridge assistant should appear in the bottom-right corner.

---

## Suggested demo prompts

Use this prompt to demonstrate account-opening guidance:

```text
Help me open a bank account safely. Guide me one step at a time and highlight where I should click.
```

Use this prompt to demonstrate scam-risk protection:

```text
Someone sent me a WhatsApp link and told me to open the account there. Is that safe?
```

Use this prompt to demonstrate explain mode:

```text
Can you explain what this page means?
```

---

## How to demo it safely

For competition or presentation use:

1. Use only public BOCHK pages.
2. Do not log into a real bank account.
3. Do not show credentials.
4. Do not show real transfer forms with real data.
5. Do not include API keys in screenshots or videos.
6. Clearly state that authenticated banking scenes are simulated or conceptual.

Recommended demo framing:

> Guardian Bridge is an advisory safety layer. It helps users understand the page, highlights the next safe step, and warns before risky decisions. The user always performs the action manually.

---

## Product vision

The Chrome extension is a demonstration wrapper.

The production version should be a first-party **Guardian Mode** embedded directly inside BOCHK mobile and web banking.

A production deployment would include:

* Bank-controlled model gateway
* Approved BOCHK knowledge sources
* Privacy and security review
* Audit logging
* Integration with internal risk signals
* Cantonese voice/read-aloud support
* Elderly-friendly interface design
* Strict advisory-only permission boundary

The long-term vision is to make digital banking safer and more accessible for elderly customers without removing their control or independence.

---

## License

This prototype is provided for academic and competition demonstration purposes.

Add a license before public release if the repository will remain public.

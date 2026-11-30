# UNMASK
# 🛡️ LocalShield

A zero-server Chrome extension (Manifest V3) that intercepts sensitive data before it reaches AI chatbots, replaces it with local placeholders, and restores the real values on your screen when the AI replies. **Everything runs on your device.**

## What It Does
- **Works on:** ChatGPT, Claude, Gemini, Copilot, and Perplexity.
- **Auto-Redacts (Paste & Send):** API keys, emails, Luhn-valid credit cards, phone numbers, and custom blocklist words.
- **Optional Deep Scan:** Uses Chrome's on-device Gemini Nano model to catch names, orgs, addresses, and IDs locally.
- **One-Click Unmask:** Click `🛡️ Unmask Replies` on the page to restore real values locally without exposing them to the chat input.

## How to Download & Run Locally
**Requirement:** Google Chrome 138+ (no Node.js, npm, or build step needed).

1. **Download the code:**
   ```bash
   git clone <your-repo-url>
   (Or click Code → Download ZIP on GitHub and extract the folder.)
2. Open Chrome and go to chrome://extensions.
3. Turn on Developer mode (top-right toggle).
4. Click Load unpacked (top-left) and select the extracted folder containing manifest.json.
5. Refresh your ChatGPT / Claude / Gemini tab and paste a test email or API key to see it scrubbed locally.

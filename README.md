# YouTube Studio Smart Reply Chrome Extension (ClearSkin Clinic)

This guide shows you how to build a **Chrome extension** that helps your team reply to YouTube comments in YouTube Studio with a safe approval flow:

1. Detect unreplied comments.
2. Generate suggested replies (AI-assisted templates).
3. Ask for your approval.
4. Paste the reply into YouTube Studio only after approval.

---

## 1) What this extension should do

### Core workflow
- Open `studio.youtube.com` comment page.
- Scan visible comments and identify ones that are likely unreplied.
- For each unreplied comment:
  - Extract comment text, author name, and video title.
  - Generate a suggested response using your tone-of-voice rules.
  - Show a small review UI (approve/edit/reject).
  - If approved, auto-fill the YouTube reply box.

### Recommended “ClearSkin Clinic” features
- **Tone presets**: friendly, professional, dermatologist-led.
- **Medical safety guardrails**: avoid diagnosis or guaranteed outcomes.
- **FAQ snippets**: acne, pigmentation, laser, peel aftercare, booking.
- **Lead routing tags**: “pricing question”, “booking intent”, “side effects concern”.
- **Language support**: auto-detect Hindi/English and respond accordingly.
- **Escalation mode**: flag high-risk comments (adverse reaction, urgent issue) for manual-only handling.

---

## 2) Architecture (simple + production-safe)

Use a 3-part setup:

1. **Content script**
   - Runs on YouTube Studio pages.
   - Detects comment cards and reply boxes.
   - Injects your action buttons (Suggest Reply, Approve & Paste).

2. **Background service worker**
   - Handles extension events and messaging.
   - Calls your backend API for AI-generated replies.

3. **Backend API (recommended)**
   - Stores prompt templates and clinic policy rules.
   - Calls LLM provider securely (never expose API keys in extension code).
   - Logs actions for audit (who approved what and when).

---

## 3) Create extension files

### `manifest.json` (MV3)
```json
{
  "manifest_version": 3,
  "name": "ClearSkin YouTube Reply Assistant",
  "version": "0.1.0",
  "description": "Detect unreplied YouTube Studio comments and assist with approved replies.",
  "permissions": ["storage", "activeTab", "scripting"],
  "host_permissions": [
    "https://studio.youtube.com/*",
    "https://your-api-domain.com/*"
  ],
  "background": {
    "service_worker": "background.js"
  },
  "content_scripts": [
    {
      "matches": ["https://studio.youtube.com/*"],
      "js": ["content.js"],
      "run_at": "document_idle"
    }
  ],
  "action": {
    "default_title": "ClearSkin Reply Assistant",
    "default_popup": "popup.html"
  }
}
```

### `background.js`
```js
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === "GENERATE_REPLY") {
    fetch("https://your-api-domain.com/generate-reply", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(message.payload)
    })
      .then((r) => r.json())
      .then((data) => sendResponse({ ok: true, data }))
      .catch((err) => sendResponse({ ok: false, error: String(err) }));

    return true; // keep channel open for async response
  }
});
```

### `content.js` (concept)
```js
function detectCommentCards() {
  // YouTube Studio DOM can change often.
  // Start by inspecting selectors in DevTools and keep fallback selectors.
  const cards = document.querySelectorAll("ytcp-comment-thread-renderer");
  return [...cards];
}

function isLikelyUnreplied(card) {
  // Heuristic: check if there is no creator reply node yet.
  return !card.querySelector(".creator-reply, ytcp-comment-reply-dialog");
}

function injectAssistantUI(card) {
  if (card.querySelector(".clearskin-assistant-btn")) return;

  const btn = document.createElement("button");
  btn.textContent = "Suggest Reply";
  btn.className = "clearskin-assistant-btn";

  btn.onclick = async () => {
    const commentText = card.innerText.slice(0, 1000);

    const response = await chrome.runtime.sendMessage({
      type: "GENERATE_REPLY",
      payload: {
        commentText,
        brand: "ClearSkin Clinic",
        tone: "friendly-professional"
      }
    });

    if (!response?.ok) {
      alert("Could not generate reply.");
      return;
    }

    const draft = response.data.reply;
    const edited = prompt("Review/Edit reply before posting:", draft);
    if (!edited) return;

    // Find and open native reply UI, then fill text area
    const replyButton = card.querySelector("button[aria-label*='Reply']");
    replyButton?.click();

    setTimeout(() => {
      const textarea = card.querySelector("div[contenteditable='true']");
      if (!textarea) return;
      textarea.focus();
      document.execCommand("insertText", false, edited);
    }, 300);
  };

  card.appendChild(btn);
}

function scanAndAttach() {
  detectCommentCards()
    .filter(isLikelyUnreplied)
    .forEach(injectAssistantUI);
}

new MutationObserver(scanAndAttach).observe(document.body, {
  childList: true,
  subtree: true
});
scanAndAttach();
```

---

## 4) Approval-first policy (important)

To satisfy “generate + ask my approval + paste only if approved”:
- Always show editable draft preview.
- Require explicit click on **Approve & Paste**.
- Never auto-click YouTube “Reply/Post” submit button.
- Keep final posting manual for compliance and quality control.

---

## 5) Prompt design for ClearSkin Clinic

Use structured prompts on backend:

- **System rules**
  - You are an assistant for a dermatology clinic’s social team.
  - Be empathetic, concise, non-judgmental.
  - Do not diagnose.
  - Do not promise outcomes.
  - Encourage consultation for personal treatment plans.

- **Brand style**
  - Mention “ClearSkin Clinic” naturally.
  - Offer action path: DM / WhatsApp / appointment link.
  - Keep under 350 characters for standard comments.

- **Safety override**
  - If user mentions severe symptoms, adverse events, or emergency language: output “FLAG_FOR_HUMAN_REVIEW”.

---

## 6) Data model you can send to API

```json
{
  "commentId": "abc123",
  "author": "@username",
  "commentText": "Can laser help acne scars?",
  "videoTitle": "Acne Scar Treatment Options",
  "language": "en",
  "tone": "friendly-professional",
  "requiresHuman": false
}
```

API response:

```json
{
  "reply": "Thanks for your question 💙 Laser may help many acne-scar types, but suitability depends on your skin and scar pattern. At ClearSkin Clinic, we usually recommend a dermatologist assessment first. If you want, share your city and we can guide next steps.",
  "riskFlags": [],
  "category": "treatment-inquiry"
}
```

---

## 7) Extra high-value features

- Bulk queue mode (approve replies one-by-one with keyboard shortcuts).
- Duplicate detection (same question repeated many times).
- Smart templates by video topic.
- CRM sync (tag lead type from comments).
- Weekly analytics dashboard:
  - comments handled
  - median response time
  - conversion to consultation bookings

---

## 8) Testing checklist

- Test on multiple YouTube Studio pages (Published, Held for review, etc.).
- Verify no reply is pasted without explicit approval.
- Verify extension still works after page reload and infinite scroll.
- Validate guardrails for medical-risk comments.
- Add logs for every generated/approved draft.

---

## 9) Compliance and practical notes

- Respect YouTube Terms and avoid spammy automation.
- Keep a human in the loop for final posting decisions.
- Keep PHI/personal health details out of logs where possible.
- Put API keys only on backend, never in extension JavaScript.

---

## 10) Quick implementation roadmap (1 week)

- **Day 1–2**: Build DOM detection + manual draft UI.
- **Day 3**: Connect backend AI endpoint.
- **Day 4**: Add approval and safety flag flow.
- **Day 5**: Add templates and category tags.
- **Day 6–7**: QA on real Studio workflows + team pilot.

---

If you want, next step I can provide a **production-ready starter code structure** (files/folders + robust selectors + React popup + Node/Express API template) so you can run this end-to-end quickly.

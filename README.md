# OwnVoice — Magical Writing Assistant

A multilingual writing assistant with a dark-academia, fountain-pen aesthetic:
it starts from **your own ideas and your own voice sample** and shapes text that
is more concrete, more rhythmic and free of templates. It never promises
“undetectable” AI text — no such guarantee exists. Detectors are fallible
statistical guesses; the honest goal is better, more authentic writing.

## Web app (`index.html`)

- Full English UI, 13 selectable text languages (Hungarian, English, German,
  French, Spanish, Italian, Portuguese, Romanian, Croatian, Slovak, Czech,
  Polish, Dutch)
- **Write & polish** editor with genres and tones
- **Offline style analysis** (works without any key):
  sentence-rhythm variety, per-language cliché lists with click-to-replace
  suggestions, filler words, repeated sentence openings, vocabulary variety,
  highlighted preview, concrete tips
- **Quick offline clean-up** — one click removes known clichés / fillers
- **AI rewrite with your own key** — Natural rewrite · Remove clichés ·
  Vary the rhythm · Simplify · Custom instruction
- **Your voice sample** — AI rewrites follow its rhythm and tone
- **From outline to text** — drafts from your own bullet notes; leaves
  `[bracketed]` reminders instead of inventing facts
- **Export** — Word `.docx` (generated in-browser, no library, no upload)
  and Markdown `.md`
- Autosave in the browser; the API key stays in `localStorage` and is sent
  only to the provider you choose

### API settings

Top right → **⚙ API settings**. Supported: OpenAI, Groq, OpenRouter, Gemini
(OpenAI-compatible endpoint), Anthropic (Claude), or any OpenAI-compatible
custom endpoint. There is a **Test connection** button.

### Run it

Open `index.html` in a browser, or serve the folder:

```bash
cd sajathang
python3 -m http.server 5173 --bind 0.0.0.0
# http://localhost:5173
```

The background artwork lives in `assets/magic-quill-bg.jpg` — keep the
`assets/` folder next to `index.html`.

## Browser extension (`browser-extension/`)

Chrome / Edge / Brave (MV3):

1. Download `ownvoice-extension.zip` and unzip it (or use the
   `browser-extension/` folder directly).
2. Open `chrome://extensions` (Edge: `edge://extensions`).
3. Turn on **Developer mode** (top right).
4. **Load unpacked** → select the unzipped folder.
5. Pin **OwnVoice** to the toolbar. Uses:
   - **Popup editor** — paste/type text, offline analysis, AI natural rewrite
     with your own key (⚙ API settings at the bottom of the popup)
   - **Right-click → “🪶 Polish with OwnVoice”** on any selected text —
     the selection opens in the popup, ready to analyse/rewrite
   - **Floating 🪶 button** on web pages — a quick cliché/rhythm mini-check
     with one-click copy; full AI rewriting is in the popup

The extension has its own settings storage (`chrome.storage.local`),
independent from the web app’s `localStorage`.

## Support the author ☕

“Buy me a coffee” buttons (top bar, bottom of the page, and in the extension)
link to the author’s Revolut profile: **https://revolut.me/sziafanni**
(`@sziafanni`).

## Honest usage note

Detector scores are probabilistic, differ between providers, and err in both
directions — no tool can guarantee a result. For school and university work,
your own thinking and the applicable rules are what matter; this app helps
with language and polish, it does not replace writing your own work.

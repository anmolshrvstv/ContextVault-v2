# AI Chat Extractor - Chrome Extension

Extract conversations from ChatGPT and Claude into JSON format for context preservation and portability.

## 🎯 Purpose

This extension helps you:
- **Export AI conversations** from multiple platforms
- **Preserve context** for sharing with other AI agents
- **Minimize file size** while maintaining all essential information
- **Enable conversation portability** between different AI platforms

## 📋 Features

- ✅ **Multi-Platform Support**: ChatGPT, Claude (extensible to others)
- ✅ **Compact Mode**: Minimized JSON for smallest file size
- ✅ **Timestamp Support**: Optional timestamp inclusion
- ✅ **Clean Extraction**: Removes UI elements, keeps only conversation content
- ✅ **Markdown Preservation**: Code blocks, tables, and lists are kept intact
- ✅ **Easy to Use**: One-click extraction from popup

## 🚀 Installation

### Method 1: Load Unpacked Extension (Development)

1. **Download/Clone this repository** to your local machine

2. **Open Chrome** and navigate to:
   ```
   chrome://extensions/
   ```

3. **Enable Developer Mode**
   - Toggle the switch in the top-right corner

4. **Click "Load unpacked"**
   - Select the `ai-chat-extractor` folder

5. **Pin the extension** (optional)
   - Click the puzzle piece icon in Chrome toolbar
   - Pin the "AI Chat Extractor" extension

### Method 2: Pack as .crx (For Distribution)

1. In `chrome://extensions/`, click "Pack extension"
2. Select the `ai-chat-extractor` folder
3. Share the generated `.crx` file

## 📖 How to Use

### Step 1: Navigate to an AI Chat
Open a conversation on one of these platforms:
- ChatGPT: https://chatgpt.com
- Claude: https://claude.ai

### Step 2: Click the Extension Icon
The popup will show:
- ✓ Platform detected (green)
- ⚠️ Not on supported platform (orange)

### Step 3: Configure Options
- **Include timestamps**: Add timestamp to each message (increases file size)
- **Compact mode**: Use abbreviated keys for smaller files (recommended)

### Step 4: Extract
Click "Extract Conversation" and save the JSON file.

## 📄 Output Format

### Compact Mode (Recommended)
Smallest file size with abbreviated keys:

```json
{
  "metadata": {
    "platform": "Claude",
    "extractedAt": "2026-04-25T10:30:00.000Z",
    "url": "https://claude.ai/chat/...",
    "messageCount": 12,
    "version": "1.0"
  },
  "conversation": [
    {
      "r": "u",
      "c": "Hello! Can you help me with Python?"
    },
    {
      "r": "a",
      "c": "Of course! I'd be happy to help you with Python..."
    }
  ]
}
```

**Key Mapping**:
- `r`: role (`u` = user, `a` = assistant)
- `c`: content (message text)

### Full Mode
More readable with complete field names:

```json
{
  "metadata": {
    "platform": "Claude",
    "extractedAt": "2026-04-25T10:30:00.000Z",
    "url": "https://claude.ai/chat/...",
    "messageCount": 12,
    "version": "1.0"
  },
  "conversation": [
    {
      "role": "user",
      "content": "Hello! Can you help me with Python?",
      "timestamp": "2026-04-25T10:30:00.000Z"
    },
    {
      "role": "assistant",
      "content": "Of course! I'd be happy to help you with Python...",
      "timestamp": "2026-04-25T10:30:15.000Z"
    }
  ]
}
```

## 🔧 Project Structure

```
ai-chat-extractor/
├── manifest.json       # Extension configuration
├── popup.html          # UI interface
├── popup.js            # UI logic
├── content.js          # Core extraction logic
├── summarizer.js       # Gemini-powered summarization
├── styles.css          # Popup styles
├── icon16.png          # Extension icon (16x16)
├── icon48.png          # Extension icon (48x48)
├── icon128.png         # Extension icon (128x128)
├── QUICKSTART.md       # Quick start guide
└── README.md           # This file
```

## 🛠️ Technical Details

### Platform Detection
The extension detects platforms by URL hostname matching. The `PLATFORMS` object in `content.js` holds a `detect()` function per platform that checks `window.location.hostname`.

### Extraction Logic

Each platform has a custom `extract()` function with selectors tuned to its actual DOM structure. Claude's DOM in particular has no documented structure — the selectors below were found by live DevTools inspection.

---

**ChatGPT** (`chatgpt.com`):
- Turn containers: `section[data-testid^="conversation-turn"]`
- User turns: `[data-message-author-role="user"]`
- Assistant turns: `[data-message-author-role="assistant"]`
- Content: `.markdown`, `.whitespace-pre-wrap`, `[class*="prose"]`

---

**Claude** (`claude.ai`):

Claude's DOM has **no stable top-level turn container**. The extraction strategy uses two anchor points:

- **User messages**: `[data-testid="user-message"]` — a stable testid applied to every human bubble.
- **Assistant messages**: Located by walking up the DOM from `[data-testid="action-bar-copy"]` (the copy button present in every completed assistant response). The walker stops at the last ancestor that does *not* yet contain a `[data-testid="user-message"]` descendant — that level is the assistant turn container.
- **Fallback** (mid-stream or incomplete responses): `.prose` / `[class*="prose"]` divs that are *not* inside a user bubble.
- All collected nodes are **sorted by DOM position** via `compareDocumentPosition` before roles are assigned, preserving conversation order.
- The action bar (`[role="group"][aria-label="Message actions"]`) is stripped before text extraction.

> ⚠️ Claude's DOM structure is not publicly documented and may change without notice. If extraction breaks, inspect the live page with DevTools and update the selectors in `content.js`.

---

### Markdown Preservation
Both platforms share a common post-processing pipeline:
- `<table>` → Markdown pipe-table syntax
- `<pre><code>` → fenced code blocks with language detection (`language-*` class)
- Buttons, SVGs, and copy-UI elements are removed before text extraction
- Emojis are stripped; excess whitespace is normalized

## 🔄 Adding New Platforms

To add support for a new AI chat platform:

1. Open `content.js`
2. Add a new entry to the `PLATFORMS` object:

```javascript
newplatform: {
  name: 'New Platform',
  domain: 'newplatform.com',
  detect: () => window.location.hostname.includes('newplatform.com'),
  extract: function () {
    const messages = [];
    // Inspect the live page with DevTools to find stable selectors.
    // Prefer data-testid attributes over class names — classes are often
    // hashed in React/Next.js apps and change between deploys.
    return messages;
  }
}
```

3. Add the domain to `manifest.json` under both `host_permissions` and `content_scripts.matches`.

## 🎨 Customization

### Change File Naming
Edit `content.js`, filename line:
```javascript
const filename = `${platform.name.toLowerCase()}-chat-${timestamp}.json`;
```

### Modify Compact Keys
Edit `content.js`, compact mode section:
```javascript
return {
  r: msg.role === 'user' ? 'u' : 'a',  // change abbreviations here
  c: msg.content
};
```

### Add New Metadata Fields
Edit `content.js`, metadata section:
```javascript
metadata: {
  platform: platform.name,
  extractedAt: new Date().toISOString(),
  url: window.location.href,
  messageCount: messages.length,
  version: '1.0',
  customField: 'value'   // add your own fields here
}
```

## 🐛 Troubleshooting

### Extension Icon Not Showing
- Refresh the extension in `chrome://extensions/`
- Reload the page you're trying to extract from

### Platform Not Detected
- Make sure you're inside a conversation page, not the homepage
- For Claude, the URL should look like `claude.ai/chat/...`
- Check the browser console (F12) for errors
- The platform may have updated their DOM — re-inspect with DevTools and update selectors

### No Messages Extracted
- Scroll through the full conversation to trigger lazy-loading
- Wait for the page to finish loading
- For Claude: wait until the assistant response is fully rendered (no streaming cursor)
- Refresh and try again

### File Size Too Large
- Enable **Compact mode**
- Disable **Include timestamps**
- For very long conversations, consider extracting in sections

## 📝 Roadmap

### Phase 2: Context Compression *(in progress)*
- Gemini-powered summarization (`summarizer.js`)
- Compression ratio reporting
- Continuation prompt generation

### Phase 3: AI-Friendly Format
- Structured schema for goals, decisions, milestones
- Semantic markers for important moments
- Conversation flow metadata optimized for AI re-ingestion

### Phase 4: Cross-Platform Feeding
- Converter for different AI input formats
- Prompt templates with extracted context
- Conversation merging across platforms

## 📜 License

MIT License — feel free to modify and distribute.

## 🤝 Contributing

Contributions welcome for:
- Additional platform support (Gemini, Perplexity, Poe, etc.)
- Better extraction algorithms and selector resilience
- Context compression features
- UI improvements

---

**Special thanks to Abdul & Suryansh, the people who turned my vision into a Reality <3 **
**Version**: 2.0
**Last Updated**: April 2026

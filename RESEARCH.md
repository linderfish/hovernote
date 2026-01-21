# HoverNotes Research & Build-Your-Own Planning

## Executive Summary

HoverNotes is an AI-powered Chrome extension that transforms video tutorials into organized notes using Google Gemini 2.0. The key differentiator is that it **watches videos frame-by-frame** rather than just parsing transcripts, allowing it to capture visual elements, code snippets, and diagrams.

**Your Goal:** Build a personal alternative that works with Brave browser and leverages your Claude Max Pro subscription instead of paid APIs.

---

## What HoverNotes Does

### Core Features
- **AI Video Analysis**: Uses Gemini 2.0 to watch videos frame-by-frame (not just transcripts)
- **Auto Code Extraction**: Captures code snippets from tutorial videos
- **Timestamped Screenshots**: Takes screenshots at key moments
- **Obsidian Integration**: Saves notes as Markdown in your local vault
- **Multi-Platform Support**: YouTube, Udemy, Coursera, and embedded videos
- **Distraction-Free Mode**: Blocks ads and recommended videos
- **Split-Screen Mode**: Video + notes side by side

### How It Works Technically
1. Extension injects content script into video page
2. Captures video frames at ~1 FPS
3. Sends frames + audio to Gemini 2.0 API
4. AI processes visual + audio content
5. Generates structured Markdown notes
6. Saves to local Obsidian vault

### Pricing
| Tier | Price | Limits |
|------|-------|--------|
| Free | $0 | 20 minutes AI processing |
| Premium | ~$9.99/mo | 20 hours/month |
| Unlimited | Higher | Unlimited processing |

---

## Why Brave Compatibility Might Be an Issue

Brave is Chromium-based and should support Chrome extensions. Potential issues:

1. **Manifest V2 Deprecation**: Some extensions built on older Manifest V2 may not work
2. **Brave Shields**: Aggressive blocking might interfere with extension functionality
3. **Extension Permissions**: Brave may restrict certain permissions more than Chrome
4. **Google API Dependencies**: If HoverNotes relies on Google services, Brave's anti-tracking features might block them

**Recommendation**: Building your own gives you full control over compatibility.

---

## Alternatives Researched

### Commercial Alternatives
| Tool | Focus | Limitation |
|------|-------|------------|
| Tactiq | Meeting transcription | Chrome-only, meetings focus |
| Otter.ai | Audio transcription | Subscription required |
| Fathom | Meeting summaries | Meeting-focused |
| ScreenApp | Video notes | Premium for AI features |

### Open Source Options
| Project | Description | Tech Stack |
|---------|-------------|------------|
| [Scriberr](https://github.com/rishikanthc/Scriberr) | Self-hosted transcription | Whisper, Ollama |
| [transcribee](https://github.com/bugbakery/transcribee) | Collaborative transcription | whisper.cpp, Wav2Vec2 |
| [Vibe](https://github.com/thewh1teagle/vibe) | Desktop transcription | Whisper |
| [AI-Video-Transcriber](https://github.com/wendy7756/AI-Video-Transcriber) | Video to notes | FastAPI, GPT-4 |

### Open Source Chrome Extensions
| Project | Description |
|---------|-------------|
| [YouTube Summary with ChatGPT](https://github.com/kazuki-sf/YouTube_Summary_with_ChatGPT) | Manifest V3, transcript + summary |
| [YouTube Transcript Extension](https://github.com/andresz74/youtube-transcript-extension) | Extract transcripts |

---

## Options for Building Your Own

### Option A: Claude in Chrome + Automation (No API)

**How it works**: Use Claude Max Pro's Chrome extension with browser automation.

**Pros**:
- No API costs (uses your Max Pro subscription)
- Access to Claude's full capabilities
- Can interact with any site you're logged into

**Cons**:
- Requires Pro/Max/Team/Enterprise plan
- Actions count against usage limits
- Currently limited to Haiku 4.5 on Pro plans
- Not suitable for real-time frame-by-frame analysis
- "Research preview" - not always reliable

**Best for**: Manual note-taking assistance, summarizing after video completion

### Option B: Hybrid Extension (Transcript + Screenshots + Claude Web)

**How it works**:
1. Extension extracts YouTube transcript (free, no API)
2. Extension captures key screenshots
3. Sends to Claude web interface via automation
4. Or: Copy/paste to Claude manually

**Pros**:
- No API costs
- Works with your existing subscription
- Reliable transcript extraction
- You control when to process

**Cons**:
- No real-time processing
- Manual step to send to Claude
- Can't analyze video frames automatically

### Option C: Local Processing with Open Source Models

**How it works**:
1. Extension extracts video/audio
2. Local Whisper model transcribes
3. Local LLM (Ollama + Llama/Mistral) summarizes
4. Save as Markdown

**Pros**:
- Completely free after setup
- Full privacy - nothing leaves your machine
- Works offline
- No usage limits

**Cons**:
- Requires decent hardware (GPU recommended)
- Setup complexity
- May not match Claude's quality
- No visual analysis (transcript only)

### Option D: Screenshot + Transcript + Claude API (Minimal API Use)

**How it works**:
1. Extension extracts transcript (free)
2. Captures screenshots at key moments
3. Sends transcript + screenshots to Claude API
4. Generates comprehensive notes

**Pros**:
- High quality output
- Visual + text analysis
- Automated workflow
- Claude API is relatively affordable

**Cons**:
- Requires API key and costs money
- But: Could be very cheap for occasional use

**API Cost Estimate**:
- Sonnet 3.5: ~$3/million input tokens, ~$15/million output tokens
- 10-minute video transcript: ~2000 tokens
- 5 screenshots: ~5000 tokens each = 25000 tokens
- Total per video: ~$0.08-0.15

---

## Technical Architecture for DIY Solution

### Browser Extension Structure (Manifest V3)
```
hovernote-extension/
├── manifest.json           # Extension config
├── background.js           # Service worker
├── content.js              # Injected into video pages
├── popup/
│   ├── popup.html
│   └── popup.js
├── sidepanel/              # Side panel for notes
│   ├── panel.html
│   └── panel.js
└── utils/
    ├── transcript.js       # YouTube transcript extraction
    ├── screenshot.js       # Frame capture
    └── storage.js          # Local storage handling
```

### Key Technical Components

1. **Transcript Extraction** (YouTube)
   - YouTube stores captions in a hidden API
   - Can be extracted without official API
   - Multiple open source implementations exist

2. **Screenshot Capture**
   - HTML5 Canvas API
   - Capture video element to image
   - Timestamp association

3. **Note Generation**
   - Send to Claude (API or via automation)
   - Or local model via Ollama
   - Markdown output format

4. **Storage**
   - Chrome Storage API for settings
   - Local file system for notes (via File System Access API)
   - Or integration with Obsidian vault path

---

## Recommended Approach

Given your requirements (Brave compatible, Claude Max Pro, no API preferred), I recommend:

### **Hybrid Solution: Extension + Claude Web/Max**

1. **Build a browser extension** that:
   - Extracts YouTube transcripts automatically
   - Captures timestamped screenshots on demand
   - Formats content for easy copy/paste to Claude
   - Has a "Send to Claude" button that opens claude.ai with content

2. **Use Claude Max Pro** via:
   - Copy/paste formatted content
   - Or Claude in Chrome automation (if you upgrade to Max)
   - Or occasional API calls as backup

3. **Local storage** for:
   - Raw transcripts
   - Screenshots
   - Generated notes (Markdown)

This gives you:
- Full Brave compatibility (you control the code)
- No ongoing API costs for basic use
- High-quality notes via Claude
- Option to add API later if needed

---

## Questions to Clarify

Before building, I need to understand:

1. **Primary video platforms**: Just YouTube, or also Udemy/Coursera/etc?
2. **Real-time vs batch**: Do you need notes AS you watch, or after?
3. **Visual analysis importance**: How important is capturing diagrams/visual content vs transcript?
4. **Obsidian integration**: Do you use Obsidian, or just want local Markdown files?
5. **Automation level**: Manual trigger, or automatic on every video?
6. **Hardware**: Do you have a GPU for local model options?

---

## Next Steps

1. Answer clarifying questions above
2. Choose implementation approach (A, B, C, or D)
3. Set up development environment
4. Build MVP extension
5. Iterate based on usage

---

## Sources

- [HoverNotes Official Site](https://hovernotes.io/en)
- [HoverNotes Review - AIBase](https://www.aibase.com/news/18970)
- [HoverNotes Alternatives - Toolify](https://www.toolify.ai/alternative/hovernotes)
- [Claude in Chrome - Claude Code Docs](https://code.claude.com/docs/en/chrome)
- [YouTube Summary with ChatGPT - GitHub](https://github.com/kazuki-sf/YouTube_Summary_with_ChatGPT)
- [Scriberr - GitHub](https://github.com/rishikanthc/Scriberr)
- [Chrome Extensions in Brave](https://brave.com/learn/using-chrome-extensions-in-brave/)
- [Gemini Video Understanding](https://ai.google.dev/gemini-api/docs/video-understanding)

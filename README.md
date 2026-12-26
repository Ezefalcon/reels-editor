# reels-editor

**English** | [Español](README.es.md)

An orchestrator skill for editing **Instagram Reels**, designed for non-technical users working from **Antigravity** (or Claude Code).

> **Transparency & Credits:** This repository **does not reinvent or replace** video editing engines or Instagram strategy skills. It is a lightweight workflow layer (plain-language UX, mandatory brand/logo enforcement, and a 2-step review loop) that **combines and orchestrates open-source skills built by others**:
> - **HyperFrames** (video editing and rendering engine) — https://github.com/heygen-com/hyperframes
> - **instagram-agent-skill** (hooks, scripts, captions, and humanizer for Instagram) — https://github.com/Jakeschincariol/instagram-agent-skill
> - **Optional on demand — `/brag`** (product launch / website showcase videos)

---

## Getting Started (for non-technical users)

You don't need to touch code or run terminal commands. Just follow these 2 steps:

1. Open **Antigravity** in a new conversation.
2. Copy and paste this message:

```text
Hi, I want you to set up my workspace for editing Reels using this repository:
https://github.com/Ezefalcon/reels-editor

Follow the README instructions step by step, always talk to me in plain language (no technical jargon), and ask for my approval before installing any program or tool.
```

Antigravity will guide you in plain language, ask for your logo and brand details once, and leave two main folders ready for you:

- **`entrada/`** — where you drop raw videos recorded on your phone.
- **`listos/`** — where your finished Reel (`.mp4`) and ready-to-paste Instagram caption (`.txt`) appear.

---

## Everyday Workflow

1. Save your phone video inside the **`entrada/`** folder.
2. Open Antigravity in your Reels folder and write something like:
   - *"Edit the new video in `entrada`"*
   - *"Edit the new video, it's about rentals and end with 'Message us on WhatsApp'"*
3. The assistant will first review your video and propose **tailored improvements for that specific clip** + an Instagram caption draft, **without changing anything yet**.
4. Once you say *"go ahead"* (or ask for tweaks), it edits the video, visually checks that your logo and text look right, and saves everything to **`listos/`**.

---

## What's Inside This Repository

- [`skills/reels-editor/SKILL.md`](skills/reels-editor/SKILL.md): main orchestrator skill with the 2-step workflow (diagnosis → editing & delivery), mandatory Brand Kit & logo checks, HyperFrames + Instagram skills integration, and on-demand `/brag` support.
- [`templates/AGENTS.md`](templates/AGENTS.md): workspace rules (plain-language communication, ask before installing, visual frame verification before delivery).
- [`templates/brand.example.md`](templates/brand.example.md): **Brand Kit** template (colors, typography, logo, contact details, and tone of voice).

---

## Automated Setup Instructions (for Antigravity / AI Agent)

> If the user shared this repository to set up their environment, follow these steps in order. **Always communicate in the user's language using plain, non-technical terms, and ask for explicit approval before installing any tool or dependency.**

### 1. Install the `reels-editor` skill
Copy the `skills/reels-editor/` folder from this repository into the user's skills directory:
- **Antigravity (Windows):** `%USERPROFILE%\.gemini\config\skills\reels-editor`
- **Antigravity (macOS/Linux):** `~/.gemini/config/skills/reels-editor`
- **Claude Code:** `~/.claude/skills/reels-editor`

### 2. Check and install companion skills (ask for OK first)
Briefly explain what each one does in everyday terms and wait for confirmation before installing any missing ones:

1. **HyperFrames** (video editing and rendering engine) — https://github.com/heygen-com/hyperframes
2. **instagram-agent-skill** (hooks, scripts, captions, and natural-sounding copy review for Instagram) — https://github.com/Jakeschincariol/instagram-agent-skill

> **Optional (do NOT install by default):** Only if the user asks for a product launch or website showcase video, offer to install **`/brag`** (`brag-slim`) on demand, asking for confirmation first.

### 3. Create the user's workspace folder
Ask where they prefer to store their videos (suggest `Videos/ReelsStudio/` or `Documents/ReelsStudio/`) and create this structure:

```text
ReelsStudio/
├── AGENTS.md            # Copied from templates/AGENTS.md
├── entrada/             # Raw phone videos
├── listos/              # Final Reels (.mp4) + captions (.txt)
├── proyectos/           # Internal HyperFrames projects
└── marca/
    ├── brand.md         # Filled with the user's answers (based on templates/brand.example.md)
    ├── logo.png         # Main brand logo
    ├── logo-watermark.png  # Optional watermark version
    └── musica/          # Optional soft background music tracks
```

### 4. Set up the Brand Kit (mandatory)
Before wrapping up setup, ask these 5 simple questions (in a single short message) and save the answers to `marca/brand.md`:
1. **Brand / business name** and **city or area**.
2. **Main brand colors** (or an image/link to their Instagram so you can extract them automatically).
3. **Their logo** (ask them to drop it into `marca/logo.png` or tell you where it is on their computer so you can copy it).
4. **Details for the end card** (Instagram handle, WhatsApp/phone, address, website, professional license/credential if applicable).
5. **Preferred tone of voice** (e.g. warm and clear, formal, relaxed professional).

Once `marca/brand.md` is saved and `marca/logo.png` is verified, let the user know in plain language that everything is ready for their first video in `entrada/`.

---

## License

MIT

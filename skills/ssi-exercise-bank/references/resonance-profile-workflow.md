# Resonance Profile Workflow — pulling what resonates

This is the supporting job of the skill. Run it only when the user explicitly asks to pull, refresh, aggregate, or update the resonance profile from saved/liked social content. The goal is to keep `assets/resonance-profile.md` current so worksheets speak in the language the audience already responds to.

The profile is **brand-level** — one evolving taste profile built from what Dr. Juna saves — not per-end-user. It shapes the *wrapping* of worksheets (hooks, metaphors, examples, emotional vocabulary), never the underlying mechanism.

## What "resonance" means here

When someone saves or likes a piece of content, they're voting for something — a phrasing, a feeling, a reframe, an aesthetic. Aggregated across many saves, patterns emerge: recurring themes, metaphors that keep landing, the emotional register that pulls, specific turns of phrase. That pattern is the resonance profile. We extract it and let it inform how worksheets sound.

## Browser pull with Claude in Chrome

Saved/liked collections live behind each platform's login and have no clean export, so we read them in the browser. Load the Chrome tools first (one ToolSearch call for the core set: `tabs_context_mcp`, `navigate`, `computer`, `read_page`, `tabs_create_mcp`, plus `get_page_text`).

**Prerequisites — tell the user up front:**

- They must be **logged in** to each platform in the Chrome the extension controls.  
- The relevant sites need **permission granted** in the Claude in Chrome extension.  
- This is inherently fragile: platforms restructure their saved/likes pages often, and infinite-scroll/lazy-loading means you'll capture a slice, not necessarily everything. Set that expectation.

**Where to look:**

- **Instagram** — Saved collections: `instagram.com/[username]/saved/`. Also recent likes if accessible.  
- **TikTok** — Favorites and Liked on the profile (the bookmark and heart tabs).  
- **YouTube** — Liked videos (`youtube.com/playlist?list=LL`) and saved playlists.  
- Any others the user names.

**Per item, capture what loads:**

- The core quote / caption text / on-screen text.  
- The creator/handle (attribution and to spot who resonates).  
- The central idea or reframe in one line.  
- The emotional register (calming? fierce? tender? funny?).  
- A link where available.

Read visible text with `read_page`/`get_page_text`; scroll with `computer` to load more; screenshot when text extraction misses on-image words. Don't click anything that could trigger a modal/dialog (it freezes the extension). Work through a reasonable batch — you don't need every item to find the pattern.

**Degrade gracefully.** If a platform won't load, a page structure has changed, or login isn't active, don't stall or keep retrying past 2–3 attempts. Report what you got, and invite the user to paste links, screenshots, or quotes for anything you couldn't reach. Manual paste is a perfectly good fallback and sometimes faster.

## Distill, don't dump

Raw saves are not the profile. Read across the batch and synthesize:

- **Recurring themes** — what subjects keep showing up (e.g., nervous-system regulation, "you're not behind," maternal guilt, permission to rest).  
- **Metaphors & images** that recur and land.  
- **Phrasings & sentence shapes** — actual turns of phrase worth echoing (paraphrase; don't lift copyrighted lines verbatim into published worksheets).  
- **Emotional register** — the dominant tones.  
- **Values** underneath — what the saved content keeps affirming.  
- **Creators** who resonate (useful signal, kept private).

## Update the living profile

Open `assets/resonance-profile.md` and **append and refine** — this is a history that accumulates, like the content skill's living files. Add a dated entry summarizing this pull, then fold new patterns into the running synthesis at the top. Don't overwrite past insight; strengthen it. Note how many items informed the update and which platforms, so the profile's confidence is legible.

Then tell the user what changed and how it will show up in future worksheets.

---

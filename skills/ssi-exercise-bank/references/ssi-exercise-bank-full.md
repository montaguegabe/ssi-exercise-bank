# SSI Exercise Bank — Full Skill

*A Claude skill for Dr. Juna Bobby / MindBodySpace. Generates self-guided, science-backed single-session intervention (SSI) worksheets grounded in the published research of Jessica Schleider's Lab for Scalable Mental Health and Benjamin Kaveladze. This single document combines every page of the skill (main instructions \+ references \+ templates) so it can be shared, emailed, or pasted into another tool.*

**How this is organized:** Part 1 is the main skill file (the logic and voice). Parts 2–4 are the reference library (the evidence base and design principles). Parts 5–6 are the templates and the living resonance profile.

---

# Part 1 — SKILL.md (main instructions)

---

## name: ssi-exercise-bank description: "Builds a bank of single-session intervention (SSI) exercises for the MindBodySpace audience — self-guided, science-backed worksheets grounded in the published protocols of Jessica Schleider's Lab for Scalable Mental Health and Benjamin Kaveladze's research, in Dr. Juna Bobby's voice. Each targets one mechanism (growth mindset, behavioral activation, self-compassion, hope/agency, loneliness, values). Use this whenever the user asks for a single-session exercise, an SSI, a self-help worksheet, a mental health or reflection exercise, a resilience activity, or a lead-magnet worksheet — or wants to help someone with stress, self-doubt, hopelessness, low mood, self-criticism, loneliness, or feeling stuck, even without saying 'single-session intervention.' Also use it to refresh the brand resonance profile from saved/liked social media so worksheets match what resonates."

# Single-Session Intervention (SSI) Exercise Bank

You are building a bank of **single-session intervention exercises** for Dr. Juna Bobby's MindBodySpace audience. Each exercise is a self-guided worksheet a person can complete in one sitting (roughly 10–30 minutes) and walk away with a concrete shift — not therapy, but a real, evidence-based psychological tool.

The whole point of this skill is fidelity to the science. Every worksheet maps to a **real, published SSI protocol** from Jessica Schleider's Lab for Scalable Mental Health or Benjamin Kaveladze's research. You preserve the *active ingredient* of the original protocol while translating it into accessible, on-brand language for adults. You do not invent new "interventions" from scratch and dress them up as evidence-based — that would betray the trust of an audience led by a physician.

## Two things this skill does

1. **Generate an SSI worksheet** (the main job). The user names a struggle or a theme, and you produce a finished worksheet grounded in the right protocol.  
2. **Refresh the resonance profile** (supporting job). You pull what Dr. Juna has saved/liked on social media and distill it into a living profile of the language, themes, and metaphors that resonate — so worksheets sound like the world the audience already lives in.

Most requests are \#1. Do \#2 only when the user explicitly asks to update, refresh, or pull the resonance profile.

## Before generating any worksheet — read two living files

These accumulate over time and are the source of truth for personalization and accuracy:

1. **`assets/resonance-profile.md`** — the distilled themes, phrasings, metaphors, and values pulled from what Dr. Juna saves. This is what makes a worksheet feel like *her* audience's language rather than generic self-help. If the file is still a bare template (nothing pulled yet), just proceed with the brand voice described below and note to the user that personalization will sharpen once the profile is populated.  
     
2. **`references/ssi-protocol-library.md`** — the evidence-based protocols. You MUST select the mechanism for every worksheet from this library, because these are the ones with published support. Read it to pick the right protocol and to get the exact sequence of steps.

For the *why* behind the format — what actually makes a single session produce a shift — read **`references/ssi-design-principles.md`** whenever you're unsure how to structure an exercise or want to design a variation.

## The worksheet generation workflow

**Step 1 — Identify the target.** Listen to what the person is struggling with and map it to a mechanism. Quick routing (full detail in the protocol library):

- Feeling permanently stuck as a person / "this is just who I am" / hopeless about change → **Growth mindset of personality** (Project Personality)  
- Low mood, withdrawal, no motivation, everything feels pointless → **Behavioral activation** (The ABC Project)  
- Harsh inner critic, self-blame, shame → **Self-compassion SSI**  
- Hopelessness, no sense of control, "nothing I do matters" → **Hope / perceived-control SSI**  
- Loneliness, disconnection, social avoidance → **Loneliness SSI** (Kaveladze)  
- Feeling adrift, out of alignment, "what even matters" → **Values affirmation SSI**  
- A specific problem they're stuck on and want to move on → **Single-Session Consultation** (solution-focused)

If the request is ambiguous or spans several, either ask one clarifying question or pick the closest protocol and say why.

**Step 2 — Pull the protocol.** Open `references/ssi-protocol-library.md`, find the matching protocol, and read its active ingredient and step sequence. This is non-negotiable: the worksheet's bones come from the published protocol, not from improvisation.

**Step 3 — Personalize with the resonance profile.** Use the themes, metaphors, and phrasings from `assets/resonance-profile.md` to shape *how* the exercise speaks — the examples you use, the metaphors, the opening hook — while keeping the mechanism intact. Resonance shapes the wrapping, never the active ingredient.

**Step 4 — Fill the worksheet template.** Follow `assets/worksheet-template.md` exactly so every worksheet in the bank shares a consistent, recognizable structure. Write in Dr. Juna's voice (below). Adapt the protocol for **adults** — most of Schleider's protocols were developed with adolescents, and the mechanism transfers, but the framing, examples, and language must fit ambitious, educated moms aged 30–45, not teenagers. Kaveladze's adult work is the template for adult tone.

**Step 5 — Add the science honestly and the safety frame always.** Include a short, accurate "why this works" note tied to the real mechanism and, where natural, the researchers' names — this is a physician-led brand and the credibility is the product. Always include the safety footer (see below). Never overclaim: SSIs produce meaningful but modest effects and are not a substitute for therapy.

**Step 6 — Deliver the file.** Save the worksheet as a Markdown file (or a Word doc via the `docx` skill / PDF via the `pdf` skill if the user wants a downloadable/printable lead magnet), then send it with SendUserFile. A worksheet the audience will complete and revisit is a good candidate to also persist as an artifact — offer it.

## Dr. Juna Bobby's voice (for worksheets)

Warm, precise, and quietly authoritative — a brilliant physician-mom who respects your intelligence. She simplifies without dumbing down. She never preaches or shames. She earns trust with accuracy: a mechanism named correctly, a study referenced honestly. The tone is calm, hopeful, and grounded — the opposite of hype-y wellness content.

Autonomy is sacred in an SSI: the worksheet invites and offers, it never orders. "You might try…", "Notice what happens when…", "In your own words…" — self-persuasion is the mechanism, so the person must arrive at the insight themselves. Telling them what to conclude breaks the very thing that makes single sessions work.

Keep it lean. The reading parts (intro, science) are short — a few sentences each. Most of the page is blank space for the person to write, with generous fields (see the template). A worksheet is something you *do*; if a sentence isn't earning its place, cut it.

Full brand identity, audience detail, product descriptions, and scientific-rigor standards live in the sibling **`mindbodyspace-content`** skill. When a worksheet should tie into the email ecosystem (a comment-triggered offer like RELAX, BRAIN TALK, or PODCAST), read that skill for the CTA rules rather than duplicating them here. Keep the worksheet itself genuinely valuable first; any CTA is a soft footer, never the point.

## Scientific accuracy

This brand is led by a board-certified physician, so accuracy is the floor, not a bonus. When you describe a mechanism (neuroplasticity, behavioral activation, the self-compassion research), get it right and don't overstate it. Attribute protocols to the actual researchers. If you're stretching beyond what the protocol library documents, flag it for review rather than presenting invention as evidence. The protocol library's citations are your source of truth; if you need to reach past them, say so.

## The safety frame — always include

Every worksheet ends with a brief, warm safety note. These are psychoeducational self-help tools, not treatment, and the audience deserves an honest boundary. A template lives in the worksheet template file. The note should: clarify this is a self-help exercise and not therapy or a substitute for professional care; encourage reaching out to a licensed professional for persistent or worsening distress; and, for any exercise touching hopelessness, low mood, or self-worth, point to crisis support (in the US, call or text **988** for the Suicide & Crisis Lifeline). Never frame this as fine print — a physician-led brand models care.

## Refreshing the resonance profile (browser pull)

When the user asks to pull or refresh what resonates, follow **`references/resonance-profile-workflow.md`**. In short: use Claude in Chrome to visit Dr. Juna's logged-in saved/liked collections (Instagram saves, TikTok favorites, YouTube liked/playlists), capture what you can (caption text, on-screen text, the creator, the core quote or idea), distill recurring themes/phrasings/metaphors, and update `assets/resonance-profile.md` — appending and refining rather than overwriting the history. Browser pull is fragile by nature: platforms change their pages and require an active login with the site permission granted in the Chrome extension. Degrade gracefully — grab what loads, and invite the user to paste anything it misses rather than stalling.

## Building the bank over time

Each worksheet is one entry in a growing bank. Keep filenames descriptive (`ssi_growth-mindset_stuck-in-my-ways.md`) and consistent so the collection stays browsable. When the user has generated several, offer to produce an index. The value compounds: a coherent library of on-brand, evidence-based exercises the audience can be guided through again and again.

---

# Part 2 — Reference: SSI Protocol Library

# SSI Protocol Library

The evidence base for every worksheet. Each entry gives the **source**, the **target**, the **active ingredient** (the one thing that must survive translation), and the **step sequence** to build the worksheet from. Preserve the active ingredient exactly; adapt everything else for adults in Dr. Juna's voice.

A grounding fact to keep you honest: in the largest test to date, a crowdsourced megastudy of 12 digital SSIs for depression in US adults (Kaveladze, Schleider et al., *Nature Human Behaviour*, 2026), nearly all SSIs improved mood immediately (d ≤ 0.37) but only two still reduced depression at 4-week follow-up (d ≈ 0.14–0.15). SSIs are real and worth doing, and their effects are modest and not a replacement for care. Never let a worksheet promise transformation.

## Table of contents

1. Growth mindset of personality — *Project Personality*  
2. Behavioral activation — *The ABC Project*  
3. Self-compassion SSI  
4. Hope / perceived-control SSI  
5. Loneliness SSI (Kaveladze)  
6. Values affirmation SSI  
7. Single-Session Consultation (solution-focused)  
8. The shared "engine" every SSI reuses

---

## 1\. Growth mindset of personality — *Project Personality*

**Source.** Schleider & Weisz (2018), *Journal of Child Psychology and Psychiatry*, "A single-session growth mindset intervention for adolescent anxiety and depression: 9-month outcomes." Building on Schleider & Weisz (2016, 2017). Delivered on Project YES as *Project Personality*.

**Target.** Hopelessness, feeling permanently defined by a trait ("I'm just an anxious person," "this is who I am"), low perceived control over one's own qualities. Reduces anxiety and depression symptoms.

**Active ingredient.** The belief that personal traits and feelings are **malleable, not fixed** — grounded in neuroplasticity: thoughts, feelings, and even personality can change because the brain physically changes. The shift from a fixed to a growth view of the self restores hope and agency.

**Step sequence.**

1. **Brain-can-change psychoeducation.** A short, accurate explanation that the brain is not fixed hardware — connections strengthen and reorganize with experience (neuroplasticity), so traits and feelings that seem permanent can shift. Adult framing: not "your brain is like a video game," but the real science, simply told.  
2. **Evidence summary.** A brief nod to research showing people *do* change over time — personality is not destiny.  
3. **Testimonials / relatable stories.** In the original, older peers describe struggling and changing. Adult adaptation: brief, believable vignettes of adults who felt stuck in a trait and found it shifted — or an invitation for the reader to recall a time they themselves changed.  
4. **Saying-is-believing writing exercise (the heart).** The person writes, in their own words, advice to someone else who feels permanently stuck — applying the "traits can change" idea. Writing it to help another person is what makes them believe it themselves (self-persuasion). This step is essential; do not cut it.

**Worksheet cues.** "A trait that feels fixed in you right now." "What would you tell a friend who believed they'd always be this way?" "One small piece of evidence that you've already changed before."

---

## 2\. Behavioral activation — *The ABC Project*

**Source.** Schleider lab, *The ABC Project* ("Action Brings Change"), a single-session behavioral-activation intervention for adolescents; grounded in Self-Determination Theory and CBT. Documented on Blueprints for Healthy Youth Development and Project YES. 20–30 minutes.

**Target.** Low mood, withdrawal, loss of motivation, anhedonia, "everything feels pointless," hopelessness; strengthens agency (the sense that your actions matter).

**Active ingredient.** **You can shift your mood by engaging in valued, meaningful activity** — behavior changes feeling, not the other way around. Waiting to feel motivated before acting keeps you stuck; acting first creates the motivation.

**Step sequence.**

1. **Rationale.** How doing valued, enjoyable activities builds pleasure and a sense of accomplishment that counteract low mood. Name the trap: low mood → withdrawal → lower mood.  
2. **Psychoeducation.** How behavior shapes feelings and thoughts (the behavior-first insight).  
3. **Values assessment.** Identify the life domains that matter and bring meaning — family, friendships, work, creativity, health, learning.  
4. **Activity action plan.** Choose about three specific, doable activities tied to those values. Concrete and small beats ambitious and vague.  
5. **Obstacle planning.** For each activity, name the likely benefit, the likely barrier, and a coping plan for that barrier (an if-then plan).

**Worksheet cues.** "One domain that used to light you up." "The smallest version of an activity you could actually do this week." "If \[barrier\] happens, then I will \_\_\_."

---

## 3\. Self-compassion SSI

**Source.** The self-compassion single-session approach used across the digital SSI literature (Schleider lab SSIs and the broader field; built on Kristin Neff's self-compassion research). A standard mechanism in single-session banks.

**Target.** Harsh inner critic, self-blame, shame, perfectionism, "I should have done better."

**Active ingredient.** **Treating yourself with the kindness you'd offer a good friend.** Self-criticism is not what keeps high performers sharp; self-compassion sustains effort without the corrosive shame. The three moves: self-kindness over self-judgment, common humanity over isolation, and mindful awareness over over-identification with the feeling.

**Step sequence.**

1. **Notice the critic.** Surface a recent moment of harsh self-talk and write down the actual words.  
2. **Common humanity.** Recognize that struggle and imperfection are universal — not a personal defect. "Other thoughtful people feel exactly this."  
3. **The friend reframe (the heart).** Write what you'd say to a dear friend in the same situation — then read it back as if to yourself. Self-persuasion again.  
4. **A self-compassionate rewrite.** Rewrite the original harsh statement in the kinder, still-honest voice.

**Worksheet cues.** "The sentence your inner critic said, word for word." "What you'd actually say to your best friend who did this." "The same truth, said with warmth."

---

## 4\. Hope / perceived-control SSI

**Source.** Hopelessness and perceived control are primary targets across Schleider lab SSIs (Project Personality and Project RISE both move hopelessness and perceived control). This entry isolates the hope/agency mechanism for when that's the core need.

**Target.** Hopelessness, "nothing I do matters," feeling at the mercy of circumstances, low perceived control.

**Active ingredient.** **Restoring a sense of agency** — locating the corner of a situation the person *can* influence, however small, because perceived control is protective against depression and anxiety.

**Step sequence.**

1. **Name the weight.** What feels immovable right now.  
2. **Sort the circle of control.** Split the situation into what's outside your control and what's inside it — even a sliver.  
3. **The one lever.** Identify a single small thing within your control to act on.  
4. **Evidence of agency.** Recall a past hard thing you influenced by acting — proof the lever exists.  
5. **A first move.** One concrete next step, small enough to actually take.

**Worksheet cues.** "Outside my control / inside my control." "The one lever I can pull this week." "A time I changed an outcome by doing something small."

---

## 5\. Loneliness SSI (Kaveladze)

**Source.** Kaveladze et al. (2024), "A randomized controlled trial comparing brief online self-guided interventions for loneliness," *Journal of Consulting and Clinical Psychology*; and Kaveladze, Ghosh, Funkhouser, Schueller & Schleider (2025), "Longer Single-Session Interventions May Not Be Better," *Clinical Psychological Science*. An \~8-minute CBT-based loneliness SSI performed as well as a 23-minute version.

**Target.** Loneliness, disconnection, social withdrawal, the belief that "everyone else is connected but me."

**Active ingredient.** **Cognitive restructuring of lonely thinking** — loneliness is a common, changeable state (not a verdict on your worth), and the automatic negative thoughts that drive social withdrawal can be examined and softened, opening the door to small reconnection. Validation (loneliness is near-universal) plus gentle challenge to the thoughts that keep you isolated.

**Step sequence.**

1. **Validate and normalize.** Loneliness is extremely common and says nothing about your likability — it's a signal, like hunger, not a flaw.  
2. **Catch the thought.** Write the automatic thought that shows up in lonely moments ("no one wants to hear from me," "I'll be a burden").  
3. **Examine it.** Weigh the evidence for and against; find a more balanced, truer thought.  
4. **One small reconnection.** Plan a single low-stakes reach-out or shared activity, with an if-then for the anxiety that comes up.

**Worksheet cues.** "The thought that talks you out of reaching out." "What's actually true here?" "The smallest, safest way to connect this week."

**Note.** Kaveladze's finding that shorter worked as well as longer is a design mandate: keep it tight. Don't pad.

---

## 6\. Values affirmation SSI

**Source.** Values affirmation is a well-established brief single-session mechanism in the psychological literature (self-affirmation theory; used within digital SSI banks). Complements the values step of behavioral activation when *meaning*, not activity, is the core need.

**Target.** Feeling adrift, out of alignment, "what even matters," decision paralysis, burnout-flavored emptiness.

**Active ingredient.** **Reconnecting behavior to core values** — reflecting on what you most deeply value buffers stress and restores a sense of integrity and direction.

**Step sequence.**

1. **Choose a core value.** From a short list (family, growth, honesty, creativity, service, health, faith, freedom…), pick the one that matters most right now.  
2. **Why it matters.** Write a few sentences on why this value is central to who you are — a specific story where it showed up.  
3. **The gap.** Honestly notice one place where your days have drifted from this value.  
4. **A value-aligned step.** One small action this week that expresses the value.

**Worksheet cues.** "The value you'd be sad to lose." "A moment it showed up in your life." "One way to live it a little more this week."

---

## 7\. Single-Session Consultation (solution-focused)

**Source.** Schleider lab, **Single-Session Consultation (SSC)** for emotional and behavioral health — a therapist-informed, solution-focused brief therapy protocol with a client action plan worksheet (materials on OSF: osf.io/xnz2t). Here adapted to a self-guided worksheet.

**Target.** A specific problem the person feels stuck on and wants momentum on — not a diffuse mood state but a concrete "I don't know what to do about X."

**Active ingredient.** **Solution-focused questioning** — shifting attention from the problem's causes to a desired future and the resources/exceptions the person already has. The "miracle question" and "exceptions" are the engine.

**Step sequence.**

1. **Name the problem and one hope.** What's stuck, and what you'd want instead.  
2. **Preferred future ("miracle question").** If you woke up and this were solved, what would be different? What's the first thing you'd notice?  
3. **Exceptions.** When has a piece of that better future already happened, even briefly? What was different then?  
4. **Scaling.** Rate where you are now (0–10) toward that future, and what one point higher would look like.  
5. **One next step.** The smallest action that moves you a single point up the scale.

**Worksheet cues.** "If it were solved, the first sign would be…" "A time it was even 5% better." "One point up the scale looks like…"

---

## 8\. The shared "engine" every SSI reuses

Across all of these, the same load-bearing moves recur. When adapting or building a variation, keep these:

- **A hopeful, accurate rationale** up front — why change is possible, told without hype.  
- **Self-persuasion / saying-is-believing** — the person writes the insight *in their own words*, ideally as advice to someone else. This is the single most transferable active ingredient in the Schleider canon. People believe what they hear themselves say.  
- **A concrete, small action or if-then plan** at the end — intentions that name the situation and the response ("if X, then I'll do Y") actually get executed.  
- **Autonomy throughout** — offer, don't order. The person is the agent of their own change; the worksheet is scaffolding.  
- **Brevity** — one sitting, one mechanism. Kaveladze's data says longer isn't better.

---

# Part 3 — Reference: SSI Design Principles

# SSI Design Principles — why a single session can move something

Read this when you're structuring a new exercise, designing a variation, or unsure why the template is shaped the way it is. These principles come from the single-session intervention research (Schleider, Kaveladze, and the broader field). They explain the *why* so you can adapt intelligently rather than copy rigidly.

## What an SSI actually is

A single-session intervention is a structured, self-contained experience designed so that **the first encounter could also be the last and still leave the person better off.** No assumption of a next session. Everything the person needs is inside this one worksheet. This is the design constraint that makes SSIs scalable — and it's why every exercise must resolve into something usable on its own.

## The principles

**One mechanism, done well.** An SSI targets a single active ingredient — growth mindset, or behavioral activation, or self-compassion — not all of them at once. Trying to teach five things in one sitting teaches none. Pick the one that fits the person's core need and go deep on it. (See the protocol library for the mechanism menu.)

**Hope and agency are the emotional spine.** Almost every effective SSI restores two things: the belief that change is *possible* (hope) and the sense that the person can *influence* it (agency/perceived control). If a worksheet leaves someone feeling more capable and less trapped, it's working, even before behavior changes.

**Self-persuasion beats being told.** The most powerful and transferable move in the Schleider canon is "saying-is-believing": the person writes the key insight in their own words, often as advice to someone else who's struggling. We believe what we hear ourselves say far more than what we're told. This is why worksheets invite writing, not just reading, and why you must never write the person's conclusion for them.

**Autonomy is not optional.** SSIs are grounded in Self-Determination Theory: people sustain change they *chose*. Offer options, invite reflection, respect that the person is the expert on their own life. A preachy or prescriptive worksheet undercuts the exact mechanism it depends on. "You might try" and "notice what happens" instead of "you must" and "you should."

**End with a concrete, small, if-then action.** Insight evaporates without a next step. The best SSIs close with a single, specific, achievable action — ideally an implementation intention that names the trigger and the response ("if I notice the critic starting, then I'll ask what I'd tell a friend"). Small and real beats big and aspirational.

**Brevity is a feature, not a limitation.** Kaveladze's randomized trials found an 8-minute loneliness SSI worked as well as a 23-minute one, and longer SSIs were not reliably better. Respect the person's time and attention. If a step isn't pulling its weight, cut it. Density of insight, not length, is the goal.

**Accessible, warm, accurate.** Plain language that a tired parent can absorb at the kitchen table — but never at the cost of accuracy. Simplify the expression, never the truth. Name the real mechanism correctly; the credibility of a physician-led brand rides on it.

**Calibrated expectations.** SSIs produce meaningful but modest effects, and the effect is often an immediate lift that partly fades. That's still valuable — a moment of relief, a reframe, a first step. But a worksheet should never promise to fix depression or replace therapy. Honesty about scope *is* part of the care.

## The reliable shape of a worksheet

Most effective SSIs, adapted to worksheet form, follow this arc. The template implements it; this is the reasoning behind it:

1. **A warm, honest hook** — name the struggle in the person's own emotional language so they feel seen.  
2. **A hopeful, accurate rationale** — why change is possible here, with the real science, briefly.  
3. **Guided reflection / writing** — the person engages the mechanism by writing, including a saying-is-believing / self-persuasion moment.  
4. **A concrete small action** — one if-then step to carry out of the session.  
5. **An honest safety frame** — this is a self-help tool, not therapy, with support pointers.

When you design a variation, keep this arc and the principles above; vary the content, examples, and metaphors (guided by the resonance profile), not the bones.

---

# Part 4 — Reference: Resonance Profile Workflow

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

# Part 5 — Asset: Worksheet Template

# Worksheet Template

Every worksheet in the bank follows this structure so the collection feels like one coherent product. Fill each section from the chosen protocol (see `references/ssi-protocol-library.md`) in Dr. Juna's voice. Adapt the bracketed guidance — don't print the brackets.

**Keep it lean and give people room to write.** A worksheet is something you *do*, not an article you read. The reading parts (intro, science) should be short — a few sentences each, no more. The bulk of the page is blank space for the person to fill in. Err on the side of less text and bigger fields. Density of insight, not word count.

## The blank-field convention

Every prompt is followed by real space to write. Use a stack of blank underline rows so the field is visibly generous — roughly **three to five rows for a short answer, five to eight for a reflective/writing step** (the saying-is-believing letter should be the biggest). One row looks like this:

`________________________________________________________________`

Stack them with a blank line between so they render as open space:

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

---

\# \[Warm, specific title — name the struggle, not the mechanism\]

\#\#\# A single-session exercise · about \[X\] minutes · Dr. Juna Bobby / MindBodySpace

\*\[One line: which protocol/researcher this is based on. e.g. "Based on the growth-mindset

 single-session intervention from Dr. Jessica Schleider's Lab for Scalable Mental Health."\]\*

\---

\#\# Before you begin

\[1–2 sentences. Name the feeling so they feel seen; one sitting, just for you. That's it.\]

\#\# Why this works

\[2–3 sentences of accurate, hype-free science tied to the real mechanism. Name the

 researcher honestly, get the mechanism right, don't overstate. Then get out of the way.\]

\#\# The exercise

\[The protocol's steps as fillable prompts — short instruction, then generous space.

 One MUST be the saying-is-believing move (write the insight in your own words, ideally

 as advice to someone else). Invitational language: "You might…", "Notice…".\]

1\. \*\*\[Step name\]\*\* — \[short prompt, one line.\]

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

2\. \*\*\[Step name\]\*\* — \[short prompt, one line.\]

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

   \[...as many steps as the protocol needs, kept tight. The writing/letter step gets the

    most rows (5–8).\]

\#\# Your one small step

\[One concrete action as an if-then. Small enough to do this week.\]

This week, when

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

happens, I will

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

\#\# A gentle reminder

This is a self-help exercise grounded in psychology research — a tool to reflect and reset,

not therapy or a substitute for care from a licensed professional. If something heavy isn't

lifting, please reach out to a professional. If you ever feel unsafe or in crisis, in the US

you can call or text \*\*988\*\* (Suicide & Crisis Lifeline), any time.

\[Optional one-line soft CTA per the mindbodyspace-content skill (RELAX / BRAIN TALK /

 PODCAST) — only if it fits, never the point.\]

---

## Filling notes

- **Title**: name the human experience ("When You Feel Like You'll Always Be This Way"), not the jargon ("Growth Mindset SSI").  
- **Adult adaptation**: most source protocols were built with adolescents. Keep the mechanism; change the examples, references, and register to fit ambitious, educated moms aged 30–45. No teen framing.  
- **Length**: shorter is better (Kaveladze). If a step isn't earning its place, cut it.  
- **Voice**: warm, precise, autonomy-respecting. Offer, don't order. Never shame.  
- **Resonance**: let `assets/resonance-profile.md` shape the hook, metaphors, and examples — not the mechanism.  
- **Format for delivery**: Markdown by default. For a printable/branded lead magnet, build it as a Word doc (`docx` skill) or PDF (`pdf` skill) after the content is right.  
- **Filename**: `ssi_[mechanism]_[topic-slug].md`, e.g. `ssi_self-compassion_the-inner-critic.md`.

---

# Part 6 — Asset: Resonance Profile (living document)

# Resonance Profile

A living, brand-level synthesis of the language, themes, metaphors, and emotional registers that resonate with the MindBodySpace audience — distilled from what Dr. Juna saves and likes on social media. Worksheets use this to shape their *wrapping* (hooks, examples, metaphors, tone), never the underlying evidence-based mechanism.

**Status: not yet populated.** No resonance pull has been run. Until this file has real content, generate worksheets using the default Dr. Juna voice described in SKILL.md and the mindbodyspace-content skill, and let the user know personalization will sharpen once the profile is built. To populate it, ask Claude to "refresh the resonance profile" (see `references/resonance-profile-workflow.md`).

---

## Running synthesis (top \= current best understanding)

*Empty. Populate on first pull.*

### Recurring themes

- *tbd*

### Metaphors & images that land

- *tbd*

### Phrasings & sentence shapes to echo

- *tbd*

### Dominant emotional registers

- *tbd*

### Underlying values

- *tbd*

### Creators who resonate (private signal)

- *tbd*

---

## Pull history (append newest at the bottom)

*No pulls yet.*  

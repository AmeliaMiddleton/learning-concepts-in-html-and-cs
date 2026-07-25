# Lesson 1: How the Web Is Read

Part 1 of the Accessible HTML & CSS course. This file is the complete lesson: read
it, teach from it, or listen to it — the script below works as pure audio.

Files in this lesson:

- [index.html — the correct, accessible page](index.html)
- [common-mistakes.html — the deliberately wrong version, clearly labeled](common-mistakes.html)

---

## 1. Goal

By the end of this lesson, a viewer can create a complete, valid, screen-reader-friendly
web page from five pieces — doctype, `lang`, charset, `title`, and `body` — and can
explain what a screen reader announces for each one.

## 2. Talking points

- The web is *read*, not just seen. Browsers read your HTML aloud through screen
  readers, out through braille displays, into search engines, and into reading modes.
  HTML is a script for all of them — write it for the reader, not just the eyeball.
- The five pieces of every page, and what each one does for a listener:
  - **Doctype** — "this is modern HTML"; without it the browser guesses (quirks mode).
  - **`<html lang="en">`** — picks the screen reader's voice and pronunciation. One
    attribute, biggest cheap win on the whole page.
  - **`<meta charset="utf-8">`** — characters don't turn to garbage (which would be
    read aloud *as garbage*).
  - **`<title>`** — the first thing announced when the page opens. No title = the
    screen reader reads the file name. "index dot H T M L."
  - **`<body>`** — the actual content. Real paragraphs in `<p>`, a real heading in
    `<h1>`.
- The common wrong way (and why good people do it): the page *looks* identical with
  none of the above. Every mistake in `common-mistakes.html` is invisible to the eye.
  People don't skip `lang` out of laziness — they skip it because nothing *visible*
  breaks. Looking fine is the only test most tutorials teach. It's not the finish line.
- Curb-cut effect: `title` helps screen readers *and* your browser tabs, bookmarks,
  and search results. `lang` helps voices *and* translation tools and spellcheck.
  Nothing you did today was "extra work for accessibility" — it was just correct HTML.
- No images, no styling, and this is still a complete professional page — which means
  a blind author can produce a fully valid website end to end, today, with zero help.

## 3. Live run-of-show board

| Segment | ~Time | On-screen title card | Becomes a short? |
|---|---|---|---|
| Cold open: "Your web page is being read aloud right now" | 2 min | THE WEB IS READ, NOT SEEN | Yes — hook short (60s+) |
| Transparency beat: what this series is | 2 min | HUMAN + AI, IN PUBLIC | Yes — series-explainer short (15–25s) |
| Build the correct page, five pieces, live | 8 min | 5 PIECES OF EVERY PAGE | Yes — teach short (60–75s) |
| Screen reader reads the GOOD page | 4 min | HEAR IT DONE RIGHT | Clips into the compare short |
| Screen reader reads the BAD page | 5 min | HEAR IT DONE WRONG | Yes — compare short (60–75s), strongest clip of the night |
| Why good people write the bad page | 3 min | LOOKING FINE ISN'T THE FINISH LINE | Yes — myth-bust short (15–25s) |
| Q&A with chat | 5–10 min | ASK ME ANYTHING A11Y | Maybe — best question becomes a short |
| Teaser: next lesson | 1 min | NEXT: HEADINGS | Yes — always record this teaser |

## 4. Script (dual-purpose: live and podcast)

Read this straight through and it is the podcast episode. Perform the bracketed
`[SHOW: …]` cues and it is the live. Square brackets are never read aloud.

---

Hey, I'm Amelia — welcome to lesson one of Accessible HTML and CSS, the course where
we learn to build the web for everyone who uses it, not just everyone who sees it.

Here's the idea this whole course stands on. Right now, somewhere, a web page is
being read out loud. Not by a person — by a screen reader: software that blind and
low-vision people use to hear the web instead of look at it. It reads the page top
to bottom, announces what things are — "heading," "link," "button" — and lets the
listener jump around: next heading, next link, skip to the main content. For
millions of people, that voice *is* the web.

And here's what most tutorials never tell you: when you write HTML, you are writing
the script that voice performs. Write a good script, and your page makes perfect
sense with your eyes closed. Write a sloppy one, and the same page — a page that
*looks* completely fine — becomes a wall of noise.

Quick pause for honesty, because it's a promise of this series. One: I'm building
this course with an AI assistant, in public. When the AI helps, I'll show you. When
it gets something wrong — or when I do — I'll correct it on the record, in the
videos and in the course files, so you can learn to use AI with judgment instead of
blind trust. Two: everything lives in a public repository — a public folder of files
on GitHub — that you can read, watch change over time, and even fix. And three:
whatever AI you use won't behave exactly like mine, because these tools change
fast. Steal my process, not my prompts.

[SHOW: the repository page on screen, scroll slowly through the lesson folders]

Okay. Let's build the smallest correct web page on the internet. Five pieces. I'll
name each piece, then tell you what it does for the person listening to your page.

[SHOW: empty VS Code editor, screen reader on, volume audible to stream]

Piece one: the doctype. The very first line of every page, spelled: angle bracket,
exclamation mark, the word DOCTYPE in capitals, a space, the word html, close
bracket. It means: "browser, this is modern HTML — use the modern rules." Leave it
out and browsers fall back to a compatibility mode from the nineteen-nineties
called quirks mode, where layout and assistive technology get less predictable.
One line, typed once, never thought about again.

Piece two, and this is my favorite because it's the cheapest accessibility win in
all of web development: the html tag with a language attribute. It's spelled: html,
space, lang, equals sign, and a short language code in quotes — "en" for English,
"es" for Spanish. That attribute tells the screen reader which *voice* to use.
Without it, English text can get read with another language's pronunciation rules —
imagine every word of your page pronounced like it's French. One attribute. Whole
page fixed.

Piece three lives in the head of the page — the part that describes the page rather
than showing content. It's a meta tag, spelled: meta, space, charset, equals,
"utf-8". It means "here's how my characters are encoded," and it's why accents,
apostrophes, emoji, and other alphabets don't turn into garbage symbols. And
remember — anything that turns to garbage on screen gets read aloud *as garbage*.

Piece four, also in the head: the title. An opening title tag, some words, a
closing title tag. Here's why it matters more than almost anyone realizes: the
title is the *first thing a screen reader announces* when a page opens. It's the
handshake. It's also your browser tab label, your bookmark name, and your search
result headline — that's the curb-cut effect, by the way: the accessible choice
helping everybody at once. Skip the title, and the screen reader introduces your
page by its *file name*. Nobody wants to arrive at "index dot H T M L."

And piece five: the body. Everything people actually read goes between an opening
and closing body tag. Tonight ours holds just two things: one h1 — the page's main
heading, the answer to "what is this page?" — and a couple of real paragraphs in p
tags. Real paragraphs matter because screen reader users can step through them one
at a time, like you'd skim with your eyes.

[SHOW: the finished index.html; screen reader reads the page from the top —
title announced, heading announced as "heading level 1", paragraphs read cleanly]

Listen to that again. It announced the title. It said "heading level one" before
the heading — so a listener knows what it *is*, not just what it says. Every
paragraph is a clean step. Eyes closed, that page makes perfect sense.

Now the fun part. I've built the same page the way an enormous amount of the real
web is actually built. Same words. Looks almost identical in a browser. And I want
you to *hear* what happens to it.

[SHOW: common-mistakes.html in the browser next to index.html — visually near-twins]

This version has no doctype, no language attribute, no charset, no title. And the
big bold heading at the top? It isn't a heading. It's a div — a generic, meaningless
box — inflated to *look* like a heading with styling. To your eyes: same page. Now
listen.

[SHOW: screen reader opens common-mistakes.html — file name announced instead of a
title; press H for next heading — "no headings"; content reads as one flat run]

Did you catch all that? It introduced itself as a file name. I pressed H — the key
that jumps to the next heading, the number one way screen reader users navigate —
and it said *there are none*. The heading you can *see* plain as day is invisible
to the person listening, because visually-big is not structurally-a-heading. And
the text pours out in one flat run, because line breaks aren't paragraphs.

Here's the part I need you to really hear, because this course is not about
blaming anyone. Nobody writes that page out of malice. People write it because it
*looks right*, and looking right is the only test they were ever taught to run.
Every single mistake in that file is invisible on screen. That's the trap — and
now you know the way out. From today, "does it look right" gets a partner
question: "does it *read* right?" You have a screen reader now. You can answer
that question yourself, in ten seconds, forever.

So here's where we've landed, and I think it's kind of beautiful: no images, no
styling, no frameworks — and you built a complete, valid, professional web page
that works perfectly with your eyes closed. Which also means a blind author can
build and publish a fully correct website end to end, alone, today. Structure
first. Meaning first. The looks come later, in the CSS lessons — and when they
come, they'll never be allowed to break what you built tonight.

Your homework is one page. Five pieces: doctype, html with lang, charset, a title,
and a body with one h1 and one honest paragraph. Then run your screen reader over
it and hear your own page speak. If you followed the Getting Started guide and
published it — send me the link. I read them, and some of them end up on stream.

Next lesson: headings — why screen reader users navigate by them, why you get one
h1 and one h1 only, why skipping levels is like ripping chapters out of a book, and
the myth-bust of styling text big and bold and calling it a heading. Same time,
same place. The web is read, not seen — now you know how to write for the reader.

---

## 5. On-camera demo steps

Pre-flight (before going live):

1. Screen reader speech routed into the stream audio (test with a listener or a
   recording — viewers must *hear* what you hear).
2. Screen reader speech rate turned DOWN below your daily-driver speed — first-time
   hearers can't parse 400 words per minute.
3. Both files open in tabs; VS Code font zoomed for phone screens; OBS scene ready.
4. `common-mistakes.html` clearly shown as the labeled bad example whenever it's on
   screen (say it out loud each time — clips get watched without context).

The good-page demo (NVDA keys; VoiceOver equivalents in parentheses):

1. Open `index.html` in the browser. The title is announced immediately — call it out.
2. Press `H` (VO: `Control+Option+Cmd+H`) — jumps to the h1, announced as
   "heading level 1." Say: "one keypress, straight to what matters."
3. Arrow down through the paragraphs — each reads as one clean unit.

The bad-page demo:

1. Open `common-mistakes.html`. The announced name is the file name — pause and let
   that land.
2. Press `H` — "no headings." Point at the big bold visible "heading" while it says so.
3. Arrow through the flat text run — no paragraph steps, just a wall.
4. Side-by-side both pages in the browser: visually near-identical. "Every mistake
   on this page is invisible. That's why good people ship it."

## 6. Shorts cut list

| # | Working title | Source | Length | Hook (first 2 seconds) | Payoff / CTA |
|---|---|---|---|---|---|
| 1 | Your website is being read out loud right now | Cold open | 60–75s | "Your website talks. Have you ever heard it?" | Screen reader reads a page; "new lesson every week — follow" |
| 2 | The blind test your website is failing | Bad-page demo | 60–75s | "This page looks fine. Listen to it." | The H-key "no headings" moment; "free course in the description" |
| 3 | The cheapest accessibility win in web dev | lang segment | 15–25s | "One attribute fixes your whole page's voice" | `lang="en"` on screen; "more one-line wins — follow" |
| 4 | Big bold text is NOT a heading | Myth-bust segment | 15–25s | "That heading? It's lying to you." | Visible "heading," H finds nothing; "Lesson 2 goes deeper" |
| 5 | I'm building a course with AI — in public | Transparency beat | 15–25s | "I'm letting an AI help me teach — and showing you its mistakes" | Repo on screen; "watch it evolve — link in bio" |
| 6 | NEXT: your headings are a table of contents | End-of-live teaser | 15–25s | "Screen reader users don't scroll — they jump" | "Lesson 2 drops [day] — follow so you don't miss it" |

Notes: clips 1–2 are the monetizable teach clips (must cross 60s for TikTok Creator
Rewards); 3–6 are reach clips. Burned-in captions on every clip — say on camera, once,
that captions are themselves an accessibility feature. Clip from the pre-record for
clean takes, from the live for energy; pick per clip.

**Lesson 1 only — pre-launch promo batch** (record before the first live, to seed the
account): (a) who I am + what this series is, (b) "why accessible-first" in 20 seconds,
(c) the AI-experiment hook, (d) "watch the repo change in public," (e) launch-date
announcement. Reuse clip 5's framing; each ends with the launch date.

## 7. Interview slot (optional — fill when a guest is available)

Guest for this lesson, ideally: a screen reader user (blind or low-vision).

Suggested questions:

1. When a page opens, what do the first five seconds sound like for you?
2. What's the first thing you do on a brand-new page — headings, search, something else?
3. I'm going to open two versions of the same page — one built right, one built the
   common way. React honestly: what works, what breaks?
4. What's one thing sighted developers assume about screen reader users that's wrong?
5. **Standard adaptation question (asked of every guest, every lesson):** how have you
   had to adapt your setup — tools, settings, workarounds — to use the web or to code?
   What finally worked? *(With consent, answers are added to
   [ADAPTATIONS.md](../../ADAPTATIONS.md), credited or anonymous — guest's choice.)*

Consent and credit checklist (every guest, every time): informed consent recorded
before filming; guest approves their clips before anything is posted; guest chooses
how they're credited (name, handle, or anonymous); guest is compensated; no contact
info or legal names ever committed to this repository.

## 8. Recap

**The web is read, not seen — five honest pieces (doctype, lang, charset, title,
body) make a page that works with your eyes closed.**

---

## Transcript

*After the podcast/video is recorded, the final as-spoken transcript goes here (or
alongside as `transcript.md`). Until then, the script in section 4 serves as the
accurate text version of this lesson — it is written to be read as pure audio.*

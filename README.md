# Learn Accessible HTML & CSS — Screen-Reader First

A free, open course that teaches HTML and CSS the accessible way from the very first
line of code — built in public, with AI, by [Amelia Middleton](https://github.com/AmeliaMiddleton),
and taught live on TikTok and YouTube with a podcast version of every lesson.

**Everything here is designed to work with a screen reader, a keyboard, or voice input —
and to be learnable by blind, low-vision, and motor-impaired students, not just talked
about for them.**

## Why this course exists

Two honest goals, said out loud:

1. **To learn accessibility requirements deeply — by teaching them in public.**
   The best way to really learn something is to explain it, demo it, and be corrected
   in front of an audience.
2. **To learn how to use AI to teach.** This course's materials are being built with an
   AI assistant, in the open. When the AI helps, you'll see it. When it gets something
   wrong, you'll see that too — so you can learn to use AI for your own projects with
   better control than blind trust.

## The transparency promise

This project is an experiment, and we treat you like an adult about it:

- **This material is AI-assisted.** A human (Amelia) directs, reviews, and verifies it,
  but an AI helped write it. That's part of the lesson.
- **This repo will change.** Lessons get revised as we learn. The Git history is part of
  the story — watch it evolve, and feel free to dig through old commits.
- **Mistakes get "correction cuts."** When something we published turns out to be wrong
  (whether the AI or the human got it wrong), older videos get an inserted correction
  explaining what was wrong, why, and the fix. Mistakes are never made on purpose, and
  never silently buried.
- **Your AI won't be my AI.** AI tools change fast. The specific model used here will not
  behave identically to whatever you use later. Copy the *process and judgment* you see
  here — not the exact prompts and outputs.

## The big idea: accessibility is the upgrade, not the chore

You'll hear this a lot: the **curb-cut effect**. Curb cuts were built for wheelchairs,
but they help strollers, bikes, and rolling luggage too. It's the same with code:

- Semantic HTML helps screen readers — *and* search engines, and future maintainers.
- Keyboard and command-line skills help people who can't use a mouse — *and* make every
  developer faster.
- Captions help Deaf viewers — *and* everyone watching with the sound off.

We teach the accessible way as the *better* way, because it is.

## Course map (26 lessons)

### Part 0 — Setup & First Publish
| # | Lesson |
|---|--------|
| 0.1 | An accessible toolchain (that's also just faster) |
| 0.2 | Your first page, live on the internet (git as "the publish button") |

### Part 1 — HTML Foundations
| # | Lesson |
|---|--------|
| 1 | How the web is read |
| 2 | Headings & structure |
| 3 | Text content |
| 4 | Links |
| 5 | Images & media |
| 6 | Page landmarks |
| 7 | Forms |
| 8 | Tables |
| 9 | Buttons vs. links |
| 10 | ARIA basics & when NOT to use it |

### Part 2 — CSS, in three tiers
| # | Lesson | Tier |
|---|--------|------|
| 11 | Attaching CSS cleanly | Simple |
| 12 | Color & contrast | Simple |
| 13 | Typography & spacing | Simple |
| 14 | Layout (flex/grid) & reading order | Intermediate |
| 15 | Focus states | Intermediate |
| 16 | Responsive & zoom | Intermediate |
| 17 | Hiding things correctly & motion | Advanced |
| 18 | User-preference themes (dark mode, high contrast, print) | Advanced |
| 19 | Modern CSS, accessibly | Advanced |

You can stop after any tier with a complete, useful skill set.

### Part 3 — Capstone
| # | Lesson |
|---|--------|
| 20 | Beyond the browser: one accessible document, many surfaces (phones, tablets, watches, reading modes, voice assistants) |

### Part 4 — Git & GitHub Collaboration
| # | Lesson |
|---|--------|
| 21 | Commits & history |
| 22 | Branches & branch management |
| 23 | Pull requests & review |
| 24 | Shared access: collaborators, forks & issues |

**Status:** this course is being built lesson by lesson, in order, starting with Part 1.
Folders appear as their lessons are written — an empty spot on this map just means
"not written yet."

## How to use this repo

Each lesson lives in its own folder (for example `html/01-how-the-web-is-read/`) and
contains:

- `lesson.md` — the full lesson: goals, talking points, the complete script (which is
  also the podcast episode), demo steps, and a recap.
- `index.html` — the correct, accessible example. Open it in any browser. Copy it freely.
- `common-mistakes.html` — the same page built the way many tutorials *incorrectly*
  teach it. **This file is deliberately inaccessible so you can hear and see the
  difference.** It is clearly labeled and is never the way to actually build.

**You never have to retype code.** Every example is complete and copy-paste ready —
download the file and open it. This matters for learners with motor difficulties, and
it's faster for everyone else too (curb-cut effect again).

## Setting up a screen reader (do this early — it's the whole point)

You don't need to be blind to learn from a screen reader. Hearing your page read aloud
is the fastest way to know whether your HTML actually makes sense.

- **Windows:** [NVDA is a free, excellent screen reader](https://www.nvaccess.org/download/).
  Start it, open any web page, and use the arrow keys to read. `H` jumps between
  headings — you'll learn why that matters in Lesson 2.
- **macOS:** VoiceOver is built in. Turn it on with `Command + F5`, and use
  `Control + Option + arrow keys` to move around.
- **Phones:** TalkBack (Android) and VoiceOver (iPhone) are built in, under
  Accessibility settings.

And try this everywhere: **put your mouse away and press `Tab`** to move through a
page's links and controls. If you get lost, trapped, or can't see where you are —
that page has an accessibility problem. You'll learn to fix all of those here.

## The materials themselves are accessible — hold us to it

A course about accessibility has to be usable by disabled learners. Our commitments:

- Every lesson has an **audio-first script** that makes complete sense with your eyes
  closed, and ships as a **podcast episode with a transcript**.
- All video gets **captions**.
- Markdown files here use real heading structure and descriptive link text, so they
  read cleanly in a screen reader.
- **No retyping required** — all code is copy-paste ready and downloadable.
- Nothing in the course requires a mouse, precise typing, or speaking.
- We don't teach every assistive-tech device (switch access, eye gaze, AAC, and others
  are beyond our expertise, and we say so honestly) — but nothing here should *block*
  you from following along with your own setup. If something does,
  [open an issue and tell us](../../issues) — fixing it is exactly the kind of
  correction this project exists for.

If you use assistive technology and something here doesn't work for you, that's a bug
in the course. Please report it.

## Watch, listen, contribute

- **TikTok & YouTube:** each lesson is taught live, then posted as a video, with short
  clips throughout the week. (Links will appear here when the channels launch.)
- **Podcast:** every lesson's script is recorded as an audio episode — the lessons are
  written to work as pure audio.
- **This repo is public on purpose.** Fork it, fix it, translate it, teach from it.
  See [CONTRIBUTING.md](CONTRIBUTING.md) for how to suggest corrections or report an
  inaccessible pattern, and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community
  expectations.
- **How real people adapt:** we collect (with consent) stories of how disabled
  developers and learners adapt their setups, in [ADAPTATIONS.md](ADAPTATIONS.md).
- **Paid help & scholarships:** want your own custom domain and email set up for you,
  or need help covering the cost? See [OFFERINGS.md](OFFERINGS.md) — paid setups fund
  the free content, and scholarships make sure cost is never the barrier.

## License

Two licenses cover this repo:

- **Lesson content** (all markdown, scripts, teaching material):
  [Creative Commons Attribution-ShareAlike 4.0](LICENSE-content) — reuse and adapt it,
  credit the project, and share your improvements under the same terms.
- **Code examples** (all HTML and CSS files):
  [MIT License](LICENSE-code) — use them in any project, commercial or not.

---

*Built in public by a human and an AI, for everyone — including the people the web
usually forgets.*

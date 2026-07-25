# Getting Started: Your Toolchain, Your First Page, Your First Collaborator

This guide gets you from nothing to a real web page, live on the internet, using
tools that work with a screen reader, a keyboard, or voice input — no mouse required
anywhere. It pairs with Part 0 of the course (Lessons 0.1 and 0.2).

**A promise before we start:** you will not have to retype any code in this course.
Every example can be copied, pasted, or downloaded whole.

## Part A: An accessible toolchain (that's also just faster)

Everything below is free, and none of it is a "special accessibility version" — these
are the same professional tools everyone uses, set up so they work without sight or
a mouse. That's the curb-cut effect, and it's a theme of this whole course: the
accessible way is usually the faster way for everybody.

### The tools

1. **A browser you like.** Any modern one works (Firefox, Chrome, Edge, Safari).
2. **Visual Studio Code** — the free code editor most of the industry uses.
   Download it from the Visual Studio Code website (code.visualstudio.com).
   - **Screen reader users:** VS Code has a dedicated screen reader mode. Press
     `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`), type "screen reader", and choose
     **Toggle Screen Reader Accessibility Mode**. VS Code also announces an
     accessibility help dialog with `Alt+F1` in most contexts.
3. **Git** — the tool that saves versions of your work and publishes it.
   Download from the official Git website (git-scm.com). Installing with the default
   options is fine.
4. **A GitHub account** — free, at github.com. This is where your code will live and
   how your page gets on the internet.
5. **A screen reader** — even if you're sighted:
   - Windows: **NVDA**, free from nvaccess.org
   - macOS: **VoiceOver**, built in — toggle with `Cmd+F5`
   - You'll use this constantly to *check your own work*, which is the core skill
     this course teaches.
6. **Optional — GitHub CLI** with screen reader mode (cli.github.com): a way to do
   GitHub things (later: pull requests, issues) from the terminal. It has an
   accessible output mode designed for screen readers.
7. **Voice input, if you use it:** Windows Voice Access, macOS Voice Control, and
   Dragon all work with VS Code and the terminal. Nothing in this course requires
   fast or precise typing.

### The keyboard & command-line cheat sheet

Learn these even if you have full use of a mouse — they are simply faster, and
they're how the pros work. If you can't use a mouse, they're not "the workaround";
they're the main road.

**VS Code essentials:**

| Keys (Windows/Linux) | Keys (Mac) | What it does |
|---|---|---|
| `Ctrl+Shift+P` | `Cmd+Shift+P` | Command Palette — type what you want, VS Code does it. If you learn one shortcut, learn this one; it makes every menu unnecessary. |
| `Ctrl+P` | `Cmd+P` | Jump to any file by typing part of its name |
| `Ctrl+S` | `Cmd+S` | Save |
| `` Ctrl+` `` | `` Cmd+` `` | Open/close the built-in terminal |
| `Ctrl+B` | `Cmd+B` | Show/hide the sidebar |
| `Alt+F1` | `Option+F1` | Accessibility help for wherever your cursor is |

**Terminal survival kit** (type these in VS Code's built-in terminal):

| Command | What it does |
|---|---|
| `pwd` | Print which folder you're in ("print working directory") |
| `ls` | List the files in this folder |
| `cd foldername` | Move into a folder ("change directory"); `cd ..` moves up one |
| `mkdir foldername` | Make a new folder |

**The everyday git loop** — you'll learn what these really mean in Part 4; for now
they're a four-step ritual that means "save and publish":

| Command | What it does |
|---|---|
| `git status` | Show what's changed (run this any time you're unsure) |
| `git add .` | Stage your changes ("everything in the box") |
| `git commit -m "Describe what you changed"` | Save a snapshot with a note |
| `git push` | Send it to GitHub — which also publishes your site |

That's it. Four commands, in that order, every time you want to publish. Branches,
history, pull requests — all of that exists and is wonderful, and it all waits until
Part 4, when you'll have a reason to care.

## Part B: Your first page, live on the internet

This is the Lesson 0.2 walkthrough. Every step works with keyboard and screen
reader; nothing requires a mouse.

### One-time setup (about 10 minutes)

1. **Tell git who you are** (it signs your snapshots). In the terminal:

   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

2. **Create a repository on GitHub.** On github.com, choose **New repository**
   (in the "+" menu). Name it something like `my-first-site`, set it to **Public**,
   check **Add a README file**, and create it.

   *Why public? GitHub's free plan only publishes websites from public
   repositories. That's a real platform limit, not a mistake — we talk about it
   (and the private-repo alternative, Cloudflare Pages) in the course.*

3. **Get it onto your computer.** From your repository's page, copy its URL, then
   in the terminal:

   ```
   git clone https://github.com/YOUR-USERNAME/my-first-site.git
   cd my-first-site
   ```

4. **Turn on GitHub Pages** (one time, in the browser): on your repository's page,
   open **Settings**, then **Pages** in the sidebar. Under "Branch", choose `main`
   and save. GitHub will tell you your site's address — it looks like
   `https://your-username.github.io/my-first-site/`.

### Publishing (2 minutes, and every time after)

1. In VS Code, open the repository folder and create a file named `index.html`.
   Copy in the starter page from
   [Lesson 1's index.html](html/01-how-the-web-is-read/index.html) — remember,
   no retyping.
2. In the terminal, run the ritual:

   ```
   git add .
   git commit -m "My first page"
   git push
   ```

3. Wait a minute or two, then open your site's address. **You are on the internet.**

A page with no images and no styling — plain, semantic HTML — is a complete,
valid, professional web page. A blind author can do everything above end to end,
publish text-only pages, and never be blocked. Images and visual styling are
enhancements we add later, and there's an accessible path for those too.

## Part C: Working together — a blind author and a sighted collaborator

A real workflow this course demonstrates on camera: one person writes and publishes
the site; another contributes the pieces that benefit from eyes — verifying an
image, for example. Both are equal collaborators; git makes it safe.

**Two ways to share a repository:**

1. **Add a collaborator** (trusted, ongoing): on your repository, open **Settings**,
   then **Collaborators**, and invite their GitHub username. They can now push
   changes directly and open pull requests. Best for a regular writing partner.
2. **Fork and pull request** (anyone, no permission needed): they make their own
   copy of your repository ("fork"), change it, and send you a **pull request** —
   a proposal you can review and accept or decline. Nothing touches your site until
   you accept. Best for occasional contributors and strangers. This is also how
   *you* can contribute to *this* course repository.

**The image workflow for a blind author, two accessible paths:**

- **AI path:** use an AI tool to generate or select an image, have the AI describe
  it in detail, decide if that's the image you want, and write your own alt text
  based on the purpose the image serves (Lesson 5 teaches this). AI descriptions
  are drafts to verify, not truth — that's a running theme of this course.
- **Collaborator path:** your sighted collaborator adds or checks the image in a
  pull request, you review their description of it, and you accept the change.
  You stay the author; they lend their eyes.

Everything deeper — branches, reviewing pull requests, reading history — is Part 4
of the course.

## Owner's checklist (one-time account steps)

Things only the repository owner can do, all in the browser, each just a few
clicks/keystrokes — listed here so nothing gets forgotten:

- [ ] Enable GitHub Pages (Settings → Pages → deploy from `main`)
- [ ] Enable Issues and Discussions (Settings → General → Features)
- [ ] Optional: set up GitHub Sponsors, Patreon, or Open Collective for support
- [ ] Optional: custom domain + email — see [OFFERINGS.md](OFFERINGS.md) for the
      do-it-yourself notes and the done-for-you option

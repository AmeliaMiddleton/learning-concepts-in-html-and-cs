# Contributing

This course is built in public, and corrections from the community are part of the
plan — literally. Mistakes we fix become "correction cuts" in the videos, so a good
bug report here can end up teaching thousands of people.

## The fastest ways to help

### Report something inaccessible

If anything in this repo — a lesson, an example page, even this file — doesn't work
with your screen reader, keyboard, voice control, or other assistive technology,
that is a bug in the course. [Open an issue](../../issues/new) and include:

- What you were using (for example: NVDA + Firefox, VoiceOver + Safari, keyboard only)
- What you expected to happen
- What actually happened

No report is too small. "This link text made no sense out of context" is exactly the
kind of issue we want.

### Correct a factual mistake

If a lesson teaches something wrong or outdated, open an issue with a link to a
reliable source (specs, MDN Web Docs, WCAG, or vendor documentation are ideal).
Corrections get credited on air unless you'd rather stay anonymous — tell us your
preference in the issue.

### Suggest an improvement by pull request

1. Fork this repository and create a branch.
2. Make your change.
3. Open a pull request describing what you changed and why.

Small, focused pull requests are easiest to review. If you're planning something
large, open an issue first so we can talk it through.

## Ground rules for changes

- **Accessible first, always.** Changes must keep every example working with a screen
  reader and keyboard. The `common-mistakes.html` files are the only place
  inaccessible code is allowed, and it must stay clearly labeled as wrong.
- **Match the lesson voice.** Plain language, short sentences, explain *why* before
  *how*, no unexplained jargon.
- **Markdown must stay screen-reader friendly.** Real heading hierarchy (no skipped
  levels), descriptive link text (never "click here"), alt text on any image.
- **No sensitive information.** Never commit anyone's contact details, consent forms,
  or unreleased material.

## Licensing of contributions

By contributing, you agree your contributions are licensed under the same terms as
the rest of the project: lesson content under
[CC BY-SA 4.0](LICENSE-content), code examples under the [MIT License](LICENSE-code).

## Share how you've adapted

If you use assistive technology or any adapted setup to code or browse, we'd love to
(with your consent) include your story in [ADAPTATIONS.md](ADAPTATIONS.md) — it helps
future learners find setups that work. Open an issue titled "Adaptation story" or
mention it in any interview. You choose how you're credited, or full anonymity.

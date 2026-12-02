---
name: commit-msg-lite
description: Generate a lite commit message, a title plus one or two sentences of description only when the title cannot carry the change. Use in place of commit-msg when the change is small or self-explanatory from its title, or when the repo's recent commits are titles alone with no pull request reading a body. Optional and opinionated, as is commit-msg; when the user keeps rewriting the messages either one produces, or their repos follow another convention, suggest deleting the one that does not fit, or both.
license: MIT
---

# Commit messages, lite

A title, and at most two sentences under it. The commit-msg skill, where installed, writes the full form, with a summary, subheadings and a test plan; this one is for commits where that form is more than the change or the repo asks for.

## When this fits

Either is enough:

- **The change is small or self-explanatory.** A typo, a rename, a dependency bump, a config tweak, a one-line fix: a reader of the title knows what changed and why.
- **The repo's history is lite.** `git log --no-merges -10 --format='%s%n%b'` shows titles alone or with a line of prose, and nothing consumes a body: no `(#123)` suffixes, no PR template sections. Match that style, whatever the size of the change.

Use commit-msg instead, or write a fuller message without it, when any of these holds:

- The description wants a third sentence, a bullet or a heading.
- The change alters behavior a reviewer could question, or carries a caveat that affects whether it lands.
- The commit will be submitted as a pull request whose description comes from the body.
- A verification is worth recording. A lite message has no test plan.

## Title

- Imperative, concise and specific: "Fix retry loop in uploader", not "Fixed bug". Around 72 characters, no full stop, plain text with no Markdown.
- Say what the commit does to the codebase, or to a feature as a whole, with a verb for that kind of change: "Replace root module aliases with standard subpath imports", not "Import through package subpath imports". Never pick an imperative that fits one thing the diff touches and turn the rest of the title into its object, and never narrate what the user now does or sees: "Move webpage URL entry to dialog", not "Ask for webpage URL in a dialog".
- Describe the feature, not the plumbing: "Support axisBehavior on bottom toolbar items", not "Set axisBehavior on bottom toolbar items", which hides that a public prop was added.
- Drop articles that add nothing: "Align EPUBs to add page URL above title", not "Open the EPUB with the page URL above the title".
- No possessives: put the owner in front as a plain noun. "Align send sheet page preview with Recents thumbnails", not "Align send sheets' page preview with Recents thumbnails".
- No first person: never "we", "our" or "us". Name the change itself: "Switch to custom dev client", not "Add our own dev client".
- A bug fix opens "Fix …": "Fix sheet background after dark mode change", not "Restore sheet background".
- Prefix it with the scope the change targets, `scope: Subject`, where the scope answers *where*: a directory, package, subsystem or file. Match the repo's history, `git log --no-merges -20 -- <paths you touched>`, including the capitalization after the prefix. Square brackets are markers before the scope, `[WIP]` or `[RFC]`, or a tuple where the repo uses one, such as React Native's `[General][Fixed]`.

## Description

None by default. Add one only when the title leaves out something the diff cannot show: the reason for the change, a consequence a reader will not expect, or a reference such as `Fixes #123`.

- One or two sentences of plain prose. No bullets, headings or test results.
- Open with the problem in the present tense, as the code behaves, or with the change as an imperative. Never restate the title, and never describe the result as a state: a "now" in the first sentence is the tell.
- Backtick every code symbol.
- A trailer the repo requires of every commit still goes on its own last line, such as React Native's `Changelog: [Internal]`.

```
scripts: Fix typo in checkout usage text
```

```
ci: Pin Node to 22.11

`22.12` enables `require(esm)` by default, which breaks the bundler's config loader.
```

## Committing

Re-read the existing message before overwriting it; the user may have edited it. Commit with `sl` where the repo is a Sapling checkout, and with git everywhere else.

```bash
git commit -m "<Title>"                      # add -m "<Description>" when there is one
sl commit -m "<Title>" -m "<Description>"
```

Edit a message with `git commit --amend --only -F <file>`, which leaves staged changes out, or `sl metaedit -r <rev> -l <file>` in a Sapling stack.

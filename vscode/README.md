# Redline — a Markdown preview that shows what changed

Docs that an AI agent keeps editing are hard to review: the preview shows the file as it is now,
and says nothing about what moved since you last looked. **Redline** is a Markdown preview with a
memory. It marks the paragraphs that changed since you last read the file, keeps a **History** of
the versions it has seen, and shows **Contents**, all in one panel.

![A document with its changes marked: a number changed inline, a sentence reworded, Contents and History in the sidebar](https://raw.githubusercontent.com/tuanchauict/redlineapp/main/docs/images/hero.png)

## Open it

Run **Redline: Open Preview** from the editor title bar, the Explorer's context menu on a `.md` or
`.markdown` file, or the Command Palette. The preview opens in the pane the file is in. Open the
same file again and you are taken to the preview you already have.

## What you get

- **Change marks.** Added, changed and removed paragraphs are marked against the version you last
  read, with the words that moved highlighted inside a changed paragraph. Check a change off when
  you have seen it, or mark the whole file read to start clean.
- **History.** Every version Redline has seen is a click away. Pick one to see what has changed
  since it, ⇧-click a second one to compare the two with each other, or restore an old version as
  the file (the version it replaces stays in History).
- **Contents.** The outline of the document, following your scroll.
- **A ruler** beside the document showing where the changes are, and **n** / **p** to step
  between them.
- **Raw view.** Switch to the Markdown source with the same marks on it.
- Tables, task lists, callouts, code with syntax colours, and Mermaid diagrams, in the editor's
  light or dark theme.

![A changed paragraph with a CHANGED tag, a table with an edited cell, and a removed paragraph struck out](https://raw.githubusercontent.com/tuanchauict/redlineapp/main/docs/images/changes.png)

![The same document in dark](https://raw.githubusercontent.com/tuanchauict/redlineapp/main/docs/images/dark.png)

## Shared with the CLI and the desktop app

It is the same reader as the Redline command line and the Mac app, and it shares their store in
`~/.redline`, so a version read in one is read in all of them. Nothing is written next to your
file, and nothing leaves your machine.

## Limits

- Relative images in a document are not loaded: the editor lets the preview read only the
  extension's own files.
- PlantUML diagrams need `java` and a jar; Mermaid does not.
- Not available in untrusted workspaces, since the preview reads files in the workspace.

[Source and issues](https://github.com/tuanchauict/redlineapp)

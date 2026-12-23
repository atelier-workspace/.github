<p align="center">
  <img src="https://raw.githubusercontent.com/atelier-workspace/atelier-desktop/main/assets/app-icon/icon-1024.png" alt="Atelier's icon" width="96">
</p>

<h3 align="center">Atelier</h3>

<p align="center">
  Pages, databases and whiteboards in a native app that works entirely on
  your computer, encrypted, without an account.
</p>

---

**Atelier** is a place for your notes and your knowledge, made for
individuals rather than companies. It is written in Rust, draws itself on
the GPU, works offline, and keeps your workspace encrypted on your device.
It runs on **macOS** and **Linux**.

It is an **early alpha**: used every day by the people who build it, and
changing quickly.

## What's new in 0.1.0

- **Whiteboards**: shapes, arrows that follow what they join, drawing by
  hand, and your pages and databases on the same canvas.
- **Sync on your local network**: your computers keep the same workspace,
  without an account or a server.
- **Page history**: look at the earlier versions of a page, name one, or
  restore it.
- **Simple tables** in pages, and **Atelier files** to carry a document
  from one workspace to another.

Everything else is in the
[release notes](https://atelier-workspace.github.io/atelier-website/release-notes.html).
In the making: an **iPad app** for whiteboards with the Apple Pencil,
several workspaces on one device, and an easier way to pair your devices.

## Install

On macOS (Apple silicon) or Linux (x86-64), from a terminal:

```bash
curl -fsSL https://atelier-workspace.github.io/atelier-website/install.sh | sh
```

Or [download the latest version](https://github.com/atelier-workspace/atelier-desktop/releases/latest).

## The repositories

| Repository | What it holds |
|---|---|
| [atelier-desktop](https://github.com/atelier-workspace/atelier-desktop) | The desktop app, for macOS and Linux |
| [atelier-core](https://github.com/atelier-workspace/atelier-core) | The Rust library under the apps: documents, storage, encryption, search and sync |
| [atelier-docs](https://github.com/atelier-workspace/atelier-docs) | The documentation: the product spec (in French), the architecture and the design decisions |
| [atelier-website](https://github.com/atelier-workspace/atelier-website) | The [website](https://atelier-workspace.github.io/atelier-website/) |

Found a problem? [Report it](https://github.com/atelier-workspace/atelier-desktop/issues).

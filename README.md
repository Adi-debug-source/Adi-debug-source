<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portrait-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/portrait-light.svg">
  <img src="assets/portrait-light.svg" width="270" alt="Portrait of Aditya Kumar drawn in code symbols, brackets, slashes and hash marks set in a monospace grid">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/card-light.svg">
  <img src="assets/card-light.svg" width="500" alt="A short Swift struct. Aditya is an AI engineer who studied Computer Science and AI, lives in Pembrokeshire, Wales, and counts tokens, projects and tests. Next: Immaculate, early 2027. His sleep function says: to do, after one more commit.">
</picture>

### Aditya Kumar

I studied Computer Science and Artificial Intelligence at Aberystwyth University. I design, test and release small tools for macOS and the command line. The three below are public and MIT licensed, and the first two install with Homebrew.

#### Tools

- **[Tokenmeter](https://github.com/Adi-debug-source/tokenmeter)** (Python, with a Swift menu bar app). Shows what AI coding usage would have cost at API rates, read from the local logs of Claude Code, Codex, Gemini CLI and other coding agents. Its Claude Code totals match that tool's own cost figures to ten decimal places. Standard-library Python with no packages to install, and tested in CI on macOS and Linux.
- **[Bytemeter](https://github.com/Adi-debug-source/bytemeter)** (Swift). A native macOS menu bar app that counts the data a Mac sends and receives, broken down by interface and by app, with a dashboard and a CSV export. It has no dependencies and makes no network requests of its own. The counting engine lives in its own target, so an iOS version can reuse it.
- **[Off Limits](https://github.com/Adi-debug-source/off-limits)** (Python). Guard hooks for Claude Code that stop an AI agent deleting your files, reading your passwords or leaking private details, and suggest a safe way instead. Built after one of my agents tried to stop a `cat` command and closed every app on my Mac.

In development, not public yet: Immaculate, a native macOS cleaner and system monitor in SwiftUI.

#### How I build

I decide what each tool does, write part of the code by hand and direct AI coding agents for the rest, and I check every change through tests and real use.

Privately, I run a multi-agent assistant I designed for my own work: a coordinator that routes each request to 14 specialist agents, each fenced to its own remit. It runs on rules I wrote and Python guard hooks kept under test. The guards are public as Off Limits; the rest stays on my own Mac.

#### Stack

In the tools above: Python and Swift, with SwiftUI in Immaculate. Also: Java, TypeScript, JavaScript, HTML and CSS, C++ and MySQL.

---

I am looking for a graduate or junior role in software or AI engineering in the UK, and I am happy to relocate. I am also open to freelance projects. All three tools have a test suite, and the first two a changelog: the quickest way to see how I work.

Contact: analog.universe@proton.me

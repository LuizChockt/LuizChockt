<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/identity/profile-octocat.webp">
  <source media="(prefers-color-scheme: light)" srcset="./assets/identity/profile-light-premium.webp">
  <img src="./assets/identity/profile-octocat.webp" alt="Luiz Chockt — Python, automation and developer tools." width="1200">
</picture>

[Português (Brasil)](./README.pt-BR.md) · [Python](#projects) · [JavaScript](#web-projects)

# Hi, I'm Luiz.

I'm a Brazilian lawyer with a degree in Systems Analysis and Development. I keep my notes in Markdown and use Obsidian to organize them. That's where these three Python projects started.

## Projects

<a href="https://github.com/LuizChockt/clipinbox">
  <img src="https://raw.githubusercontent.com/LuizChockt/clipinbox/main/assets/identity/cover-premium.webp" alt="ClipInbox — Capture clipboard text on Windows" width="600">
</a>

### [ClipInbox](https://github.com/LuizChockt/clipinbox)

When I'm reading a PDF, I copy a passage and press **Ctrl+Alt+M**. ClipInbox appends it to `Inbox.md` with a timestamp, even when Obsidian is closed.

```markdown
### 2026-01-02 14:30:00

Check the rent review clause.
```

[Download for Windows](https://github.com/LuizChockt/clipinbox/releases/latest) · [How to use it](https://github.com/LuizChockt/clipinbox#capturar-um-texto)

<a href="https://github.com/LuizChockt/legal-markdown-organizer">
  <img src="https://raw.githubusercontent.com/LuizChockt/legal-markdown-organizer/main/assets/identity/cover-premium.webp" alt="Legal Markdown Organizer — Preview moves by document type" width="600">
</a>

### [Legal Markdown Organizer](https://github.com/LuizChockt/legal-markdown-organizer)

I use `--dry-run` to see where each legal document will go before I move anything. The organizer checks the Markdown file's `type` field first and falls back to the filename.

```text
despacho.md
-> Despachos/despacho.md
```

[Full preview](https://github.com/LuizChockt/legal-markdown-organizer/blob/main/docs/demo.txt) · [Try the examples](https://github.com/LuizChockt/legal-markdown-organizer#quick-start)

<a href="https://github.com/LuizChockt/markdown-link-auditor">
  <img src="https://raw.githubusercontent.com/LuizChockt/markdown-link-auditor/main/assets/identity/cover-premium.webp" alt="Markdown Link Auditor — Check Markdown links locally" width="600">
</a>

### [Markdown Link Auditor](https://github.com/LuizChockt/markdown-link-auditor)

If two notes are named `Introduction.md`, which one does `[[Introduction]]` point to? The auditor lists both paths. It also finds broken links and missing attachments.

```text
Home.md:10
  [[Introduction]]
  Multiple possible targets
  Possible matches:
  - JavaScript/Introduction.md
  - Python/Introduction.md
```

[Full report](https://github.com/LuizChockt/markdown-link-auditor/blob/main/examples/reports/sample-report.txt) · [Check a folder](https://github.com/LuizChockt/markdown-link-auditor#quick-start)

## Web projects

I started both calculators while learning JavaScript. They run in the browser.

- [Calculator with history](https://luizchockt.github.io/CalculadoraAprendizadoJS/) — edit and rerun any of the last five calculations. [Source](https://github.com/LuizChockt/CalculadoraAprendizadoJS)
- [Grade calculator](https://luizchockt.github.io/Media-Escolar-Calc/) — adjust weights and passing grades. The unrounded average determines the result. [Source](https://github.com/LuizChockt/Media-Escolar-Calc)

[All repositories](https://github.com/LuizChockt?tab=repositories)

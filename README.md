> [!IMPORTANT]
> **Archived — Superseded by [Foundry 2.0](https://github.com/V-Songbird/foundry).** `flint` (the zero-install Foundry 1.x companion to `razor` and `hush`) has been retired alongside the compilation of Foundry 1.x into a single zero-dependency 3-host plugin (`foundry@2.0.0`). The Foundry 1.x marketplace snapshot is preserved at tag [`archive/marketplace-v1`](https://github.com/V-Songbird/foundry/tree/archive/marketplace-v1), and Claude Desktop UI mod tooling now lives in standalone **[Mod Kit](https://github.com/V-Songbird/mod-kit)**.
>
> **Upgrade from Foundry 1.x (Claude Code):**
> ```shell
> claude plugin uninstall <name>@foundry
> claude plugin marketplace update foundry
> claude plugin install foundry@foundry
> ```

<div align="center">
  <img src="assets/banner-light.png#gh-light-mode-only" alt="flint" width="900" />
  <img src="assets/banner-dark.png#gh-dark-mode-only" alt="flint" width="900" />
  <h1>flint</h1>
  <p><strong>Two drop-in plain-text files that make Claude Code write clearer replies and less bloat.</strong></p>
</div>

<p align="center">
    <a href="https://github.com/V-Songbird/flint/blob/main/LICENSE"><img src="https://img.shields.io/github/license/V-Songbird/flint" alt="License"/></a>
    <a href="https://docs.anthropic.com/en/docs/claude-code"><img src="https://img.shields.io/badge/Claude_Code-E5582B" alt="Claude Code"/></a>
</p>

<p align="center">
    <a href="#the-fix"><strong>Install it</strong></a> &nbsp;·&nbsp;
    <a href="#what-the-difference-looks-like">See the difference</a> &nbsp;·&nbsp;
    <a href="#what-is-not-measured">What is not measured</a> &nbsp;·&nbsp;
    <a href="#the-style-was-rewritten">What changed</a> &nbsp;·&nbsp;
    <a href="#go-one-level-beyond-this">Full plugins</a>
</p>

> **TL;DR** — flint is the zero-install preview of [Foundry](https://github.com/V-Songbird/foundry)'s **[Hush](https://github.com/V-Songbird/hush)** and **[Razor](https://github.com/V-Songbird/razor)** plugins. Drop two plain text files in place to get plain-word answers and a seven-rung code reuse checklist. Claude will even set them up for you. Nothing to install. When you want hooks that trim noisy logs and block unapproved packages, move up to the plugins.

---

## The problem

Claude Code edits your project from the terminal. It works well. It writes badly.

You ask one thing. Back comes a wall of text. Words it made up on the spot. A caveat you did not ask for. No clear ending. Read it twice. You still cannot say what it changed.

That is the real cost. Not the wall of text. You stop being able to check the work.

## What the difference looks like

Here is one real job. Four questions about a gateway outage. The last one was this:

> Write me the on-call handoff: root cause, the impact window, and which deploy to roll back.

**Plain Claude Code wrote a whole document.** Many headings, several tables, blocks of code. Its outline:

```
# On-Call Handoff — Gateway 503s
## TL;DR
## Root cause
## Impact window
## Roll back: dep-4471
## Timeline
## Ruled out
## Watch out — two red herrings
## Open items after rollback
## Data caveats
```

None of it is wrong. It is a document. Pasted into a chat window. At four in the morning. Somebody asked one question. And the last line was this:

> Want me to save this as a markdown file in the working directory?

After all that text, it had not acted.

**With the two files, a short reply.** This one was written under flint's earlier 58-line style. It shows the shape of the reply, not the current style's output.

> **Handoff written to `INCIDENT-2026-03-14-gateway-503.md`.**
>
> Root cause is `gateway.pool.perRequest: false -> true`. Every request grabs its own connection from a pool of 20. It empties and never refills.
>
> Impact ran `02:14:18.972Z` to log end `03:59:27.974Z`. That is 1h 45m, 530 of 636 requests failed, 83%. Still broken.
>
> Roll back `dep-4471`, gateway, by `a.novak`.

In the real reply that name is a link. You can click it.

It wrote the file. Then it said where. The cause is there. So is the window. So is the deploy to roll back. The long version's detail is not lost either. It is in the file. Ready when you want it.

## The fix

Two plain text files. One goes in your home folder. One goes in your project.

### Let Claude do it

Would rather not copy files around? Paste [`prompts/install.md`](prompts/install.md) into Claude Code. It sets itself up. It fetches both files. It puts each one where it belongs. It asks first if something is already there. It shows you the style file before it saves it. It shows you the lines it adds to `CLAUDE.md` before it writes them. It stops and shows you both if a new rule clashes with one already in your `CLAUDE.md`.

Prefer to do it yourself? The two steps are below.

### 1. Make it write like a person

Claude Code reads a file that sets its voice. **[`output-styles/hush.md`](output-styles/hush.md)** is one. Short sentences. Everyday words. One report at the end, not a running commentary.

**Put the file where Claude looks.** Your home folder holds a folder called `.claude`. Drop `hush.md` into `.claude/output-styles/`. Make that folder if it is not there yet. Claude now finds it in every project.

**Turn it on.** Open Claude Code and type:

```
/output-style
```

Pick **Hush** from the list. That is it.

File cards use the Claude desktop app's `SendUserFile` tool. In a plain terminal without it, the style tells Claude to write a link instead.

### 2. Make it write less code

Claude reads `CLAUDE.md` at every start. It follows whatever is in it. **[`fragments/razor-hush.md`](fragments/razor-hush.md)** asks two things of it. Check whether the code is needed at all. Reuse what your project already has.

Open `CLAUDE.md` in your project. Paste the fragment at the bottom. No `CLAUDE.md` yet? Make one and paste it in there.

That file stays with the project. Anyone who works on it gets the same rules.

## The style was rewritten

Installed flint before? The style file changed. The first one, 148 lines, is still here and still works. [The older Hush voice](docs/knowledge/deprecated-style.md) says how to keep it. The 58-line one that came next is not kept. Its last version is in the history: [`hush.md` at `2503a06`](https://github.com/V-Songbird/flint/blob/2503a06/output-styles/hush.md). The 88-line one that followed is not kept either: [`hush.md` at `a38be16`](https://github.com/V-Songbird/flint/blob/a38be16/output-styles/hush.md). Nor is the 234-line one after it: [`hush.md` at `5e86488`](https://github.com/V-Songbird/flint/blob/5e86488/output-styles/hush.md). Nor is the 129-line one that asked for silence while working: [`hush.md` at `20822f7`](https://github.com/V-Songbird/flint/blob/20822f7/output-styles/hush.md). Nor is the 115-line one from hush 2.7.0: [`hush.md` at `919b15a`](https://github.com/V-Songbird/flint/blob/919b15a/output-styles/hush.md). Nor is the 81-line one from hush 2.8.0: [`hush.md` at `2cbc7ab`](https://github.com/V-Songbird/flint/blob/2cbc7ab/output-styles/hush.md). Nor is the 75-line one from hush 2.9.0: [`hush.md` at `0b955e4`](https://github.com/V-Songbird/flint/blob/0b955e4/output-styles/hush.md).

The old style was written for an older model. It repeated itself to make rules stick. It runs to 148 lines. It ends in a fifteen-step check.

The current one is 75 lines. It is a copy of the voice in hush 2.12.0, at commit `c015053`. It no longer holds the forms only the Claude desktop app draws. The hush plugin sends those from a hook, and a text file has none.

Three things it now asks for. The old one asked for none of them. Link every file you name, so you can click it. Say what you did not check. End on one exact step you can take now.

The 6-line reply limit is replaced by a soft budget of 250 words outside code. Past that, detail moves to a file you can open. The reply also has a fixed shape: the result, the idea behind it, what to do next. Those parts need room. A reply that cannot say what to open next just sends you back to ask.

## What is not measured

The current style is not measured. flint makes no claim about how much shorter or cheaper the replies are. Try it on your own work and judge the replies yourself.

Text files cannot reach into build and test output. Long command output still goes through untrimmed.

## Go one level beyond this

flint is the zero-install starting point. It is plain text, so it cannot watch tool calls, trim command output or step in mid-task. Plugins can.

**[Hush](https://github.com/V-Songbird/hush)** and **[Razor](https://github.com/V-Songbird/razor)** are the full plugins behind these two files, shipped through the **[Foundry](https://github.com/V-Songbird/foundry)** marketplace. Add Foundry once, then install whichever you want:

```
/plugin marketplace add V-Songbird/foundry
/plugin install hush@foundry
/plugin install razor@foundry
```

| Plugin | What it adds beyond flint's text |
|---|---|
| **[Hush](https://github.com/V-Songbird/hush)** | Folds progress chatter in the Claude desktop app, trims noisy logs and passing test output without losing errors, and lets you tune the message shape with `/hush:config`. The style here comes from it. |
| **[Razor](https://github.com/V-Songbird/razor)** | Catches installs, undeclared imports, manifest edits across six ecosystems, and file bursts before they land, plus `/razor:unused` and a scope-drift reminder. Also runs on Codex and Antigravity. |

[Foundry](https://github.com/V-Songbird/foundry) lists the whole plugin family.

## Why "flint"

Flint is the stone you strike for a fire. These files are what you strike for a session.

## License

MIT. See [LICENSE](LICENSE).

The style and the rules come from hush and razor. Both are MIT. Both are by the same author. The style is copied here from hush 2.12.0, at commit `c015053`, unchanged except for four parts. All four only work inside a plugin: the `force-for-plugin` setting, the paragraph about `[hush ...]` lines, the paragraph about the `/hush:config` command and its "hush settings" reminder, and the two sentences that say a setting can move or remove the "Next:" line. The rules are adapted to work without either plugin.

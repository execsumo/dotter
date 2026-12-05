# dotter

A deliberately boring dotfiles manager: plain bash, plain git, plain symlinks.

Your config files live in a git repo. A manifest lists which ones. The `dotfiles`
command moves them into the repo, symlinks them back, and keeps every machine in
sync with `git pull` / `git push`. That is the whole idea.

**No templating language. No encryption. No third-party dependencies.** If you
need those, use [chezmoi](https://chezmoi.io). This exists for the case where you
don't, and where a tool you can read in one sitting is worth more than features
you won't use.

> **Don't use this for AI coding-agent configs.** Any tool that rewrites its own
> config file will silently destroy the symlink and stop syncing. See
> [Not for agent-harness configs](#not-for-agent-harness-configs) — this is a
> hard limit of the symlink approach, not a bug to be fixed.

## Install

### Homebrew (macOS / Linux)

```bash
brew install execsumo/tap/dotter
```

Installs the `dotfiles` command. Update later with `brew upgrade dotter`.

### Or fetch the single script

It's one self-contained file — no build, no package needed. Drop it on your `PATH`:

```bash
curl -fsSL https://raw.githubusercontent.com/execsumo/dotter/main/bin/dotfiles \
  -o ~/.local/bin/dotfiles && chmod +x ~/.local/bin/dotfiles
```

Make sure `~/.local/bin` is on your `PATH` (most shells already put it there).
This is the path a bare VPS or container uses — no Homebrew required.

Either way, confirm it's installed:

```bash
dotfiles version
```

Requires bash, git, and coreutils — all of which you already have on macOS and
Linux. `gh` is optional, used only to *create* a dotfiles repo that doesn't exist
yet.

## Quick start

Two situations. Pick the one you're in.

### 1. First time — set up your dotfiles

Point dotter at a git repo (empty is fine; it'll create one with `gh` if it
doesn't exist yet), then add the files you care about:

```bash
dotfiles init --repo https://github.com/<you>/dotfiles
dotfiles add ~/.zshrc ~/.gitconfig
dotfiles sync
```

Here's what you actually see. `add` moves each file into the repo and drops a
symlink in its place — so your shell keeps finding `~/.zshrc`, it's just a link
now:

```
$ dotfiles add ~/.zshrc ~/.gitconfig
==> Adding .zshrc
  ✓ moved into repo and symlinked back
==> Adding .gitconfig
  ✓ moved into repo and symlinked back
==> Committing
  ✓ Committed: .zshrc .gitconfig
    Run 'dotfiles sync' to push.

$ dotfiles sync
==> Syncing ~/.dotfiles
    Pushing
  ✓ Pushed
```

That's it — your dotfiles are now version-controlled and backed up.

### 2. New machine — get your dotfiles onto it

On any other machine — a laptop, a VPS, a fresh container — clone the repo and
lay down the symlinks:

```bash
dotfiles init --repo https://github.com/<you>/dotfiles
dotfiles link
```

```
$ dotfiles link
==> Linking dotfiles from ~/.dotfiles
  ✓ Linked: .zshrc .gitconfig
```

Your `~/.zshrc` and everything else you tracked are now in place.

There is no "source of truth" machine — every machine is a peer. `add` from
wherever you happen to be, `sync` to share it, `link` to apply it elsewhere.

## Everyday tasks

Once you're set up, day-to-day use is a handful of one-liners.

| I want to… | Run |
|---|---|
| **Track a new file** | `dotfiles add ~/.vimrc` — then `dotfiles sync` to share it |
| **Share my latest changes** | `dotfiles sync` — pulls first, then pushes |
| **Pull changes made on another machine** | `dotfiles sync`, then `dotfiles link` if you added new files there |
| **See what's tracked and its state** | `dotfiles status` |
| **Stop tracking a file** (keep the real file) | `dotfiles rm ~/.vimrc` — restores it and drops the symlink |
| **Set up a whole new machine** | `dotfiles init --repo <url>` then `dotfiles link` |

`dotfiles status` is the one to reach for when something looks off — it shows the
link state of every tracked file plus any repo-health warnings:

```
$ dotfiles status
==> Dotfiles status (~/.dotfiles)
  ✓ .zshrc
  ✓ .gitconfig
    2 linked, 0 linkable, 0 addable from here, 0 absent, 0 conflicting
  ✓ Working tree clean
```

You edit your dotfiles the normal way — they're just files. When you're happy,
`dotfiles sync` commits the working tree with a timestamp and pushes in one step.
Use `dotfiles sync -m "tweak prompt"` to provide a custom commit message.

## Command reference

| Command | What it does |
|---|---|
| `dotfiles init [--repo URL] [--yes]` | Clone the repo, or create it. Seeds the manifest and a `.gitignore`. Installs the pre-commit secret guard if gitleaks is available (see [Secret guard](#secret-guard)). |
| `dotfiles add [--label T] [--yes] <path>...` | Move a file/dir into the repo, symlink it back, record it in the manifest, commit. Audits directories first. |
| `dotfiles link` (alias `apply`) | Symlink every manifest entry present in the repo but not yet linked here. Backs up conflicts as `*.bak`. |
| `dotfiles sync [-m MESSAGE]` | Commit working tree changes with a timestamp (or the supplied message), pull remote changes, then push. |
| `dotfiles status` | Per-entry link state, plus repo health warnings. |
| `dotfiles audit [--porcelain] [<path>...]` | Re-run the `add`-time safety audit against tracked paths. With no path, checks every `dir` entry. |
| `dotfiles rm [--yes] <path>...` (alias `remove`) | Untrack: restore the real file to `$HOME`, drop the manifest entry. |
| `dotfiles help` / `version` | Also available as `-h`, `--help`, `--version`. |

`--yes` may be shortened to `-y`; `init` also accepts `--non-interactive` as a
synonym. `--yes` skips confirmation prompts, which is what makes the tool usable
from a script; without a TTY and without it, prompts decline rather than hang.

`DOTFILES_DIR` overrides the repo location (default `~/.dotfiles`).

Only `init` ever touches `gh`. Everything else is git-only, so a bare VPS works.

## The manifest

Lives at `<repo>/dotfiles.manifest`, **inside the dotfiles repo** — so it is
readable and editable from any machine that cloned it.

```
type|relpath|label
```

- `type` — `file` or `dir`. Files are symlinked individually; directories whole.
- `relpath` — path relative to `$HOME`. The repo mirrors `$HOME` exactly.
- `label` — human-readable description.

`#` comments and blank lines are ignored. `dotfiles add` appends to it for you,
but it is a plain text file — edit it by hand whenever that's easier.

### Editing the manifest by hand

Adding a line to the manifest only records intent — it doesn't move anything.
The full pattern, in order:

1. **Move the file into the repo**, at the same relative path it has under
   `$HOME`: `mv ~/.config/tool/config.toml ~/.dotfiles/.config/tool/config.toml`.
2. **Add a line** to `dotfiles.manifest`: `file|.config/tool/config.toml|tool config`.
3. **Commit and push**: `dotfiles sync -m "track tool config"`.
4. **Symlink it back** here: `dotfiles link`.

Do that in order — `link` only symlinks a manifest entry whose file already
exists in the repo. A manifest line with nothing behind it is silently
skipped (`dotfiles status` calls it out as not-in-repo).

This is also the pattern for narrowing a `dir|` entry down to specific files:
delete the `dir|` line, then repeat the four steps above for each file you
actually want tracked.

### Prefer tracking files, be careful with whole directories

The manifest is an allow-list on purpose: every entry is something you named
deliberately. This is the design's load-bearing safety property, not a formatting
convenience.

**Prefer `file|` entries. Treat `dir|` as a risk.** A whole-directory entry
tracks not just what's in it today but whatever the owning tool writes there
tomorrow. Real things this caught, the hard way:

- A CLI's config directory held `auth.json` with a live API key and OAuth
  tokens, plus 250MB of bundled plugin binaries. It committed fine and then hit
  GitHub's 100MB blob limit on push.
- Another config directory swept in log files, unix sockets, and live UI session
  state alongside its one actual config file.

The fix in both cases was the same: narrow the `dir|` entry to individual
`file|` entries naming only the known-safe config files.

`dotfiles add <dir>` therefore audits before it accepts — it reports size, file
count, credential-shaped filenames, oversized files, sockets, logs, databases,
and non-portable symlinks, then makes you confirm. **That audit is a snapshot,
not a guarantee.** It cannot know what the tool will write next week — so
`dotfiles audit` re-runs it on demand across every tracked directory, to catch a
config dir that has since grown an `auth.json`.

## Not for agent-harness configs

**Do not track the config of an AI coding agent — Claude Code, Codex,
Antigravity, and the like — with this tool.** Symlinks are the wrong shape for
them, and no amount of care on your side fixes it.

The reason is mechanical. A config *you* edit in a text editor is written in
place, so a symlink survives. A config the *tool itself* rewrites — when a
plugin installs, when you toggle a setting, when it migrates its own schema — is
written atomically: to a temp file, then `rename()` onto the target. `rename()`
replaces the **symlink itself** with a regular file. From that moment:

- your live config is a plain file the repo knows nothing about,
- the repo copy silently goes stale,
- nothing errors, and nothing tells you until you run `dotfiles status`.

`status` does catch it (`local file exists but is not a link to the repo`). But
by then the two copies have diverged, and `link` — the command that fixes every
*other* unlinked state — will back up your live config and restore the **stale
repo copy** over it. For this failure it is exactly the wrong direction.

### Where this was actually observed

Not theoretical. Both of these were tracked as `file|` entries, symlinked
successfully, and found broken a week later:

| Harness | Path | What happened |
|---|---|---|
| **Antigravity CLI** (`agy`) | `~/.gemini/antigravity-cli/settings.json` | Symlink replaced by a regular file. Nothing else manages that path, so the harness's own write is the only possible cause. |
| **Claude Code** | `~/.claude/settings.json` | Symlink replaced by a regular file. The tracked copy was missing `statusLine`, `effortLevel`, `advisorModel`, `tui`, `theme`, `cleanupPeriodDays` — every one written by a plugin install or a `/config` toggle, none hand-edited. |

Claude Code carries a second, independent reason: `~/.claude` is commonly its
own git repo with its own remote. Tracking `settings.json` here as well puts two
version-control systems on one file, and a `git checkout` in either one breaks
the other's link.

**Codex** (`~/.codex`) was never safe to track whole for a different reason —
that directory holds `auth.json` with a live API key plus hundreds of MB of
plugin binaries — and its individual config files are rewritten by the tool the
same way the two above are.

### What survives, and what to do instead

In the same repo, over the same period, every entry that survived was either a
directory entry or a file nothing rewrites programmatically — `.zshrc`,
`.gitconfig`, a hand-edited `config.toml`. The split falls exactly where the
mechanism predicts, because a `rename()` *inside* a symlinked directory resolves
through the link into the repo rather than landing on it.

A harness's hand-written prose files (a `CLAUDE.md`, an `AGENTS.md`) survive for
the same reason and are genuinely lower risk. They are still worth keeping out:
they live in a directory the harness rewrites around them, and splitting one
tool's config across two sync systems is how you end up unsure which copy is
real.

That makes a `dir|` entry less exposed, **but it is not a fix**: a whole-directory
entry for a harness sweeps in auth tokens, logs, and session state (see
[Prefer tracking files](#prefer-tracking-files-be-careful-with-whole-directories)),
and harness-adjacent tooling writes machine-specific absolute symlinks into it.
One such tool replaced real directories inside a tracked entry with links into
its own store; because those targets sat under `$HOME`, `status` did not flag
them, and the content stopped syncing with no warning.

Use the harness's own mechanism instead. Most of them either sync settings
themselves or are happy to be a plain git repo *in place* — `git init` in
`~/.claude` and push that, rather than symlinking pieces of it elsewhere. Keep
dotter for what it is good at: configs that only you write.

## Secret guard

`dotfiles init` installs a pre-commit hook that runs
[gitleaks](https://github.com/gitleaks/gitleaks) over the staged changes before
every commit: `add`, `sync`, and anything else that commits in the repo.

```bash
brew install gitleaks    # init offers to do this if brew is present
dotfiles init --repo https://github.com/<you>/dotfiles
```

- **Fail-closed at commit time.** If gitleaks is missing when a commit happens,
  the commit is refused.
- **Fail-open at init time.** Without gitleaks, `init` still succeeds and prints a
  warning that the guard is not installed. Containers and bare VPSes keep working.
- **A leak blocks the commit, and the change stays in the working tree.** `add`
  and `sync` exit non-zero after the hook refuses, so the staged change is still
  there. Fix it (or `dotfiles rm` the file) and run the command again.
- **Existing hooks are never overwritten.** A `pre-commit` hook that dotter did
  not write is left alone, with a warning.
- **Repo-local config.** If the repo contains `.gitleaks.toml`, the hook uses it.
  Otherwise gitleaks' default rules apply.

The hook lives in the repo's hooks directory (`.git/hooks`, or `core.hooksPath`),
which git never tracks. That is why `init` installs it on each machine. A
freshly cloned repo has no guard until `init` runs.

## What to watch out for

These are all deliberate, and each one is the scar tissue of a real failure —
worth a skim so none of them surprise you.

**Real files are backed up, not overwritten.** `link` moves a pre-existing real
file to `<name>.bak` before symlinking over it. Precisely: an older `<name>.bak`
is replaced by the newer backup, and a symlink in the way is removed rather than
backed up (it holds no content of its own).

**Nested git repos are refused.** If a directory contains its own `.git`, `add`
refuses. Moving a live git repo inside another makes git record it as a
*submodule gitlink* — a bare commit hash, not file content. It pushes and clones
back as an empty directory, with no error at any point. Disconnect it first
(move its `.git` aside) if you really want it tracked.

**A directory's own `.gitignore` keeps working.** If a tracked directory ships
one, it travels with the directory and keeps applying once nested in the
dotfiles repo. The tool doesn't try to reinvent exclusion rules its owner
already maintains.

**HTTPS remotes only.** `gh auth login` installs a git credential helper for
HTTPS, so this works with no SSH key on the account. SSH remotes fail with
`Permission denied (publickey)` on machines that never registered one — which is
every fresh container. The tool warns if `origin` is an SSH URL.

**`sync` survives half-initialised repos.** A repo can legitimately have zero
commits, or commits but no upstream tracking branch, after an interrupted run.
`sync` checks for both and warns instead of hard-failing.

**The branch is always `main`.** Never inherited from `init.defaultBranch`.

**bash 3.2 compatible.** macOS still ships bash 3.2 (2007), so the tool avoids
anything newer. This is a maintenance constraint, not something you need to think
about as a user.

## Known limitations

- **Machine-specific absolute symlinks need manual pruning.** Directory entries
  can accumulate symlinks pointing at absolute paths outside `$HOME`, written by
  externally-managed tooling. They dangle on every other machine. No gitignore
  pattern catches these, so `dotfiles status` reports them and you delete them
  by hand. Auto-deleting someone else's symlinks is not a call this tool makes.
- **No conflict resolution.** `sync` is `pull --ff-only` then `push`. If two
  machines edited the same file and diverged, it tells you and stops — resolve
  it with git, in the repo, like any other merge.
- **The `add` audit matches on filenames, not contents.** Content scanning is
  done by the secret guard below, which runs at commit time.

## Documentation

| Doc | For |
|---|---|
| README.md (this file) | Installing and using it |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Why it is shaped this way — design decisions, invariants, what is deliberately absent |
| [handoff.md](handoff.md) | Working on it — dev setup, house rules, bash 3.2 traps, open gaps |
| [REVIEW.md](REVIEW.md) | Findings from an independent review pass |

## Consumers

vibebox's container onboarding calls this tool for its dotfiles step:

```bash
dotfiles init --repo "https://github.com/${GH_USER}/dotfiles"
dotfiles link
```

That's the whole integration — the same two commands you'd run anywhere else.

## License

[MIT](LICENSE).

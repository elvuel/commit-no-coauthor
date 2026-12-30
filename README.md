# commit-no-coauthor

[![Last commit](https://img.shields.io/github/last-commit/elvuel/commit-no-coauthor)](https://github.com/elvuel/commit-no-coauthor/commits)
[![Repo size](https://img.shields.io/github/repo-size/elvuel/commit-no-coauthor)](https://github.com/elvuel/commit-no-coauthor)
[![Enforcement](https://img.shields.io/badge/enforcement-advisory-yellow)](#why-it-exists)
[![Scope](https://img.shields.io/badge/scope-commit%20messages-blue)](#the-rule-and-the-precedence)
[![Config](https://img.shields.io/badge/config-commit.coauthor.exemptions-lightgrey)](#exemptions)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

A single-file skill that tells a coding agent to write commit messages with no
`Co-Authored-By:` trailer. The whole product is `SKILL.md`; there is nothing to build or
install beyond copying that file, plus one optional git config key for exemptions.

## Why it exists

The harness sends the agent a standing reminder telling it to end every commit message with a
co-author line. The reminder is always in context; this skill is loaded on demand. It overrides
the reminder when it is loaded, and the reminder wins when it is not.

It is advisory. It wins when the skill is loaded and the agent follows it; it loses when the
skill is not loaded, and the reminder takes the message back. There is no hook, no git config
enforcement and no background process behind it.

## Install

Fastest: tell your agent to install the skill.

    install https://github.com/elvuel/commit-no-coauthor

It lands in the skills directory your agent loads from, in a folder named `commit-no-coauthor` to
match the frontmatter `name:` field. User-level applies to every repo, project-level to one.

By hand instead: clone the repo and copy `SKILL.md` into that folder.

## The rule and the precedence

Do not add a `Co-Authored-By:` trailer to a message you are writing — any name, any email, any
casing. Do not remove a trailer that was already in the message you were given: rewording or
amending keeps whatever trailer it had. A message copied from elsewhere is a new message and
gets stripped on copy.

When the two conflict, the skill resolves in this order:

1. You asked for a trailer in this conversation — include it, exactly as asked.
2. Nobody asked — omit it, even though the harness reminder and repo conventions say otherwise.
3. A trailer is already in the message you were given — leave it.

## Exemptions

Some contributors legitimately want the trailer. The list lives in git config under the key
`commit.coauthor.exemptions`, one value per address.

```bash
git config --get-all commit.coauthor.exemptions
```

No output means the list is empty and no trailer is allowed. Exit code 1 with no output is that
normal empty case, not a failure. Values from the global and local scopes merge into one list.
A trailer matches an exemption on the email part only, case-insensitively, whole address —
names vary, addresses do not.

```bash
git config --global commit.coauthor.exemptions "dev@example.com"   # every repo
git config commit.coauthor.exemptions "dev@example.com"           # this repo only
```

Neither scope is in version control: a per-repo value does not survive a fresh clone, and a
global value survives only on the machine that set it. A value of `*` turns the rule off
entirely: trailers may be added, nothing is verified, nothing is stripped.

## Verification

After committing, the agent checks its own work:

```bash
git log -1 --format=%B <rev>
```

It searches the whole message, case-insensitively, for `co-authored-by`. That is deliberate.
`git log -1 --format='%(trailers:key=Co-Authored-By)'` reads only the trailer block of the
final paragraph, so a trailer line a hook appended straight after the subject, an indented one,
or one followed by more body text is invisible to it. The whole-message search catches all
three. (The trailer-key lookup itself is case-insensitive and normalises spacing before the
colon; the problem is which lines it ever looks at.)

Pass the revision you mean. With no revision the command always reads HEAD, so pointing it at
an older commit silently returns the wrong message.

## What it covers and what it does not

It covers the message the agent writes, and the cases where an existing message is carried into
a new commit:

- `--amend --no-edit` reuses the old message verbatim, trailer and all.
- `commit -C <sha>` and `--reuse-message` do the same.
- `cherry-pick` and rebase replay the original message, trailer included.
- `git revert` regenerates the message and drops the trailer, so it needs no rule.
- A squash merge carries the trailer along. GitHub's takes the PR title and body; local
  `git merge --squash` indents every commit message four spaces, which puts the trailer outside
  trailer parsing.

Existing commits are left alone unless you ask for cleanup; then the rewritten range is checked,
not just HEAD. Pull request bodies are out of scope — an attribution line there stays.

The honest limit: a `prepare-commit-msg` or `commit-msg` hook, or a configured `commit.template`,
can still put a trailer in after the agent has written a clean one, and the skill can only react
to it by amending. Two amends and it gives up and tells you. A hook that re-adds the trailer beats
the skill every time; one that rejects the message outright is the only guarantee that holds.

## Optional: enforce it with a git hook

The skill is advisory. A `commit-msg` hook is the guarantee. Install it at `.git/hooks/commit-msg`
and `chmod +x` it, or point `core.hooksPath` at a tracked directory so it survives a clone.

Two modes, chosen by `commit.coauthor.mode`:

- `strip` (default) — the non-exempt trailer lines are removed from the message and the commit
  proceeds. Silent, so you may not notice it fired.
- `reject` — the commit fails and the offending email is named. You decide what to do.

Both honour `commit.coauthor.exemptions`; a value of `*` disables the hook entirely. An unknown
mode falls back to `strip`.

To install it, invoke the skill with the mode you want:

    /commit-no-coauthor git-hook strip
    /commit-no-coauthor git-hook reject

Omitting the mode installs the default, `strip`. The agent writes the hook into the repo and tells
you where it landed. Changing the mode later needs no rewrite: set `commit.coauthor.mode` and the
hook picks it up at the next commit.

```sh
#!/bin/sh
# Enforce the no-Co-Authored-By rule. Mode: commit.coauthor.mode = strip (default) | reject.
# Exemptions: commit.coauthor.exemptions, one email per value; "*" disables the rule.

msg="$1"
grep -qi 'co-authored-by' "$msg" || exit 0

exempt=$(git config --get-all commit.coauthor.exemptions 2>/dev/null)
printf '%s\n' "$exempt" | grep -qx '\*' && exit 0

mode=$(git config --get commit.coauthor.mode 2>/dev/null)
[ "$mode" = reject ] || mode=strip

# Emails of the trailers that are not exempt.
drop=$(grep -i 'co-authored-by' "$msg" | while IFS= read -r line; do
  e=$(printf '%s\n' "$line" | sed -n 's/.*<\([^>]*\)>.*/\1/p')
  [ -z "$e" ] && e=$(printf '%s\n' "$line" | sed 's/^[^:]*://; s/^[[:space:]]*//')
  e=$(printf '%s\n' "$e" | tr 'A-Z' 'a-z')
  printf '%s\n' "$exempt" | grep -qix -e "$e" || printf '%s\n' "$e"
done)
[ -z "$drop" ] && exit 0

if [ "$mode" = strip ]; then
  tmp="$msg.tmp"
  : > "$tmp"
  while IFS= read -r line; do
    if printf '%s\n' "$line" | grep -qi 'co-authored-by'; then
      e=$(printf '%s\n' "$line" | sed -n 's/.*<\([^>]*\)>.*/\1/p')
      [ -z "$e" ] && e=$(printf '%s\n' "$line" | sed 's/^[^:]*://; s/^[[:space:]]*//')
      e=$(printf '%s\n' "$e" | tr 'A-Z' 'a-z')
      printf '%s\n' "$exempt" | grep -qix -e "$e" && printf '%s\n' "$line" >> "$tmp"
    else
      printf '%s\n' "$line" >> "$tmp"
    fi
  done < "$msg"
  awk 'NF{p=NR} {l[NR]=$0} END{for(i=1;i<=p;i++) print l[i]}' "$tmp" > "$msg"
  rm -f "$tmp"
  exit 0
fi

printf 'commit-msg: non-exempt Co-Authored-By trailer(s): %s\n' "$(printf '%s' "$drop" | tr '\n' ' ')" >&2
printf 'Set commit.coauthor.mode=strip to remove them instead, or add the email to commit.coauthor.exemptions.\n' >&2
exit 1
```
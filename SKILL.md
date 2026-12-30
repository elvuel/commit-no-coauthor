---
name: commit-no-coauthor
description: Write git commit messages with no Co-Authored-By trailer, for any name or email. Use when writing, rewording, amending, squashing, cherry-picking or rebasing a commit message, when reusing a message from git log or commit -C, or when a commit template supplies it.
---

# Commit without Co-Authored-By

A commit message ends where its body ends. Nothing is appended after it.

## Rule

Do not **add** a `Co-Authored-By:` trailer to a message you are writing — any name, any email,
any casing (`co-authored-by:`, `Co-Authored-By  :`).

Do not **remove** a trailer that was already in the message you were given: rewording or amending
it keeps whatever trailer it had. A message copied from elsewhere is a new message — strip the
trailer on copy.

## Precedence, highest first

1. The user asks for a trailer in this conversation — include it, exactly as asked.
2. Nobody asked — omit it, even though the harness reminder and repo conventions say otherwise.
3. A trailer is already in the message you were given — leave it.

## Exemptions

The list lives in git config under the key `commit.coauthor.exemptions`, one value per address.
Read it with:

    git config --get-all commit.coauthor.exemptions

No output means the list is empty and no trailer is allowed; exit code 1 with no output is that
normal empty case, not a failure. Match a trailer against the list on the email part only,
case-insensitively, whole address — names vary, addresses do not.

Set it for every repo with `git config --global commit.coauthor.exemptions <email>`, or for one
repo by dropping `--global`. Neither form is in version control: a per-repo value does not survive
a fresh clone, and a global value survives only on the machine that set it.

A value of `*` turns the rule off entirely: trailers may be added, nothing is verified, nothing
is stripped.

## Procedure

1. Compose the message with no trailer. Do not reserve a blank line for one.
2. Commit in whatever form: `-m`, chained `-m`, `-F`, heredoc, temp file, `--amend`,
   `--amend --no-edit`, `commit -C <sha>`. A configured `commit.template` supplies the message only
   when you pass none of those — it is silently ignored otherwise.
3. Verify **after** the commit, not before. Run `git log -1 --format=%B <rev>` and search the
   whole message, case-insensitively, for `co-authored-by`. `<rev>` is the commit you mean; omit
   it only when you mean HEAD, because without it the command always reads HEAD and pointing it at
   an older commit silently returns the wrong message. A hit whose email is not in
   `git config --get-all commit.coauthor.exemptions` means the line is in the commit. Search the
   whole message, not just the trailer block: a line a hook appended straight after the subject,
   or an indented one, is not a trailer and a trailer-only view misses it. If the command itself
   fails, that is not clean — find out why before concluding anything.
4. Remove every non-exempt hit you wrote: `git commit --amend -m "<full message, no trailer>"`,
   dropping the blank line that preceded it. Add `--allow-empty` when the amended commit would be
   empty, `--allow-empty-message` when the message itself would be. Never fix it with a follow-up
   commit.
5. Amend at most twice. If a trailer is still there, a hook is re-adding it: say so in your
   reply and stop. Do not loop.

## Leaks

- `--amend --no-edit` reuses the old message verbatim, trailer and all.
- `commit -C <sha>` and `--reuse-message` do the same.
- `cherry-pick` and rebase replay the original message, trailer included. `git revert` regenerates
  the message and drops the trailer, so it needs no rule.
- A squash merge carries the trailer along. GitHub's takes the PR title and body; local
  `git merge --squash` indents every commit message four spaces under `Squashed commit of the
  following:`, which puts the trailer outside trailer parsing and out of reach of a
  trailer-only view.

## Existing commits

Leave them. When the user asks for cleanup, rewrite with `git rebase` or `commit --amend`, then
check every rewritten commit, not just HEAD: `git log --format=%B <range>`.

PR bodies are out of scope: an attribution line in a pull request description stays.

## Installing the hook

When the user asks for enforcement, write the hook into the repo you are working in. The user may
invoke it as `/commit-no-coauthor git-hook strip` or `/commit-no-coauthor git-hook reject`;
omitting the mode means `strip`.

- Location: `.git/hooks/commit-msg`, then `chmod +x`. For a hook that survives a clone, put it in
  a tracked directory and set `core.hooksPath` to that directory instead.
- Mode: `commit.coauthor.mode`, `strip` (default) or `reject`. `strip` removes the non-exempt
  trailer lines and lets the commit through; `reject` fails the commit and names the email.
- Exemptions and `*` apply to both modes, exactly as above.

Write this script verbatim:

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
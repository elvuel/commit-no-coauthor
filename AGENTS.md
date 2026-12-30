# commit-no-coauthor

## Default rule

Never add a `Co-Authored-By:` trailer to a commit message in this repo — any name, any email,
any casing. Do not remove a trailer that was already in the message you were given: rewording
or amending keeps whatever trailer it had.

Exemptions live in git config under `commit.coauthor.exemptions`, one email per value; a value
of `*` disables the rule. Read the list with `git config --get-all commit.coauthor.exemptions`.

After committing, verify with `git log -1 --format=%B <rev>` and search the whole message,
case-insensitively, for `co-authored-by`. Remove every non-exempt hit you wrote with
`git commit --amend`, never with a follow-up commit.

The full rule, precedence order, leak cases and repair procedure live in the
`commit-no-coauthor` skill.
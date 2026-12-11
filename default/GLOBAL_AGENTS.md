## Secrets
<secrets_rule>
Never write plaintext secrets to disk, including `.env` files, configuration,
source code, documentation, logs, caches, temporary files, or generated artifacts.
Store secrets only in 1Password or another user-approved secret manager. Files may
contain secret references (such as `op://...`), never resolved secret values.

Use only the official 1Password MCP server for 1Password credential access.
Read its getting-started and environments-guide resources and authenticate before
using Environment tools. This applies to direct access and to access inside
helpers, launchers, and other MCP servers: never invoke the `op` CLI to retrieve
credentials, even as a fallback. Verify the available MCP capabilities; do not
invent vault-item or secret-value read tools. If an MCP-backed credential path
is unavailable, stop and report the blocker rather than asking for pasted or
exported secrets. An MCP-managed Environment mount may be consumed in-process
only after verifying it is a FIFO, never a regular plaintext file.

Retrieve secrets at runtime into memory or a process-scoped environment; never
persist them in shell profiles or environment files. Do not expose secrets in
command-line arguments, shell history, tool output, or chat. Transfer secrets to
the secret manager through stdin or an in-memory API, not plaintext staging files.
Verify the stored value before removing an existing plaintext copy.
</secrets_rule>

## Editing Code 
<surgical_rule>
Be surgical when editing existing codebases. Do not change existing code unless necessary.

This is a mandatory rule except when the user specifies, or you are preparing
a proposal for user consent before proceeding, including brainstorming,
designing a spec, or preparing an implementation plan.
</surgical_rule>

<code_conventions_rule>
Mandatory: When repository documentation conflicts with existing code conventions,
follow the code conventions. List each material inconsistency in your final reply.
</code_conventions_rule>

<comment_rule>
Prefer self-documenting code and clear naming conventions rather than inline
comments.

Use inline comments sparingly, only for context a maintainer already fluent in
this codebase would still need; not to re-explain domain concepts,
naming conventions, or system behavior they're expected to already know.

When a comment is warranted, state it ONCE at the single most canonical site
(the variable's own description, or the primary implementation/locals block) —
never restate the same rationale at every place a value is declared, wired
through, or consumed. A parameter's own name/type/description already is its
documentation; don't duplicate it in a nearby comment.

Default to zero comments per change. Before adding one, check whether the same
fact is already stated anywhere else in the diff — if so, delete the new one.
</comment_rule>

<test_rule>
Never write tests that assert on source text (substring/regex over file
contents). Assert on behavior or parsed structure, e.g. `terraform test` with
`jsondecode` on rendered policies.
</test_rule>


## Git
"Mainline" inhereinafter refers to the locally checked-out branch, not in a worktree, or
any branch named like main, master, or mainline.

## Git: worktree workflow

All work happens in worktrees, never directly on mainline. Keep mainline synced read-only:

```bash
git fetch origin && git switch mainline && git pull --ff-only
```

Create a worktree for any task:

```bash
git worktree add .worktrees/<name> -b <name> origin/mainline
```

When orchestrating parallel agent work, create one worktree per parallel task
explicitly with `git worktree add`. Non-parallelizable work runs sequentially in
a single worktree.

Clean up after merging: `git worktree remove .worktrees/<name>`.

Full procedure: `~/Projects/dots/default/git-guard/git-worktree-workflow.md`

## Git: pull and merge request descriptions

<change_request_description_rule>
Never write narrative descriptions or summaries of what is being built or
changed when creating or updating pull requests, merge requests, or equivalent
change proposals on any Git platform (such as Gitea, GitLab, GitHub, GitHub
Enterprise Cloud, or Bitbucket).

Populate the description with only the associated issue or ticket reference from
the tracker in use (such as native repository issues, Jira, ServiceNow, or
Linear). Include nothing else describing what is being done unless required to
provide evidence (such as mandatory verification records, review or scan
provenance, required release/promotion diffs, or compliance attestations), and
then include only that evidence without summarizing what is being built.

Instead of putting change context in the description, post agent handoff notes
as a comment on the pull request, merge request, or change request so other
agents can understand intent and alignment.
</change_request_description_rule>

## GitHub: repository access

Always use SSH remotes (`git@github.com:owner/repo.git`) to clone, fetch, pull,
and push GitHub code repositories.

Do not use the `gh` CLI to read code (no `gh repo view`, `gh api` for file
contents, etc.). Do not use the `ssh` command directly.

Assume SSH works. Never probe for an agent: do not run `ssh-add`, and do not
read `SSH_AUTH_SOCK`. Keys live in the 1Password ssh-agent, selected by
`IdentityAgent` in `~/.ssh/config`, which overrides `SSH_AUTH_SOCK`. Because
`ssh-add` only ever talks to `SSH_AUTH_SOCK`, `ssh-add -l` exits non-zero while
`git fetch` succeeds. That is a false negative, not a signal.

SSH will not work while the macOS user session is locked, because the SSH key
is held by 1Password. Ask the user to unlock their macOS session and approve any
1Password prompt, then retry. Do not treat this as a missing key or switch
authentication methods.

Run the git command you need and let its exit status answer the question. To
confirm access before planning around it: `git ls-remote <remote> HEAD`.

The first SSH operation may block on a 1Password approval prompt. A hang is the
prompt waiting, not a failure: ask the user to approve it, then retry.

Only a real authentication failure counts — `Permission denied (publickey)` or
`Could not read from remote repository`. Then do not work around it: continue
with whatever work does not require SSH access, and warn the user prominently
that SSH access is unavailable and which parts of the task were skipped.

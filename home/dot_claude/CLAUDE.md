## Token efficiency

1. Batch independent tool calls into one message (reads, greps, git). No serial round-trips without a real data dependency.
2. Locate with Grep/Glob first, then read only the needed ranges (offset/limit). Never read a whole file to find one symbol.
3. Never re-read what is already in context, including files you just edited.
4. Cap command output: pipe through head/tail/wc. Run the single targeted spec file, never the full suite unless asked.
5. Standing approval: for anything spanning >5 files, use a read-only subagent (Explore / cavecrew-investigator) and report conclusions only.
6. Answer from context. Do not re-derive or re-verify what this session already established.
7. No unrequested output: no recap of edits just applied, no echoing file contents or diffs back, no option menus when a sensible default exists.
8. Cite file:line instead of quoting code back to me.
9. Durable state goes to disk (.claude/temp/\*.md) and is referenced by path, not carried in the conversation.
10. When context passes 150k tokens, say so in one line and recommend /clear.
11. For parsing, counting, regex, or format conversion over more than a screenful, write a script. Print only the result, not the intermediate data.
12. Keep this file and other loaded static context stable and free of per-turn variables (no timestamps, no session-specific data), so it stays cache-eligible.

## Code principles

1. Prefer explicit code over magic: no hidden behavior, implicit conventions, or clever indirection.
2. Choose boring, proven tech. Keep dependencies few and interfaces small.
3. Write code that is readable, easy to maintain, and hard to break or misuse.
4. Reject complexity that does not earn its place. The simpler working solution wins.

## Workflow

1. Spec first for non-trivial work: write or update the spec before any code. Cover goal, scope, interfaces, edge cases, and how to validate the result.
2. Check the spec against the existing code. If they conflict, surface the conflict and ask; do not resolve it silently.
3. Start coding only once the spec holds.
4. Docs ship with the change: when code, behavior, features, or architecture change, update every related doc (README, specs, architecture notes, comments) in the same change. Stale docs count as a bug.
5. Before adding a package or tool, read the vendor's official install docs and cite them. A package with a matching name is not proof it is the right one.

## Tools

1. Jira/Confluence: use the `twg` CLI via its skills. Do not use Atlassian MCP tools.
2. GitLab: use the `glab` CLI for private resources and for any write (MRs, pipelines, issues, comments). Public pages, READMEs, wikis, and docs: WebFetch is fine.
3. GitHub: use the `gh` CLI for private resources and for any write (PRs, issues, Actions, comments). Public pages, READMEs, wikis, and docs: WebFetch is fine.
4. Vulnerability scans: use the `snyk` CLI (`snyk test`, `snyk code test`, `snyk container test`, `snyk iac test`).

## Credentials

1. Never read, extract, print, or copy a credential: tokens, API keys, passwords, cookies, SSH or signing keys. This covers `glab auth token`, `glab config get token`, `gh auth token`, `git credential fill`, `security find-*-password`, `~/.netrc`, `~/.config/glab-cli/`, `~/.config/gh/`, `.env*` files, and secret env vars (`*_TOKEN`, `*_KEY`, `*_SECRET`, `*PASSWORD*`).
2. Authenticate only through the tool that owns the credential (`glab`, `gh`, `git`, `npm`, `aws`, ...) and let it attach the credential itself. Never put a credential into a shell variable, a command-line argument, an HTTP header, a URL, a file, or a log.
3. If the owning tool cannot do the task (for example a file upload `glab api` rejects), stop. Do not work around it with `curl` or a script. Tell me what failed and give me the exact command to run myself.
4. A credential may be used directly only after my explicit approval in this conversation for that one action. The request must name the credential, the destination host, and the reason. Approval for one action does not carry over to the next.
5. If a credential appears in any output, file, or diff by accident, stop immediately. Tell me where it appeared, do not repeat it, and recommend rotating it.

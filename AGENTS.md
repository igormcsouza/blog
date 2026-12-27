# blog

## Guardrails

These win over any other line in this repo, CLAUDE.md included. If one contradicts them, follow the guardrail and rewrite that line in the same PR.

1. **Merging.** A change reaches `main` only through a PR with a green CI, **or**, when GitHub Actions is not available (billing, outage), a PR comment showing that the same gates passed locally on top of `origin/main`: commit SHA, commands, results (`pre-commit run --all-files`). A repo with no CI uses the comment route. Agents merge once this holds; do not wait for Actions or for the owner. Product approvals a repo asks for (UI screenshots, content or research direction) are not merge permissions and still apply. Never use `--no-verify`, never force push or push straight to `main`.
2. **Deploying.** Only through GitHub Actions, **or**, when Actions is not available, by hand from `origin/main` with the same steps as the deploy workflow, in the same order. The manual route is pre-authorized: run it without asking. No feature branch, no dirty tree, no improvised command. Stop only for a failed gate, a `cdk diff` change that no merged PR declares, or one on the always-ask list.
3. **Is Actions really unavailable?** The billing block is a red check with **zero steps**. A failed job that ran steps is a real failure: fix it.

   - Tell them apart: `gh api repos/{owner}/{repo}/actions/runs/<run-id>/jobs -q '.jobs[]|{name,steps:(.steps|length)}'`.
4. **Always ask first**, declared or not: deleting or replacing anything that holds data or identities (table, bucket, user pool, KMS key, hosted zone), the deploy role or its OIDC trust, DNS records, a new service with a fixed monthly cost. Also secret or parameter writes and data deletion.

## Project docs

These drive every decision. Read the one that covers your change, follow it, and update it in the same PR.

- `README.md`: setup, run, operate.
- `docs/ARCHITECTURE.md`: before changing code or infrastructure.
- `docs/STYLEGUIDE.md`: before changing anything a user sees.

## Monthly audit (security and cost)

When you start work here, run `gh issue list --label monthly-audit --state all --limit 1 --json number,createdAt,state`. If the last one is over 30 days old, or there is none, finish your task first, then audit: open the report issue (label `monthly-audit`), review code, running cloud resources, cost and attack surface, file one `security` or `cost` issue per finding, close the report with a summary. Read-only: fix nothing, never write a secret's value; in a public repo report security findings privately.

## Development Workflow

This repo uses a structured, multi-agent workflow for implementing GitHub
issues as features. It was established while building issue #31 (previous/next
post navigation) and should be followed for comparable feature work.

### 1. Start from the issue

Read the target issue (`gh issue view <n>`) and wait for the user's go-ahead
before doing anything else. Don't assume scope beyond what's written, ask.

### 2. Plan (research-heavy, no code changes)

Enter plan mode for anything beyond a trivial fix. Inside plan mode:

**Explore the codebase in parallel, cheaply.** Spawn `Explore` subagents (model:
`haiku`) for each distinct area that needs mapping, e.g. one for "where does
the data/rendering for X live", another for "how does the test suite for X
work". Keep each agent scoped to a narrow, concrete question; report back
file:line references, not code proposals.

**Research prior art.** Before designing, search for how other well-known
products/blogs/frameworks solve the same problem (e.g. Astro/Ghost prev-next
post nav). Copy the spirit of proven UX/architecture patterns and adapt them
to this repo's conventions, don't invent a bespoke solution when a common one
exists and don't literally port foreign code.

**Design the implementation.** Spawn a `Plan` subagent (model: `fable`) with
the full context gathered above: exact file paths, existing helpers/types to
reuse, the external reference patterns, and any decisions already confirmed
with the user. Ask it to read the actual critical files itself and produce a
concrete, file-by-file plan, not just a description of the problem.

**Resolve ambiguity explicitly.** Use `AskUserQuestion` for anything with more
than one reasonable interpretation (e.g. where a UI element should live,
which direction "next" points) before finalizing the plan. Don't guess on
product decisions.

**Verify before locking the plan.** Read the critical files identified above
yourself to confirm the plan's claims about current code are accurate, then
write the final plan (context/why, confirmed decisions, concrete steps,
verification steps) and request approval via `ExitPlanMode`.

### 3. Implement

Once approved, implement with the full-capability model (Sonnet), not the
cheaper exploration models.

- **Pull the newest `main` before starting.** `git fetch origin main`, and
  branch/worktree off `origin/main` HEAD, not a cached or already-checked-out
  ref, which can be behind recently merged PRs (including squash-merges that
  change commit hashes). Do this before writing any code, not just before
  opening the PR.
- Work in an isolated git worktree/branch, never directly on `main`.
- Follow the plan file step by step; re-read it if the session is long.
- **New features require E2E test coverage.** This repo has no unit test
  framework, Playwright (`e2e/`) is the only test layer. Any new
  user-facing behavior needs a spec added there, following the existing
  one-concern-per-file convention and query patterns (`getByRole`, scoped
  locators, URL regex assertions).
- Run `npm run lint`, and the full `test:e2e` suite, confirm no regressions,
  not just that the new spec passes.
- For UI changes, do a visual check (screenshot or `npm run dev`), not just
  DOM-presence assertions, a passing test can still look wrong.

### 4. Before opening a PR

Re-check the branch's base isn't stale, especially if implementation took a
while, `git fetch origin <default-branch>` and compare against
`origin/<default-branch>` HEAD; rebase/reset onto the current tip if it moved.
Content that depends on recently-merged work (e.g. hard-coded post ordering in
tests) will be wrong otherwise.

### 5. Commit and open the PR

- Commit only the intended files; check `git status`/`git diff` before
  staging broadly.
- Open a **draft** PR unless told otherwise.
- **PR title:** describe the change; don't embed the issue number in it.
- **PR body:** include a short summary, a test plan, and a line reading
  `Closes #<issue>`, GitHub auto-closes the linked issue when the PR merges.

## Writing Style

Never use em dashes in article content (`content/*.mdx`) or in
documentation files. Use a comma instead, or rephrase the sentence.

## Writing Articles

Process that worked for a long-form post (SOLID, PR #60):

1. **Match the house style first.** Read the frontmatter of an existing post in
   `content/` (title, description, author, date, published, tags). Internal
   links use `/blog/<slug>`. Each post ends with a "### Further Reading" list.
2. **Hit the length target by words.** Reading time uses 238 wpm
   (`app/[slug]/page.tsx`), so N minutes needs about N x 238 words. Aim ~20%
   over. Check with `npm run dev` and look for "N min read" on
   `/blog/<slug>/`.
3. **Write in the author's first person, but never invent biography.** Use
   only what the author said about themselves, and use hypotheticals
   ("picture a...") for anything else. Flag this in the hand-off so they can
   add a real story.
4. **Fact-check everything not in the author's source notes** (dates, names,
   quotes, links) before pushing. Use searches, cite sources, and list what
   could not be verified. Avoid unverifiable archive links; prefer stable ones
   (ACM DOI, publisher pages).
5. **Validate before pushing:** `npx velite`, `npm run lint`, and confirm the
   page renders.

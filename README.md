# Harness flow

An issue reaches beta with no one touching it; prod waits for you. Add `harness:ready` and Claude
builds it, checks run, and the pull request merges itself into `main`, which Railway deploys to
beta. Mark several ready and they queue, each starting once the one before it has merged. Prod
changes only when you merge the "Release to prod" pull request.

This is how the Laser Lobster Games repository, which is private, builds its games with [Claude Code](https://claude.com/claude-code) in GitHub Actions.

The same page as a styled web page: **[jeremywall.github.io/laser-lobster-public/harness-flow.html](https://jeremywall.github.io/laser-lobster-public/harness-flow.html)**

```mermaid
flowchart TB
  subgraph you["You"]
    direction LR
    ready(["Add harness:ready<br/>to an issue"])
    mention(["Comment @claude<br/>on a harness PR"])
    release(["Merge Release to prod<br/>when beta looks good"])
  end

  subgraph actions["GitHub Actions"]
    direction LR
    harness["harness.yml<br/>oldest ready issue first<br/>one at a time, 100 can queue<br/>also daily at 09:17 UTC"]
    claude["claude.yml<br/>makes the asked change"]
    checks["checks.yml<br/>typecheck, test, build"]
    automerge["harness-automerge.yml<br/>merges, closes the issue,<br/>clears its labels"]
    releasepr["release-pr.yml<br/>opens or updates it"]
    cleanup["harness-cleanup.yml<br/>clears labels when<br/>a person merges"]
  end

  subgraph branches["Branches and sites"]
    direction LR
    pr(["harness/issue-n PR<br/>opened by claude[bot]"])
    main(["main"])
    rpr(["Release to prod PR<br/>main into release"])
    rel(["release"])
    beta(["beta site"])
    prod(["prod site"])
    tag["release-tag.yml<br/>tags it, writes notes"]
  end

  ready -- starts --> harness
  harness -- "pushes branch, opens PR" --> pr
  mention -- starts --> claude
  claude -- "pushes to the branch" --> pr
  pr -- starts --> checks
  checks -- passed --> automerge
  automerge -- merges --> main
  automerge -- runs --> releasepr
  automerge -. "after the merge, the next queued run starts" .-> harness
  releasepr -- "opens or updates" --> rpr
  release -- merges --> rpr
  rpr -- moves --> rel
  main -- "Railway deploys" --> beta
  rel -- "Railway deploys" --> prod
  rel -- starts --> tag

  classDef person fill:#10223a,color:#fff,stroke:#10223a
  classDef hot fill:#ff7a1a,color:#10223a,stroke:#ff7a1a
  class ready,mention,release person
  class automerge hot
  linkStyle 5,6,7,8 stroke:#ff7a1a,stroke-width:2px
```

Dark boxes are what you do, square boxes are workflows in `.github/workflows/`, and rounded boxes
are branches, pull requests and sites. The orange path is auto-merge and the queue.

## The life of an issue

1. **File an issue.** Pick a template: Bug, New game, Feature or Harness. It adds a `ticket:`
   label.
2. **Add `harness:ready`.** The only thing that starts work. `harness.yml` takes the oldest
   ready issue and marks it `harness:in-progress`.
3. **Claude builds it** on `harness/issue-<n>`: Opus for new games and features, Sonnet for the
   rest. It commits and pushes as it goes, bumps versions, runs typecheck, test and build, and
   opens a pull request.
4. **Blocked or failed?** If it has questions it changes nothing and labels the issue
   `harness:blocked`. Answer, then add `harness:ready` again; the next run builds on whatever the
   last one pushed.
5. **Checks run.** `checks.yml` runs typecheck, test and build on the pull request. Comment
   `@claude` to ask for changes; each push runs checks again.
6. **It merges itself.** `harness-automerge.yml` merges the pull request into `main` once
   checks pass on its latest commit, and closes the issue. Mark it a draft to hold it.
7. **The next one starts.** The run waits for its pull request to merge, up to 20 minutes, then
   ends. The next queued run takes the next oldest ready issue from the updated `main`.
8. **Beta, then prod.** Railway deploys `main` to beta. Merge "Release to prod" when it looks
   good; Railway deploys prod and `release-tag.yml` tags it.

## Every workflow, what starts it and what it does

| Workflow | Starts when | Does |
| --- | --- | --- |
| `harness.yml` | `harness:ready` added to an issue; daily at 09:17 UTC; **Run workflow**. Runs queue, up to 100 | Works the oldest ready issue with Claude Code, opens a pull request and waits for it to merge. One run at a time. |
| `checks.yml` | Any pull request; any push to `main` | `pnpm typecheck`, `test` and `build`. |
| `harness-automerge.yml` | A `checks.yml` run on a pull request finishes | Merges a passing `claude[bot]` pull request from `harness/issue-<n>` into `main`, closes the issues it links, clears their labels and runs `release-pr.yml`. |
| `claude.yml` | A comment or review on a pull request that mentions `@claude` | Makes the asked change and pushes it to the same branch. |
| `harness-cleanup.yml` | A pull request is merged by a person | Removes the `harness:` label from the issues it closes. |
| `release-pr.yml` | A push to `main`; run by `harness-automerge.yml` | Opens or updates the one "Release to prod" pull request with versions and changes. |
| `release-tag.yml` | The `release` branch moves | Tags the release and makes a GitHub Release with the notes. |

## Worth knowing

- **Ready issues queue up.** Every `harness:ready` label queues a run (`queue: max` keeps up to
  100). Each run waits for its pull request to merge before ending, so the next starts from a
  `main` that has it and they don't conflict.
- **Auto-merge makes its own follow-ups.** It merges with the workflow token, and a merge made
  that way starts no other workflows and doesn't act on "Closes #n". So it closes the linked
  issues with a "Closed by #n" comment, clears their labels and runs `release-pr.yml` itself.
- **Only harness pull requests merge themselves.** It needs a `claude[bot]` pull request from
  `harness/issue-<n>` into `main`, not a draft, with checks passed on its current commit. Your
  own pull requests and the release pull request wait for you.
- **The harness can't change workflows.** The Claude app can't push to `.github/workflows/`, so
  those tickets end `harness:failed`. Do them from a local session.
- **A stuck pull request holds the queue for 20 minutes at most.** If it fails checks, has a
  conflict or is a draft, the run stops waiting and the next issue starts. Fix it with
  `@claude`, or close it.
- **It saves progress as it goes.** Until the branch has a pull request, Claude commits and
  pushes each finished part, so a run cut short by the turn cap, the time limit or a usage limit
  leaves work the next run builds on. Once a pull request exists it pushes only finished work,
  because a push whose checks pass merges itself.
- **No helper agents.** A run ends when Claude's turn does, so work handed to background agents
  was lost (#172). `harness.yml` and `claude.yml` turn the Agent tool off, and the harness is
  told not to run commands in the background. Big jobs take longer, but nothing is stranded.
- **No branch protection.** The repository is private on the Free plan, so GitHub's own
  auto-merge can't wait for checks. `harness-automerge.yml` does the waiting.

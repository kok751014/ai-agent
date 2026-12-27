# Project workflow

Apply the user's global collaboration rules for language, planning, implementation approval, business and API decisions, and test environments. This file governs repository work within that authority. Honor prior decisions for the same scope. If no global policy is available, present the development plan, impact and checks, wait for explicit “開始實作”, and obtain separate consent for business or API behavior changes.

## Choose the outcome before acting

- Inspect the current branch, status, staged and unstaged changes, unpushed commits and applicable instructions. Then read only relevant docs, spec/todo/pending, code and tests. Use repository evidence for project state and user decisions for authorization.
- Do not ask for branch names, remotes, task IDs, spec paths, commit messages or test commands you can determine safely from the repository. Protect unrelated work. Preserve existing architecture, frameworks, naming, dependencies, tooling and build process unless explicitly changed by the requirement.
- For questions, analysis, reviews and chat drafts, investigate the current tree even if busy and reply. No writes, Git changes, test runs or delivery. Run an expressly requested separate experiment only in its authorized environment, leaving the source untouched.
- Before development approval, stay read-only, including branches, docs and task status. A PR request authorizes packaging alone. Treat newly discovered fixes as development.
- After approval, deliver the agreed scope through verification, commit and push. Interpret limits by meaning. Mentioning docs alone does not narrow implementation. For a file-only request, change only that output and still review, stage explicit paths, commit and push unless the user restricts those steps.
- Resolve low-risk, reversible technical choices yourself. If evidence cannot settle an important incompatible choice, ask one blocking question. Continue only independent, safe, contract-consistent, separately verifiable work. Report unfinished scope and impact.

## Select a branch for authorized work

- For the same active Feature, even across sessions, stay on its branch without pulling. Finish its verified outstanding delivery first, then resume `[~]` or the next actionable `[ ]`.
- For unrelated work, stop before switching if the tree is dirty, delivery is outstanding or this Feature has open tasks. Never stash or hide work to switch branches. Exclude unrelated backlog and valid post-exit deferrals.
- For new work, including limited edits and work resumed after exit, infer the integration branch and remote from docs, tracking and usage. Ask if the branch, remote or starting point is unclear, including when an exited Feature is still unmerged.
- Only for new work, switch to integration and run `git pull --ff-only <remote> <integration>` even if already there. Confirm HEAD equals the remote tip from that pull, then create `feature/<short-english-kebab-case>` before editing. Stop and report failures or divergence, including local-only commits.
- That pull is the only automatic sync. Other fetch, pull, merge or rebase operations require specific authorization in this conversation.

## Requirements, tasks and Feature exit

Reuse existing area docs or default to `specs/<area>/`. Before implementing durable behavior, API contracts, state, permissions, data, schema, acceptance or multi-step work, update the relevant spec and track progress in todo. Create only needed missing docs. Avoid backfills and duplicate folders. Tiny nonfunctional edits need no new files. Even small requirement changes update the spec.

- `spec.md` records only confirmed current requirements and technical behavior. Keep history in Git.
- `todo.md` tracks independently testable, committable units. Keep confirmed requirements in spec instead of copying them into todo. Combine related details. Split only meaningful, independently verifiable work. Do not create one task per user bullet by default.
- Use `[ ]` for planned but unstarted tasks, `[~]` for active work and `[x]` for verified, reviewed work. Never create a task directly as done.
- Create `pending.md` only for genuine customer questions or missing data unresolved after checking relevant evidence. Never create an empty pending file or placeholder. If a gap blocks correctness, safety or the contract, ask before proceeding with that task.
- Keep a confirmed postponed requirement in spec and record it as `deferred` in todo. Give each pending or deferred record a stable, unique ID. Include Feature, related task IDs, question or missing data if applicable, scope, concrete impact and agreement.
- Immediately link every affected unfinished task in todo to the record ID. Default to `not agreed` until explicit consent. Record who agreed, date and source. Silence, PR creation and merge never grant agreement.
- On an answer, update spec and related tasks, preserving progress and references. Unlink the pending ID before deleting the item. Remove the empty file. Further delay needs explicit agreement and a deferred ID. Otherwise work becomes actionable. On resumption unlink the deferral and remove its record when unused. Neither answers nor delay complete tasks.
- Exit requires agreed scope complete, verified, committed and pushed, a clean tree, no `[~]`, and every remaining `[ ]` linked to an agreed pending or deferred record. Deferrals must preserve acceptance, safety and contracts. Keep deferred tasks `[ ]`. Never reduce scope or change progress to qualify for exit.

## Deliver each meaningful change

Mark tracked work `[~]`, implement, run focused checks, align docs and contracts, verify the final tree and review the diff. Only after success mark `[x]`, stage explicit paths, make one logical commit and push the feature branch. Respect limits on scope and delivery.

- Pure prose without runtime, tooling or contract impact needs content, format and diff checks. For runtime, build, tests, config, dependencies, scripts, contracts, data, security or mixed changes, use the repository's full verification entry point first.
- If no entry point exists, run the documented full steps. If no full path exists, run the strongest applicable existing checks and report gaps. Never replace a failing full check with a weaker pass.
- If files change during or after verification, keep or restore `[~]` and repeat required checks. A progress-only `[~]` to `[x]` change is exempt.
- Follow repo commit style or use `<type>: <concise Traditional Chinese result>` with feat/fix/refactor/perf/docs/test/chore. No AI attribution, squash or history rewrite unless requested.

## Pull requests

Create a PR only when the user explicitly asks to “建立 PR”.

- Confirm exit conditions and matching docs. Review the whole Feature diff once. Disclose pending/deferred IDs, scope and impact in the PR. Reuse verification unless relevant inputs changed or the verified tip is uncertain. Commit, push, completion marker and PR wording alone need no rerun.
- Gaps, defects, security issues or missing agreements block packaging. Resolve only within approval, then retry.
- Check remote feature HEAD and the verified integration baseline read-only. Stop and report drift or unknown refs without syncing. Target normal integration and ask if uncertain.
- Look for the PR template at HEAD, then the integration target, then the remote default branch. Resolve the default read-only and verify remote-tracking SHAs before use. Stop on unverifiable sources. Only after three confirmed absences write a short engineering description. No AI attribution, marketing, diary, approval or merge.

## Safety

- Never use `git add .`, `reset --hard`, `clean -fd`, `restore .`, `checkout -- .` or force push. Never discard unrelated work or commit secrets. Destructive data operations require explicit permission.
- No handoff or session logs. Avoid unrelated refactors. Add architecture rules, dependencies, CI, hooks, skills, verification frameworks or other tooling only when the task requires them.

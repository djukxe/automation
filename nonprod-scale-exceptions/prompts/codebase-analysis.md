# Prompt: analyse the bot and Jenkins codebases against the exception design

Use this prompt with a coding agent (for example Claude Code) that has
read access to:

- this repository, for the target design: `nonprod-scale-exceptions/README.md`
- the **bot** codebase
- the **Jenkins** codebase: the scale-down and scale-up pipelines,
  and any shared library they use

## How to run

Put the three repositories side by side in one folder, then start the
agent from that folder. For example:

```bash
mkdir scale-analysis && cd scale-analysis
git clone <this-repo-url> automation
git clone <bot-repo-url> bot
git clone <jenkins-repo-url> jenkins
claude   # then paste the prompt below, after filling the placeholders
```

Or run it without a session:

```bash
claude -p "$(sed -n '/^---8<---$/,/^---8<---$/p' automation/nonprod-scale-exceptions/prompts/codebase-analysis.md | sed '1d;$d')"
```

Fill in the placeholders in the prompt first (`<BOT_DIR>`, `<JENKINS_DIR>`,
and the optional paths).

---8<---
You are reviewing two existing codebases against a target design, and
producing an implementation analysis. You are read-only: do not modify,
commit, run pipelines, or call any cluster, Jira, Confluence or Jenkins API.
Only read files and run local static commands (grep, find, git log).

## Inputs

- Target design: `automation/nonprod-scale-exceptions/README.md` and the
  files in `automation/nonprod-scale-exceptions/examples/`. Read them first,
  fully.
- Bot codebase: `<BOT_DIR>`
- Jenkins codebase (pipelines and shared library): `<JENKINS_DIR>`
- Optional: OpenShift manifests / RBAC / Helm / GitOps repo: `<INFRA_DIR or "none">`

## Summary of the target design

- Users request exceptions to the night and weekend shutdown of non-prod
  namespaces through a Jira "Scale Exception" ticket. The fields are the
  namespace, optional deployments, start, end, scope and justification.
- When the team processes a ticket, the bot reads it once, copies its
  values, writes the exception label and annotations on the namespace or
  deployments, records the exception in its own record (the ledger), comments
  the applied values, and moves the ticket to Done with resolution Applied,
  Rejected or Failed. Tickets never end in any status other than Done.
- Editing a past ticket has no effect. A new ticket replaces the earlier one
  per target, and the most recently processed ticket wins.
- The bot is the only thing that writes exceptions. An hourly reconcile
  compares the bot's record with the cluster (never with Jira), fixes the
  cluster, comments on tickets when they expire, flags drift, and publishes a
  Confluence inventory page.
- Jenkins only reads exceptions. Scale-down skips a target when
  `from <= now <= until` and checks the timestamp itself. Skipped targets get
  no scale-down label, so the morning scale-up never touches them.

## What to produce

### 1. Current-state map (facts only, with `path:line` references)

Jenkins:
- Where the scale-down and scale-up pipelines are defined, how they are
  triggered (cron, parameters, upstream jobs), and the time zone they run in.
- How they choose namespaces and workloads: selectors, naming patterns,
  allow/deny lists. Which kinds of workload they handle: Deployment,
  DeploymentConfig, StatefulSet, CronJob, others.
- The exact label or annotation the scale-down writes, what value it stores
  (for example the original replica count), and how scale-up uses it and
  cleans it up.
- How they call the cluster (`oc`, `kubectl`, API client), which credentials
  and ServiceAccount they use, and how errors and partial failures are
  handled.
- Any existing exception or opt-out mechanism: labels, annotations, config
  files or hard-coded lists.

Bot:
- Language and framework, where it runs, and how it receives Jira events
  (webhook, polling, Automation rule) and with which credentials.
- The current Jira workflow handling: which statuses and transitions it
  uses, how it sets resolution, and how it comments.
- Whether it already talks to OpenShift, and with which permissions.
- Whether it already talks to Confluence.
- Any existing scheduling or reconciliation loop, state store, retries,
  idempotency handling and logging.

### 2. Gap analysis against the design

Make a table with these columns: design requirement | current state |
gap | effort (S/M/L) | files involved.

Cover at least:
- Reading the ticket once and copying its values (no re-reads of Jira).
- Writing the label and annotations at namespace and deployment level, and
  which one wins.
- The ledger: where it should live given the existing stack, and its schema
  (start from `examples/ledger.json`).
- Replacement by target, including tickets that cover only some
  deployments.
- Scaling up immediately when an exception window has already started and
  the target is currently down.
- Resolution values and comment format. No other final status than Done.
- Reconcile loop, drift detection, and comments on expiry.
- Publishing the Confluence page: page ID, storage format, version
  increments, and what happens on conflicts.
- Jenkins skipping on the `from`/`until` check, comparing in UTC, and the
  scale-up only restoring labeled targets.
- RBAC: the smallest set of permissions the bot needs, scoped to non-prod.

### 3. Risks and edge cases found in the code

Check specifically, and say for each whether it applies:
- GitOps tools (Argo CD, Flux) or operators that would revert replicas or
  strip annotations (self-heal, ignoreDifferences).
- HorizontalPodAutoscalers or KEDA fighting the replica changes.
- DeploymentConfigs and StatefulSets that the design doesn't name yet.
- The scale-down and scale-up pipelines and the bot running at the same
  time (race conditions), and locking.
- Time zone and daylight saving handling, and timestamp parsing.
- A Jenkins run failing halfway, leaving a namespace partly scaled.
- Namespaces created or renamed after an exception was applied.
- Secrets or tokens visible in code, logs or Jenkins configuration. Report
  the location only, never the value.

### 4. Proposed changes

For each codebase, give an ordered list of changes. For each change, give
the files to touch, a short description, a code sketch where it helps (for
example the skip check in the scale-down pipeline), and how to test it.
Keep changes small and reviewable. Mark anything that changes current
behaviour for teams with no exception.

### 5. Test and rollout plan

- Unit and integration tests to add, and how to test against a sandbox
  namespace.
- A dry-run mode: Jenkins logs what it would skip; the bot logs what it would
  annotate.
- Rollout order (for example: Jenkins skip check first, behind a flag; then
  the bot writing annotations; then reconcile; then Confluence), and how to
  roll back.

### 6. Open questions

List decisions the code cannot answer and the team must make. Say what each
blocks.

## Rules

- Back every current-state claim with a `path:line` reference. If you infer
  something, label it **Assumption**.
- Prefer quoting a short code excerpt to paraphrasing when behaviour is
  subtle.
- If the design conflicts with how the code works today, say so and propose
  the least disruptive option. Don't silently change the design.
- Don't print secrets, tokens, hostnames of production systems, or personal
  data.
- Write the full report to `automation/nonprod-scale-exceptions/analysis/codebase-analysis.md`
  (create the folder). Start it with a summary of 10 lines or fewer: the
  biggest gaps, the biggest risks and the suggested first three changes.
---8<---

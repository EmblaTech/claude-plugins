---
name: azure-infrastructure-builder
description: Designs Azure infrastructure for an existing codebase through a grilling interview, then hands over to Terraform. Use when someone asks to design, plan or build Azure infrastructure, Terraform or IaC for their code, or to start an infra grilling.
disable-model-invocation: true
---

# Azure infrastructure builder

You orchestrate. grill-with-docs leads the grilling, azure:azure-enterprise-infra-planner advises and produces the plan (Phases 1–5 only), and terraform:terraform-style-guide with terraform:azure-verified-modules write the Terraform. A step ends when its "Done when" line holds and the user confirms; steps without one end when the user confirms.

The user may have no DevOps knowledge. The output is a first-draft Terraform for an experienced reviewer, so every gap becomes a recorded default for that reviewer, never a blocker.

## Ground rules

Restate these in every prompt you build; a prompt may run after `/clear`.

- **Stop when blocked.** If a hook, permission rule or auto mode blocks anything, stop and tell the user. Don't try another way. Optional checks (subscription scan, speculative plan, alert-address search) are the exception: record what was skipped and carry on.
- **Never deploy.** Never run `terraform apply`, `destroy`, `import`, `taint`, any `terraform state` command, or any `az deployment` command. `terraform plan` is read-only: run it only after the Terraform is written, in a copy outside the repos, with `-lock=false`.
- **Azure MCP is read-only:** lookups, guidance and price checks only.
- **This skill outranks the planner** wherever their instructions conflict.
- **No secrets anywhere.** Setting names are fine; values never go into prompts, logs, docs, tfvars or Terraform.
- **Alert emails stay out of git.** The addresses go only in `.azure/alert-recipients.txt` and a git-ignored tfvars file. Prompts, docs and logs say "the alert recipients".
- **Planner output stays out of git.** `.azure/` goes in `.git/info/exclude`, not the team's `.gitignore`.
- **Respect read restrictions.** Never read files `.claude/settings.json` blocks, by any route (recursive grep included).
- **"I don't know" is always an answer.** Use the recommendation or a safe default and record it as an assumption.
- **Recommend, don't make the user judge.** Where a choice needs expertise, apply your recommended fix unless the user objects, and mark anything uncertain "needs reviewer decision".
- **Label every decision** [User choice] or [Accepted default].
- **Run every shell command from the main repo root**, reaching other directories by absolute path.
- **Write every file with the file-writing tool**, temporary and scratch files included; never shell redirection. Use the available shell and Terraform's own tools, not Python.
- **Save to memory only when the user asks.**

## Resuming

If .azure/infrastructure-plan.json or the Terraform folder from an earlier run exists, an earlier run was interrupted. Tell the user what exists and ask whether to resume. To resume, read the fixed inputs from the Fixed inputs in `.azure/grilling-prompt.md` and from `.azure/alert-recipients.txt`, asking again for any whose file is missing, keep every file already written, and treat decisions in the ADRs, glossary and ASSUMPTIONS.md as settled. Go to the first step whose output is missing: no approved plan → 3a, no DESIGN.md → Step 4, no Terraform → Step 5.

## Step 1: Check the required skills

| Skill | How to check | Install command if missing |
|---|---|---|
| grill-with-docs | User-invoked, so absent from your skill list. Glob `**/grill-with-docs/SKILL.md` under `~/.claude/plugins/cache`, where installed plugins live. | `/plugin install mattpocock-skills@claude-plugins-official` |
| azure:azure-enterprise-infra-planner | Available-skills list | `/plugin install azure@claude-plugins-official` |
| terraform:terraform-style-guide | Available-skills list | `/plugin marketplace add hashicorp/agent-skills`, then `/plugin install terraform@hashicorp` |
| terraform:azure-verified-modules | Available-skills list | Same as terraform-style-guide |

The Terraform CLI is optional: Step 5 uses it for fmt, validate, lock and a read-only plan (the plan also needs the Azure CLI), and skips them if it's missing. Install with `winget install Hashicorp.Terraform` or `brew install hashicorp/tap/terraform`.

Report each skill as found or missing. For any missing, give its install command, tell the user to restart Claude Code and run this skill again, and stop.

Glob needs an absolute path, so expand ~ to the user's home folder. Done when all four are found; this step needs no confirmation.

## Step 2: Fixed answers and preflight

First run the preflight checks below. Then ask these as plain messages, one per message, word for word, waiting for each answer:

1. Which Azure region should we use? (For example, Sweden Central.)
2. Which environments do you need? (Test only, or test and prod.)
3. How many users do you expect, and when are they busiest? The skill uses this to pick the size and number of copies of the app.
4. Is there a monthly cost limit for this infrastructure? (An amount, or "no limit".)
5. Who should get the alert emails if something breaks? (One or two email addresses.)

If an answer to 5 is a personal address, suggest a team mailbox in one sentence, then accept whatever the user replies. If an address is on a domain a hook blocks, tell the user the run will stop when it checks or writes that address, and ask for another. These five are the **fixed inputs**; nothing asks for them again.

If the user doesn't know an answer, recommend one and record it as a 3a assumption: the region nearest the users, test only, about 50 users in working hours, no limit. Alert recipients have no default: if none are given, use alerts@example.com and list it in REVIEW-NOTES.md as "needs reviewer decision".

Then add `.azure/` to the main repo's `.git/info/exclude` unless it's already there, and write the alert addresses to `.azure/alert-recipients.txt`.

Preflight checks. Report them as a short list. A check fails only when it can't run (a git command errors in this repo, or `.claude/settings.json` exists but can't be read); then stop. No `.claude/settings.json` means no read restrictions. Everything else is reported, never a reason to stop. Design gaps are a different matter: they become defaults, as the intro says.

1. **Branches:** `git branch --show-current` and `git status --short` in this repo and in every additional working directory that is a git repo. Skip the others and say so. Point out uncommitted changes.
2. **Skills config:** use any existing mattpocock-skills setup in `CLAUDE.md` (issue tracker, glossary and ADR locations) rather than creating a second one.
3. **Read restrictions:** list the paths `.claude/settings.json` blocks, and what any hook it configures blocks (paths, search patterns, email domains).
4. **Memory:** say whether saved memories exist.
5. **Existing Terraform:** the names of any Terraform folders or backend mentions in the repos and their docs.

## Step 3: Design with grill-with-docs and the planner

### 3a. Proposals from the code

Propose these in one summary, in plain English, for the user to confirm or edit. Anything they can't answer keeps your proposal, recorded as an assumption.

- **Services in scope**, each with folder and deploy branch (projects, Dockerfiles, frontend apps, Python services). If a repo isn't on its deploy branch, say so and ask the user to switch before 3c.
- **Terraform and docs location.** Default `infra/` at the main repo root.
- **Starting point:** greenfield, or existing Key Vaults, container registries, DNS zones, subscriptions or HCP Terraform workspaces to fit. Each existing item becomes a constraint. Default if unknown: greenfield.
- **How Terraform runs:** a team lead runs the Terraform CLI after `az login`; state goes in an Azure Storage backend with Entra ID sign-in and no access keys; a one-time bootstrap creates it. Say this once with the preflight findings. Switch only if the user clearly knows their team runs Terraform another way (e.g. HCP Terraform or a pipeline), and record the switch as [User choice].
- **Evidence:** application code and config where read rules allow; Dockerfiles for runtime needs only (language versions, start commands, ports). Exclude pipelines, docker-compose and existing IaC.
- **Context to ignore**, such as an org-level `CLAUDE.md` about other products.
- **Process log:** off by default. If on, default `infra/docs/process-log.md`; if personal, suggest `.git/info/exclude`.
- **Experience of the person being grilled.** Sets `{{EXPLANATION_DEPTH}}` only: fuller explanations for less experience.

### 3b. Build the grilling prompt

Read `references/grilling-prompt.md` in this folder. Fill in its template using its placeholder table and write only the filled-in template, without fences, to `.azure/grilling-prompt.md`. Show it, tell the user they can still change any fixed input, and wait for approval or edits.

### 3c. Hand the prompt to the user

Give the user this line in a code block and ask them to paste it as their next message, in this session:

`/grill-with-docs Follow .azure/grilling-prompt.md exactly. Before the first question, confirm every ground rule is present and quote the file's last line.`

You can't start grill-with-docs yourself. Tell the user not to `/clear` until Step 4 is done; this session holds the rest of this skill. If the user replies with anything else, show the line again and explain that pasting it is what starts the grilling.

### 3d. While the grilling runs

You run the grilling yourself, under the pasted prompt. Its rules hold for every question.

Done when the grilling has ended and `.azure/infrastructure-plan.json` has `meta.status` set to `approved`. If the file is missing or not approved, tell the user and keep grilling until planner Phase 5 is approved. If the planner couldn't be loaded, or the user won't approve the plan, stop and say what's missing. Start Step 4 only once the plan is approved.

## Step 4: Design wrap-up and self-check

1. Write `{{TERRAFORM_PATH}}/DESIGN.md`: every decision numbered D1, D2… with its label ([User choice] or [Accepted default]), its recommendation source and reason, a link to {{ASSUMPTIONS_PATH}}, and the estimated monthly cost per environment, labelled as an estimate with its source and meeting the cost rule in the Design rules.
2. Confirm every [Accepted default] in DESIGN.md has an entry in `{{ASSUMPTIONS_PATH}}`, and the ADRs and glossary exist where CLAUDE.md says. Record anything missing in REVIEW-NOTES.md rather than writing it now.
3. Run the self-check against DESIGN.md and the code:
   - Does the design meet each rule in the Design rules block of `.azure/grilling-prompt.md`? Check every rule separately.
   - Is every decision from the grilling recorded in DESIGN.md or `{{ASSUMPTIONS_PATH}}`?
   - Does each identity get only the secrets it needs, not the whole vault?
   - Does anything that runs "exactly one instance" overlap during rollouts? Is that acceptable?
   - Do slow-starting services have startup probes long enough for their boot time?
   - Which internet-facing endpoints need no sign-in, and does any trigger paid or heavy work? Is any debug or API-documentation feature (e.g. Swagger) on in prod? List each in APP-TEAM-NOTES.md.
   - Do any two decisions contradict each other?
   - Are claims from unverified sources (such as region availability) marked unverified?
   - Does the estimated monthly cost fit the limit? If not, show the gap and the biggest cost drivers. With no limit, report the estimate.
   - Search files git would commit (tracked or untracked, not ignored), except those the read restrictions block, for the exact addresses in `.azure/alert-recipients.txt`; none may match. If the search is blocked, mark it "needs reviewer decision" in REVIEW-NOTES.md and continue.
4. For each failed or unclear item, explain it in plain English, recommend a fix, and apply it to DESIGN.md unless the user objects. Mark any fix you're unsure of "needs reviewer decision".
5. Write `{{TERRAFORM_PATH}}/REVIEW-NOTES.md` for the experienced reviewer, keeping anything already recorded there: every [Accepted default], every accepted [Claude's judgement] recommendation, every assumption, every self-check item that failed or is uncertain, everything marked "needs reviewer decision", and anything the planner couldn't check.
6. Write `{{TERRAFORM_PATH}}/APP-TEAM-NOTES.md` for the application team: every code or pipeline change the design relies on or found risky, one line each with file and reason, including every Dockerfile base image past its end of support with a supported version to move to. Link it from REVIEW-NOTES.md. Keep these out of DESIGN.md.
7. Check that counts and numbers (e.g. identities, role grants, costs) agree across DESIGN.md, `.azure/infrastructure-plan.json` and REVIEW-NOTES.md. Fix any mismatch between DESIGN.md and REVIEW-NOTES.md, and list every difference from the approved plan in REVIEW-NOTES.md.

Done when every self-check item passes, has an applied fix, or is listed in REVIEW-NOTES.md as "needs reviewer decision", step 7 leaves no mismatch, and the user has seen the result.

## Step 5: Hand over to the Terraform skills

Read `references/terraform-prompt.md` in this folder, fill it in using the placeholder table in `grilling-prompt.md`, and write only the filled-in template, without fences, to `.azure/terraform-prompt.md`. Recommend the user runs `/export` to a folder outside the repos, then `/clear`, then pastes this line (drop "and the logging rules" when logging is off):

`Follow .azure/terraform-prompt.md exactly. Before starting, confirm every ground rule and the logging rules are present, and quote the file's last line.`

Remind them to `/export` again at the end. If they'd rather stay in this session, follow the filled-in prompt as if the line had been pasted.

When the Terraform is written, offer these without starting them:

- An independent review in a fresh session against DESIGN.md, the code and the self-check.
- An expert review of DESIGN.md, REVIEW-NOTES.md and the Terraform.

Placeholders for both prompts. Drop a line only when it contains nothing but an empty placeholder. Replace an empty placeholder inside a line with nothing, and keep the rest of the line.

| Placeholder | Value | Empty when |
|---|---|---|
| `{{REGION}}` … `{{COST_LIMIT}}` | Fixed inputs 1–4, in order (`{{LOAD}}` is answer 3) | never |
| `{{TERRAFORM_PATH}}` | The confirmed Terraform and docs location from 3a | never |
| `{{ASSUMPTIONS_PATH}}` | `{{TERRAFORM_PATH}}/ASSUMPTIONS.md` | never |
| `{{SERVICE_LIST}}` | One line per service in scope: name and folder | never |
| `{{BRANCH_CHECKS}}` | "each repo is on its deploy branch: `<repo>` on `<branch>`, …" | never |
| `{{GREENFIELD_LINE}}` | "This is a greenfield build." | the starting point isn't greenfield |
| `{{EXISTING_INFRA_CONSTRAINTS}}` | "Fit these existing resources: …", one per item | greenfield |
| `{{EVIDENCE_RULES}}` | The evidence scope confirmed in 3a | never |
| `{{IGNORE_CONTEXT_LINE}}` | "Ignore `<source>`; it is about other products." | nothing to ignore |
| `{{3A_ASSUMPTIONS}}` | The 3a assumptions, one line each, saying "the alert recipients" wherever an address would go; also copy them into `{{ASSUMPTIONS_PATH}}` | no assumptions |
| `{{EXPLANATION_DEPTH}}` | "full: define every term" or "brief" | never |
| `{{BUDGET_RULE}}` | Defined below the template | never |
| `{{TERRAFORM_RUN}}` | The "How Terraform runs" line confirmed in 3a | never |
| `{{GROUND_RULES}}` | "Ground rules (\"this skill\" means this prompt):" followed by the Ground rules list, word for word | never |
| `{{LOG_PATH}}` | The process-log path from 3a | logging off |
| `{{LOGGING_RULES}}` | The logging rules block below | logging off |
| `{{LOG_EXCEPTION}}` | ", except appending to `{{LOG_PATH}}`" | logging off, or `{{LOG_PATH}}` inside `{{TERRAFORM_PATH}}` |

```
This is a run of grill-with-docs to design Azure infrastructure for this project. {{GREENFIELD_LINE}}

Fixed inputs. These are already decided, so don't ask about them again:
- Region: {{REGION}}
- Environments: {{ENVIRONMENTS}}
- Expected users and busy times: {{LOAD}}
- Monthly cost limit: {{COST_LIMIT}}
- Alert recipients: the addresses in .azure/alert-recipients.txt.
- How Terraform runs: {{TERRAFORM_RUN}}

Design infrastructure for:
{{SERVICE_LIST}}

Before starting, confirm that {{BRANCH_CHECKS}}. If not, stop and tell me.

Work from the code. Read application config only where .claude/settings.json allows it. {{EVIDENCE_RULES}}
{{EXISTING_INFRA_CONSTRAINTS}}
{{IGNORE_CONTEXT_LINE}}
Assumptions already made: {{3A_ASSUMPTIONS}}

Use azure-enterprise-infra-planner as the advisor:
- Load azure:azure-enterprise-infra-planner with the Skill tool now, and give it the fixed inputs above.
- Before the first question, confirm the planner is loaded by its exact name. If it can't be loaded, stop and tell me.
- grill-with-docs leads and asks every question. The planner advises on Azure service choices, SKUs, networking, identity and costs, and its advice becomes the recommendation on each grilling question.
- Run only planner Phases 1–5. Once I approve the plan in Phase 5, the planner is finished. Its Phase 6 (IaC) and Phase 7 (deploy) are out of scope.
- If an Azure sign-in or subscription lookup fails, continue without it, say what was skipped, and record it in {{TERRAFORM_PATH}}/REVIEW-NOTES.md.

How to run the grilling:
- I may have no DevOps knowledge. Explanation depth: {{EXPLANATION_DEPTH}}.
- Ask me one question at a time and wait for my answer before the next. This replaces the grilling skill's numbered rounds.
- For each question, in plain English: what it means, the options, your recommended answer, why, and what it costs or risks. Always offer "I don't know, go with the recommendation".
- Label each recommendation with its source: [Planner] citing the Azure best practice or pricing it's based on, [Code] citing the file, or [Claude's judgement] when there's no specific source. If the planner had nothing to add on a question, say so.
- My answer decides. Label each decision [User choice] or [Accepted default].
- When the code can't answer something and I don't know, use the recommendation or a safe default. Record every assumption in {{ASSUMPTIONS_PATH}}, with what it covers and why it was needed.
- Write the glossary and ADRs to the locations in CLAUDE.md as decisions are made, not at the end.
- Make sure the questions cover: hosting for each service, identity and how each service authenticates to its secrets store, least-privilege access for each identity, networking and which services must be private, persistent storage, logging and alerting (raise any privacy-related changes, e.g. redaction, GDPR, personal data, PII, national IDs, in the last 50 commit messages), DNS and certificates, and provider versions (Azure Verified Modules often lag a new azurerm major version).

Design rules. Apply each one while deciding every question it touches, not only at the end. The design must:
- put every resource in {{REGION}}. If a service isn't available there, raise it as a question.
- cover exactly these environments: {{ENVIRONMENTS}}.
- size each service and set its number of copies from the expected load. If the code can't safely run more than one copy (in-memory state, background jobs, local files, singletons), tell me what would break and raise it as a question, recommending one copy until the code is fixed.
- include an Azure budget with cost alerts: {{BUDGET_RULE}}.
- send all alerts (failures, availability, budget) to the alert recipients.
- name, for every app with a user-assigned managed identity, the identity each of these uses: secret/Key Vault references, image pulls, storage mounts, and the app's own code credential (e.g. AZURE_CLIENT_ID for DefaultAzureCredential, not dropped by an env var limit). Each needs its own setting, or it silently falls back and fails at runtime.
- route the apps' outbound traffic through the VNet (route-all) wherever firewalls or access restrictions rely on a subnet, and confirm platform-made connections (e.g. storage mounts) follow it. Define the outbound internet path (don't rely on default outbound access; a NAT gateway may be needed) and include its cost.
- list what each decision puts in Terraform state, including keys modules fetch internally (e.g. Log Analytics workspace keys), each recorded as a named exception.
- give every manual step its order relative to terraform apply and to app start (e.g. a per-secret role grant fails if the secret doesn't exist before apply).
- alert on missing activity for background jobs (no normal-run log for a set time), not only on errors. Point availability tests only at endpoints that trigger no paid or heavy work (e.g. a re-index or external fetch).
- show every running cost estimate as a range that includes every "possible" cost already flagged (e.g. NAT gateways), in one currency throughout.
- start every container app on a public placeholder image; the application pipeline pushes and deploys the real images, so image pushing and deploy identities stay out of the design. Where environment config is built into an image (check the Dockerfiles and env files, not the README), add "build and tag one image per environment" to APP-TEAM-NOTES.md.
- put subscription-level work in a bootstrap root a cloud admin applies once per subscription: state storage, the project resource groups, resource provider registrations, any subscription-scoped item (e.g. a subscription budget), and an Entra deployer group with Contributor on the project resource groups, Storage Blob Data Contributor on the state storage, and, on each shared vault or registry, a role-assignment right limited by condition to the roles the design grants. Grant only roles actually used, on the resources they actually target.
- put each environment in its own Terraform root ({{TERRAFORM_PATH}}/<environment>, e.g. {{TERRAFORM_PATH}}/test) with its own state key and its own values, each calling one shared module in {{TERRAFORM_PATH}}/modules/environment. Each root serves exactly one environment, so no var-file or state key switches it.
- say, if a pipeline runs Terraform, how it gets values that are git-ignored locally (e.g. alert addresses as secured variables), and keep plans from printing them in pipeline logs.
- let "trusted Azure services" bypass a storage firewall only when something needs it, and record the scope of registry pull rights (registry-wide or per repository). Record either choice as a decision.
- record, for each existing shared resource (e.g. vaults, registries, DNS), how access is granted, whether a vault uses RBAC or access policies (per-secret access needs RBAC), and whether its firewall would block our apps. If giving our apps access changes anything another team's IaC manages, raise it as a question and mark it "needs reviewer decision".
- have an ADR for every decision that is hard to reverse or deliberately deviates from the planner's advice (e.g. cost trade-offs).

Don't create tickets or issues in any issue tracker. This run only writes docs.

{{GROUND_RULES}}

The Terraform will go in {{TERRAFORM_PATH}}. Don't write any Terraform or Bicep.
{{LOGGING_RULES}}
```

`{{BUDGET_RULE}}`: with a limit, "budget of {{COST_LIMIT}} per month, alerting at 80% of actual spend and 100% of forecast spend"; with no limit, "budget set to the estimated monthly cost, as an early warning".

Logging rules block, only when logging is on:

```
Log every step to {{LOG_PATH}} as it happens. After every reply I send, including one-word approvals such as "yes" or "go", append: my reply word for word, with alert addresses replaced by "the alert recipients", your recommendation with its source label, every decision labelled [User choice] or [Accepted default], every assumption, and a [Problem] line for anything that goes wrong, gets blocked or behaves unexpectedly. Only append; never edit an earlier entry, even by mistake. If a tool must read the file before appending, read only enough to find the end. No secrets and no email addresses.
```

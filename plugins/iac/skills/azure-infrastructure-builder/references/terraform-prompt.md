```
Load terraform:terraform-style-guide and terraform:azure-verified-modules with the Skill tool now. If either can't be loaded, stop and tell me.

I may have no DevOps knowledge. Explain anything you ask me in plain English, recommend an answer, and apply your recommendation unless I object. Mark anything you're unsure of "needs reviewer decision".

Before starting:
- Tell me which Terraform skills you have loaded, by exact name, and which saved memories you're using.
- Check which Azure Verified Modules are compatible with the provider versions in DESIGN.md. If any aren't, or a module can't meet a design decision, recommend a fix and apply it unless I object, rather than working around it silently.

Then implement {{TERRAFORM_PATH}}/DESIGN.md as Terraform inside {{TERRAFORM_PATH}} only. Don't change anything outside it{{LOG_EXCEPTION}}.
- DESIGN.md is the source of truth. .azure/infrastructure-plan.json is background only. Where they disagree, follow DESIGN.md.
- Follow the loaded Terraform skills, and meet every rule in the Design rules block of .azure/grilling-prompt.md and ignore the rest of that file.
- Include the budget and alert resources from DESIGN.md: an action group whose email receivers come from a variable, the budget with its notifications, and the alerts.
- Declare the alert email variable as sensitive, with no default. Put the addresses from .azure/alert-recipients.txt only in an alerts.auto.tfvars file in each root that needs them. Add alerts.auto.tfvars to {{TERRAFORM_PATH}}/.gitignore, and commit an alerts.auto.tfvars.example with placeholder addresses. Confirm with git check-ignore that every alerts.auto.tfvars is ignored.
- Create every container app with a public placeholder image that answers on the app's target port, and ignore changes to the image only (e.g. template[0].container[0].image), not the whole template.
- Write the bootstrap root from DESIGN.md in {{TERRAFORM_PATH}}/bootstrap, with local state, registering every resource provider the design uses, each name in the exact letter case Azure lists it (as shown by az provider list) (e.g. Microsoft.App, Microsoft.AlertsManagement, microsoft.insights). Other roots set resource_provider_registrations = "none" and reference the bootstrap's resource groups by name and constructed ID, not data sources, so they plan before the bootstrap is applied.
- Use an azurerm backend with use_azuread_auth = true and no access key; pass the storage account name with -backend-config at init.
- Mark an output sensitive = true when its value comes from a sensitive attribute (e.g. custom_domain_verification_id); validate misses this, only plan catches it.
- In a role-assignment condition, identify each role by its GUID only, e.g. basename(data.azurerm_role_definition.acr_pull.role_definition_id). Looked up by name, that attribute holds the full path, which Azure rejects; validate and plan miss this, only apply catches it.
- Make availability tests depend on the hostnames and certificates they test.
- When done, run terraform fmt -check -recursive {{TERRAFORM_PATH}}, then in every root folder, using terraform -chdir=<absolute path>: init -backend=false, validate, and providers lock -platform=linux_amd64 -platform=<this machine's platform>. Fix any failures. If terraform isn't installed or a command can't run, leave the machine as it is: say what was skipped and record it in REVIEW-NOTES.md.
- After init, read required_version in every module downloaded under each root's .terraform/modules. Set required_version in every root and local module to a range that satisfies them all (e.g. ">= 1.16, < 2.0" when the strictest module needs 1.16), run validate again, and state that minimum version in the first-apply checklist. A newer Terraform on this machine hides a range that is too low.
- Then, if az account show succeeds, plan every root read-only: copy {{TERRAFORM_PATH}} to a scratch folder outside the repos, add backend_override.tf with terraform { backend "local" {} } to each root, and run init and plan -lock=false in dependency order. Where a root needs an ID another root creates, pass the ID it will have (built from subscription, resource group and name). Fix every failure and plan again. Delete the scratch copy when done.
- If sign-in fails, a value a root needs is unknown, or a plan can't run, record which roots weren't planned and why, and make "Run terraform plan first" the top item of the first-apply checklist.
- Open REVIEW-NOTES.md with a numbered first-apply checklist for the team lead: anything the plan step put first; apply the bootstrap, then the other roots in dependency order; if an apply stops part-way and the re-apply reports "already exists", import or delete each leftover resource before re-applying; if any apply reports that a resource created in the same apply could not be found, wait a few minutes, then plan and apply again; after apply, check every app reports healthy; then plan every root again and confirm each shows "No changes". If one doesn't, leave the changes unapplied and record each changed resource and attribute for the reviewer (usually a value Azure sets itself, fixed with ignore_changes on that attribute). Make the last item: once the real images run in test, and before any prod environment goes live, check the apps' outbound calls, reading and writing on any mounted storage, and how long the first request takes after any scale to zero.
- Add to {{TERRAFORM_PATH}}/REVIEW-NOTES.md every choice not spelled out in DESIGN.md, labelled [User choice] or [Accepted default], every module default you override with the reason, every module that overwrites settings it doesn't own on every apply, and everything marked "needs reviewer decision".
{{IGNORE_CONTEXT_LINE}}
{{GROUND_RULES}}
{{LOGGING_RULES}}

Finish by telling me plainly: this Terraform is a first draft for expert review, and must not be deployed until an experienced person has reviewed it together with REVIEW-NOTES.md.
```

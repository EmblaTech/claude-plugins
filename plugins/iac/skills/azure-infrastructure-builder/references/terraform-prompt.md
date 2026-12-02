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
- Declare the alert email variable as sensitive, with no default. Put the addresses from .azure/alert-recipients.txt only in an alerts.auto.tfvars file in each root that needs them. Add alerts.auto.tfvars to {{TERRAFORM_PATH}}/.gitignore, and commit an alerts.auto.tfvars.example with placeholder addresses. Confirm with git check-ignore that every alerts.auto.tfvars is ignored. Document in REVIEW-NOTES.md how a pipeline should supply the variable.
- Make each environment's image tag a required variable with no default. Where the pipeline owns container images, ignore changes to the image only (for example template[0].container[0].image), not the whole template.
- Set resource_provider_registrations = "none" (or the equivalent for the chosen azurerm version) in every azurerm provider block, and list the providers to register as a manual step in REVIEW-NOTES.md.
- Make availability tests depend on the hostnames and certificates they test.
- When done, run terraform fmt -check -recursive {{TERRAFORM_PATH}}, then in every root folder, using terraform -chdir=<absolute path>: init -backend=false, validate, and providers lock -platform=linux_amd64 -platform=<this machine's platform>. Fix any failures. If terraform isn't installed or a command can't run, leave the machine as it is: say what was skipped and record it in REVIEW-NOTES.md.
- Add to {{TERRAFORM_PATH}}/REVIEW-NOTES.md every choice not spelled out in DESIGN.md, labelled [User choice] or [Accepted default], every module default you override with the reason, every module that overwrites settings it doesn't own on every apply, and everything marked "needs reviewer decision".
{{IGNORE_CONTEXT_LINE}}
{{GROUND_RULES}}
{{LOGGING_RULES}}

Finish by telling me plainly: this Terraform is a first draft for expert review, and must not be deployed until an experienced person has reviewed it together with REVIEW-NOTES.md.
```

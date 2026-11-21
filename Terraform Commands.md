
# Terraform CLI Commands Cheat Sheet

## 1. Basic Terraform Commands

| Command | Example | Description |
|---|---|---|
| `terraform version` | `terraform version` | Check installed Terraform version |
| `terraform -help` | `terraform -help` | Display Terraform help |
| `terraform init` | `terraform init` | Initialize Terraform project |
| `terraform fmt` | `terraform fmt` | Format Terraform files |
| `terraform fmt -recursive` | `terraform fmt -recursive` | Format files in subdirectories |
| `terraform validate` | `terraform validate` | Validate Terraform configuration |
| `terraform plan` | `terraform plan` | Preview infrastructure changes |
| `terraform apply` | `terraform apply` | Create or update infrastructure |
| `terraform destroy` | `terraform destroy` | Destroy managed infrastructure |
| `terraform show` | `terraform show` | Display Terraform state |
| `terraform output` | `terraform output` | Display output values |

## 2. Terraform Initialization

| Command | Example | Description |
|---|---|---|
| `terraform init` | `terraform init` | Initialize working directory |
| `terraform init -upgrade` | `terraform init -upgrade` | Upgrade providers and modules within constraints |
| `terraform init -reconfigure` | `terraform init -reconfigure` | Reconfigure backend |
| `terraform init -migrate-state` | `terraform init -migrate-state` | Migrate Terraform state |
| `terraform init -backend=false` | `terraform init -backend=false` | Skip backend initialization |
| `terraform init -backend-config` | `terraform init -backend-config=backend.hcl` | Load backend configuration |

## 3. Terraform Planning

| Command | Example | Description |
|---|---|---|
| `terraform plan` | `terraform plan` | Preview infrastructure changes |
| `terraform plan -out` | `terraform plan -out=tfplan` | Save execution plan |
| `terraform show` | `terraform show tfplan` | Display saved plan |
| `terraform plan -destroy` | `terraform plan -destroy` | Preview resource destruction |
| `terraform plan -refresh-only` | `terraform plan -refresh-only` | Preview state refresh |
| `terraform plan -var` | `terraform plan -var="instance_type=t3.micro"` | Pass variable value |
| `terraform plan -var-file` | `terraform plan -var-file="dev.tfvars"` | Load variable file |
| `terraform plan -target` | `terraform plan -target=aws_instance.web` | Target specific resource |
| `terraform plan -replace` | `terraform plan -replace=aws_instance.web` | Plan resource replacement |
| `terraform plan -lock=false` | `terraform plan -lock=false` | Disable state locking (unsafe for shared state) |

## 4. Terraform Apply

| Command | Example | Description |
|---|---|---|
| `terraform apply` | `terraform apply` | Apply infrastructure changes |
| `terraform apply -auto-approve` | `terraform apply -auto-approve` | Apply without confirmation |
| `terraform apply PLAN` | `terraform apply tfplan` | Apply saved execution plan |
| `terraform apply -var` | `terraform apply -var="instance_type=t3.micro"` | Apply using variable |
| `terraform apply -var-file` | `terraform apply -var-file="prod.tfvars"` | Apply using variable file |
| `terraform apply -parallelism` | `terraform apply -parallelism=5` | Limit concurrent operations |
| `terraform apply -replace` | `terraform apply -replace=aws_instance.web` | Replace specific resource |
| `terraform apply -refresh-only` | `terraform apply -refresh-only` | Update state without modifying infrastructure |
| `terraform apply -target` | `terraform apply -target=aws_instance.web` | Apply targeted changes |

## 5. Terraform Destroy

| Command | Example | Description |
|---|---|---|
| `terraform destroy` | `terraform destroy` | Destroy all managed resources in current state |
| `terraform destroy -auto-approve` | `terraform destroy -auto-approve` | Destroy without confirmation |
| `terraform plan -destroy` | `terraform plan -destroy` | Preview destruction |
| `terraform destroy -var-file` | `terraform destroy -var-file="dev.tfvars"` | Destroy using variable file |
| `terraform destroy -target` | `terraform destroy -target=aws_instance.web` | Target resource for destruction |
| `terraform destroy -parallelism` | `terraform destroy -parallelism=5` | Limit concurrent destruction operations |

## 6. Terraform State Management

| Command | Example | Description |
|---|---|---|
| `terraform state list` | `terraform state list` | List resources in state |
| `terraform state show` | `terraform state show aws_instance.web` | Show resource details |
| `terraform state mv` | `terraform state mv aws_instance.old aws_instance.new` | Move resource state address |
| `terraform state rm` | `terraform state rm aws_instance.web` | Stop tracking resource without deleting it |
| `terraform state pull` | `terraform state pull > backup.tfstate` | Export current state |
| `terraform state push` | `terraform state push backup.tfstate` | Upload state file (high risk) |
| `terraform state replace-provider` | `terraform state replace-provider registry.terraform.io/hashicorp/aws registry.example.com/example/aws` | Replace provider address in state |
| `terraform show -json` | `terraform show -json` | Display state in JSON format |

## 7. Terraform Workspaces

| Command | Example | Description |
|---|---|---|
| `terraform workspace list` | `terraform workspace list` | List workspaces |
| `terraform workspace show` | `terraform workspace show` | Show active workspace |
| `terraform workspace new` | `terraform workspace new dev` | Create workspace |
| `terraform workspace select` | `terraform workspace select dev` | Switch workspace |
| `terraform workspace select -or-create` | `terraform workspace select -or-create staging` | Select or create workspace |
| `terraform workspace delete` | `terraform workspace delete dev` | Delete unused workspace |

## 8. Terraform Variables and Outputs

| Command | Example | Description |
|---|---|---|
| `terraform output` | `terraform output` | Show all outputs |
| `terraform output NAME` | `terraform output instance_ip` | Show specific output |
| `terraform output -json` | `terraform output -json` | Display outputs as JSON |
| `terraform output -raw` | `terraform output -raw instance_ip` | Display raw output |
| `terraform plan -var` | `terraform plan -var="region=eu-central-1"` | Pass variable |
| `terraform plan -var-file` | `terraform plan -var-file="terraform.tfvars"` | Load variable file |
| `terraform apply -var-file` | `terraform apply -var-file="prod.tfvars"` | Apply with variable file |

## 9. Terraform Import

| Command | Example | Description |
|---|---|---|
| `terraform import` | `terraform import aws_instance.web i-0123456789abcdef0` | Import existing EC2 instance |
| `terraform import` | `terraform import aws_s3_bucket.example my-existing-bucket` | Import existing S3 bucket |
| `terraform import` | `terraform import aws_vpc.main vpc-0123456789abcdef0` | Import existing VPC |
| `terraform import` | `terraform import aws_security_group.web sg-0123456789abcdef0` | Import existing security group |
| `terraform import` | `terraform import aws_subnet.public subnet-0123456789abcdef0` | Import existing subnet |
| `terraform plan -generate-config-out` | `terraform plan -generate-config-out=generated.tf` | Generate configuration for import blocks |

## 10. Terraform Providers and Modules

| Command | Example | Description |
|---|---|---|
| `terraform providers` | `terraform providers` | List provider requirements |
| `terraform providers lock` | `terraform providers lock` | Update provider lock information |
| `terraform providers schema -json` | `terraform providers schema -json` | Display provider schemas |
| `terraform init -upgrade` | `terraform init -upgrade` | Upgrade provider and module selections |
| `terraform get` | `terraform get` | Download child modules |
| `terraform get -update` | `terraform get -update` | Update child modules |
| `terraform providers mirror` | `terraform providers mirror ./providers` | Download providers into local mirror |

## 11. Terraform Debugging and Troubleshooting

| Command | Example | Description |
|---|---|---|
| `terraform validate` | `terraform validate` | Check configuration validity |
| `terraform fmt -check` | `terraform fmt -check` | Check formatting |
| `terraform fmt -diff` | `terraform fmt -diff` | Show formatting changes |
| `terraform console` | `terraform console` | Open expression console |
| `terraform graph` | `terraform graph > graph.dot` | Generate dependency graph |
| `terraform show -json` | `terraform show -json` | Display JSON state |
| `terraform force-unlock` | `terraform force-unlock LOCK_ID` | Release state lock manually |
| `terraform test` | `terraform test` | Run Terraform tests |
| `terraform test -verbose` | `terraform test -verbose` | Run tests with detailed output |
| `terraform version -json` | `terraform version -json` | Show version details in JSON |

## 12. Terraform Environment Variables (Windows PowerShell)

| Variable | Example | Description |
|---|---|---|
| `TF_LOG` | `$env:TF_LOG="DEBUG"` | Enable debug logging |
| `TF_LOG_PATH` | `$env:TF_LOG_PATH="terraform.log"` | Save Terraform logs to file |
| `TF_VAR_region` | `$env:TF_VAR_region="eu-central-1"` | Set region input variable |
| `TF_VAR_instance_type` | `$env:TF_VAR_instance_type="t3.micro"` | Set instance type variable |
| `TF_INPUT` | `$env:TF_INPUT="0"` | Disable interactive prompts |
| `TF_IN_AUTOMATION` | `$env:TF_IN_AUTOMATION="1"` | Enable automation-oriented behavior |
| `TF_CLI_ARGS_plan` | `$env:TF_CLI_ARGS_plan="-no-color"` | Add default plan arguments |
| `TF_WORKSPACE` | `$env:TF_WORKSPACE="dev"` | Select workspace |

## 13. Terraform Workflow

| Step | Example Command | Description |
|---|---|---|
| 1 | `terraform init` | Initialize project |
| 2 | `terraform fmt` | Format Terraform files |
| 3 | `terraform validate` | Validate configuration |
| 4 | `terraform plan -out=tfplan` | Save infrastructure plan |
| 5 | `terraform show tfplan` | Review saved plan |
| 6 | `terraform apply tfplan` | Deploy infrastructure |
| 7 | `terraform state list` | List managed resources |
| 8 | `terraform output` | Display output values |
| 9 | `terraform plan -destroy` | Preview infrastructure removal |
| 10 | `terraform destroy` | Remove infrastructure when finished |

## 14. Important Terraform Files

| File | Example | Description |
|---|---|---|
| `main.tf` | `main.tf` | Main infrastructure configuration |
| `variables.tf` | `variables.tf` | Variable declarations |
| `outputs.tf` | `outputs.tf` | Output declarations |
| `providers.tf` | `providers.tf` | Provider configuration |
| `versions.tf` | `versions.tf` | Terraform and provider version constraints |
| `terraform.tfvars` | `terraform.tfvars` | Variable values |
| `*.auto.tfvars` | `dev.auto.tfvars` | Automatically loaded variable files |
| `terraform.tfstate` | `terraform.tfstate` | Infrastructure state |
| `.terraform.lock.hcl` | `.terraform.lock.hcl` | Provider dependency lock file |
| `.terraform/` | `.terraform/` | Downloaded providers and modules |
| `backend.hcl` | `backend.hcl` | Backend configuration values |
| `*.tfplan` | `production.tfplan` | Saved execution plan |

## 15. Terraform Commands for AWS Projects

| Task | Example Command | Description |
|---|---|---|
| Initialize AWS project | `terraform init` | Download AWS provider and initialize project |
| Validate AWS resources | `terraform validate` | Validate resource configuration |
| Preview EC2 deployment | `terraform plan -target=aws_instance.web` | Preview EC2 changes |
| Deploy EC2 instance | `terraform apply -target=aws_instance.web` | Apply targeted EC2 changes |
| View EC2 state | `terraform state show aws_instance.web` | Display managed EC2 details |
| Import EC2 instance | `terraform import aws_instance.web i-0123456789abcdef0` | Import existing EC2 |
| Import S3 bucket | `terraform import aws_s3_bucket.example my-existing-bucket` | Import existing S3 bucket |
| Import VPC | `terraform import aws_vpc.main vpc-0123456789abcdef0` | Import existing VPC |
| Replace EC2 instance | `terraform apply -replace=aws_instance.web` | Recreate EC2 instance |
| Destroy test infrastructure | `terraform destroy -var-file="dev.tfvars"` | Destroy resources using development variables |

---

**Notes:**
- Replace example resource IDs, names, and file paths with actual values.
- Import commands require matching Terraform resource configurations.
- Targeted plans and applies should be used for exceptional situations rather than routine deployments.
- `-auto-approve`, `destroy`, `state push`, and `force-unlock` require extra caution.
- Never commit Terraform state files, sensitive variable files, or saved plans containing secrets to GitHub.

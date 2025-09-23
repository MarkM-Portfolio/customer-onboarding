# Customer Onboarding
## Technology Used

* Ansible for configuration management
* GitHub as code repository and pipeline runner 
* Terraform as Infrastructure as Code to provision AWS resources
* Packer to create golden images (refer to [ami-factory](https://github.com/SapphireSystems/ami-factory))

## Deployment Pipeline

The deployment pipeline runs using GitHub Actions. Workflows are created per customer by copying and updating the `template.yml` file in `./github/workflows/` directory.

### GitHub Workflow Jobs
The following runs on: _pull_request_
1. Checkov - to apply static code analysis
2. Infracost - to see cloud costs before launching resources
3. Terraform Plan - to show changes required by the current configuration

The following runs on: _push_
1. Terraform Apply - to finaly create or update infrastructure
2. Configure Servers - to configure the provisioned servers using Ansible


## Development Tools

| Tool                                                                                          | Use              |
| --------------------------------------------------------------------------------------------- |------------------|
| [Visual Studio Code](https://code.visualstudio.com/download)                                  |Code editor|
| [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)      |To enable assume role via terminal while running Terraform code locally
| [Terraform](https://www.terraform.io/downloads)                                               |To enable running of Terraform code locally|
| [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) |To enable running of Ansible playbooks locally|
| [AWS Cloud 9](https://eu-west-2.console.aws.amazon.com/cloud9/home/product)                   |Cloud-based IDE for Windows users who need to perform Ansible-related tasks
| [Git](https://git-scm.com/downloads)                                                          |Version Control System|
| [AWS Tools for PowerShell on Windows](https://docs.aws.amazon.com/powershell/latest/userguide/pstools-getting-set-up-windows.html)                                                          |To assume roles when working with Terraform locally|




## IAM Roles

| Role ARN                                              | Use                                                       | Session Duration |
| ----------------------------------------------------- |-----------------------------------------------------------|------------------|
|`arn:aws:iam::<customeraccount#>:role/SSMInstanceProfile`|the instance role profile used by provisioned EC2 instances|2 Hours
|`arn:aws:iam::<customeraccount#>:role/github-oidc       `|the role used by GitHub Actions to permit AWS configuration on configure_servers job; primarily used when running AWS commands on CLI|2 Hours
|`arn:aws:iam::<customeraccount#>:role/AWSAFTExecution   `|the role assumed by Terraform to permit AWS configuration|2 Hours
|`arn:aws:iam::231639157514:role/github-oidc             `|the role used during terraform_apply and terraform_plan job|2 Hours
|`arn:aws:iam::812224207958:role/AWSAFTExecution         `|the role assumed by Terraform to use resources on shared services account|1 Hour




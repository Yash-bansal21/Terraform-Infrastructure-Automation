\# Terraform AWS Infrastructure Automation



\## Project Overview



This project demonstrates Infrastructure as Code (IaC) using Terraform to automate the provisioning and management of AWS infrastructure.



Instead of manually creating infrastructure through the AWS Management Console, Terraform allows infrastructure to be defined, managed, and deployed using configuration files.



\## Objectives



\- Understand Infrastructure as Code (IaC).

\- Automate AWS infrastructure provisioning.

\- Learn Terraform configuration and workflow.

\- Manage infrastructure using reusable Terraform files.

\- Understand variables and outputs in Terraform.



\## Technologies Used



\- Terraform

\- Amazon Web Services (AWS)

\- Git

\- GitHub

\- Git Bash

\- HCL (HashiCorp Configuration Language)



\## Project Structure



```text

terraform-aws-project/

│

├── main.tf

├── variables.tf

├── outputs.tf

├── .gitignore

├── .terraform.lock.hcl

└── README.md

```



\## Terraform Workflow



1\. Initialize Terraform.

2\. Format configuration files.

3\. Validate Terraform configuration.

4\. Generate an execution plan.

5\. Apply configuration to AWS.

6\. Verify deployed infrastructure.

7\. Destroy resources when no longer required.



\## Prerequisites



\- AWS account

\- Terraform installed

\- AWS CLI installed

\- Git installed

\- AWS credentials configured securely



\## Getting Started



Clone the repository:



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd terraform-aws-project

```



Initialize Terraform:



```bash

terraform init

```



Format configuration:



```bash

terraform fmt

```



Validate configuration:



```bash

terraform validate

```



Preview infrastructure changes:



```bash

terraform plan

```



Deploy infrastructure:



```bash

terraform apply

```



Destroy infrastructure when finished:



```bash

terraform destroy

```



\## Important Notes



\- Never upload AWS access keys or secret keys to GitHub.

\- Never commit Terraform state files.

\- Review the Terraform execution plan before applying changes.

\- AWS resources may incur charges.



\## Author



Yash Bansal


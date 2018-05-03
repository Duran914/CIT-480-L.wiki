## Introduction

It embodies the concept of Infrastructure as Code. We used it to create the VPC/Network, Instances, Groups, Labels, etc.

You can version control your infrastructure deployment.

Composed of .tf files which are written very similar to .yaml files. It is also pretty self-explanatory and self-documenting.

## Set up
### Installation
You need to have Terraform installed on (preferably) your local machine. You can do this by following the directions for your system.  
[Installation Instructions](https://www.terraform.io/intro/getting-started/install.html)  
Verify you have it installed correctly.

### Credentials
One major thing you will need are the credentials which give you the authorization to deploy anything onto GCP. The credentials are a JSON file which is provided by Google from the GCP console APIs & Services. Where you download the credentials for the service account you want to be tied to project, they have already been generated you will have to contact the person who has the file. Now, ultimately this file would be is some kind of vault so that it isn't out in the open allowing anyone access to your project.

## Deployment
Once you have the credential file you should be able to git pull the project onto your machine. From there you can use terraform init to initialize the project.
```bash
$ terraform init
```
Terraform separates the infrastructure planning phase from the execution phase. The terraform plan command performs a dry-run that shows you what will happen.
``` bash
$ terraform plan
```
To actually make the changes use
``` bash
$ terraform apply
```
To bring everything you deployed down use
``` bash
$ terraform destroy
```

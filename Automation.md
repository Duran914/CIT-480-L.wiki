# Terraform
This is a product that is used to provision the entire backend of the project.
### What does it do?
  * Documents - Infrastructure as code
  * Plans - No surprises
  * Graphs - Parallelizes when possible
  * Automates - Takes the human out of the equation
  * Provider/cloud agnostic - Kind of

### Why use it?
  * Repeatable
  * Testable
  * Predictable
  * Self-documenting

### Terraform Components
  * configurations (.tf)
  * providers (AWS, google cloud, azure, digital ocean)
  * resources (building blocks) - provider specific
  * variables - infrastructure as data
  * data sources - fetch or compute data
  * outputs - data after the fact
  * modules - for reuseability
  

# Ansible
This service/product is used to provision the instances that are created through Terraform with software. This includes: updating the system, setting up apache, setting up Vanilla forum, basically any thing that needs to be run on the instance can be provisioned with Ansible

### Setup
First you will have to have either your local computer or more than likely a single server, more than likely the SSH server, that will act as the master. The master will have the ansible playbook that will be used or run against the nodes.

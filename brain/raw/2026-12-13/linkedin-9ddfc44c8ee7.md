---
author: sai pavan
fetched_at: '2026-12-13T16:51:43.832179Z'
id: 9ddfc44c8ee7
lane: lead
published: ''
source: linkedin
title: 'Day 5 | Terraform | Data Sources


  How can Terraform find existing AWS resources without hardcoding their IDs?


  That’s wh'
url: https://www.linkedin.com/posts/sai-pavan-5031243a7_terraform-aws-devops-activity-7537908546970099713-4wzG
---

Day 5 | Terraform | Data Sources

How can Terraform find existing AWS resources without hardcoding their IDs?

That’s where Terraform Data Sources are useful!

While learning Terraform, I explored how Data Sources help us query existing information from cloud providers like AWS and use it in our Infrastructure as Code (IaC).


>>1. What are Data Sources?<<

Data Sources allow Terraform to query existing resources or information from a provider without creating or managing those resources.

For example, instead of manually copying an AMI ID from the AWS Console, Terraform can search for an existing AMI using filters.




>>2. Why do we need Data Sources?<<

• Avoid hardcoding resource IDs.
• Query existing infrastructure dynamically.
• Reuse existing resources.
• Make Terraform configurations flexible and maintainable.
• Reduce manual work.




>>3. How do Data Sources work?<<

In AWS, we can use the aws_ami data source to query AMIs using filters such as:

* AMI name
* Owner ID
* Virtualization type

We can also use most_recent = true to select the latest matching AMI.




4. How I used Data Sources in my project

In my Terraform hands-on practice, I used an AWS AMI Data Source to:

1. Query an existing Red Hat 9 AMI using filters.
2. Retrieve the AMI ID of the latest matching image.
3. Pass that AMI ID to my aws_instance resource.

Example:

data "aws_ami" "join_devops" {
  most_recent = true
  owners      = ["973714476881"]
  filter {
    name   = "name"
    values = ["Redhat-9-DevOps-Practice"]
  }
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

Using the queried AMI ID in EC2 creation:


This means I don’t need to manually hardcode the AMI ID in my EC2 resource configuration.



5. One important thing I learned : 

I also learned that Terraform automatically loads .tf files in the same directory.

I organized my configuration into separate files, such as:

* data.tf – Data Source configuration
* ec2.tf – EC2 resource configuration
* variables.tf – Input variables
* provider.tf – AWS provider configuration



My Learning:

I understood that Terraform is not only used to create infrastructure. It can also query existing infrastructure and reuse that information when creating new resources.

Small concepts like Data Sources make our IaC code more flexible and reusable.


GitHub – My Terraform Hands-on Practice:
https://lnkd.in/gd8rf_TT

Mentor: Sivakumar Reddy Mettukuru 
JoinDevOps 


🤔 Have you used Terraform Data Sources in your projects? Which AWS resources have you queried?





#Terraform #AWS #DevOps #InfrastructureAsCode #IaC #TerraformDataSources #CloudComputing #EC2 #LearningInPublic #DevOpsJourney

---
author: Cliff Gita
fetched_at: '2026-12-01T20:08:23.274026Z'
id: 6cea6c610b1b
lane: lead
published: ''
source: linkedin
title: 'AWS Authentication in EKS: Why Identity and Access Management Matter


  How does AWS know who is making a request, and how'
url: https://www.linkedin.com/posts/cliff-gita_aws-eks-terraform-activity-7533613547616935936-dONo
---

AWS Authentication in EKS: Why Identity and Access Management Matter

How does AWS know who is making a request, and how does Amazon EKS decide what that identity is allowed to do?

Understanding this distinction is essential when building secure cloud infrastructure.
Why do we need AWS credentials?

AWS credentials allow users, applications, and automation tools to authenticate when interacting with AWS services through the AWS CLI, SDKs, Terraform, and other tools.

They help establish:

 . Authentication: Who is making the request?
 . Authorization: What actions is that identity allowed to perform?
 .  Accountability: Which identity performed an action?

AWS access keys consist of an Access Key ID and Secret Access Key. However, long-lived access keys introduce security risks if exposed or poorly managed.

Security best practices

   .  Prefer IAM roles and temporary credentials over long-lived access keys.
   .  Use least-privilege permissions.
   .  Never hardcode credentials or commit them to Git.
   .  Use IAM roles with GitHub Actions OIDC instead of storing AWS access keys in CI/CD secrets.
    .  Enable MFA for human access where appropriate.
     .  Rotate and revoke access keys when their use is unavoidable.
     .  Monitor activity through AWS CloudTrail.

How I implemented identity-based access in my EKS project

While provisioning my Kubernetes infrastructure using Terraform, I identified that creating an EKS cluster alone does not automatically grant every IAM identity permission to interact with the Kubernetes API.

I implemented EKS Access Entries to manage this.

The implementation includes:

   1. Set the EKS authentication mode to API, enabling access entries.
   2. Created aws_eks_access_entry resources to associate IAM users or roles with the cluster.
   3. Used aws_eks_access_policy_association to assign appropriate EKS permissions.
  4.  Configured access scope to support cluster-wide or namespace-level permissions.
   5.  Enabled bootstrap_cluster_creator_admin_permissions to retain administrative access for the cluster creator.

The configuration is managed through Terraform variables, making it easier to add IAM principals and assign different access levels without manually editing the cluster.

The key takeaway:

AWS authentication and Kubernetes authorization are related, but they are not the same thing.

An IAM identity can authenticate with AWS, but it still needs the appropriate EKS access permissions before it can perform Kubernetes operations.

Building secure infrastructure is not just about provisioning resources. It is also about controlling who can access them and what they can do.

#AWS #EKS #Terraform #IAM #CloudSecurity #DevOps #Kubernetes

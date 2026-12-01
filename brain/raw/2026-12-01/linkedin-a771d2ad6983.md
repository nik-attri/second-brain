---
author: Tarun Bansal
fetched_at: '2026-12-01T20:08:23.275230Z'
id: a771d2ad6983
lane: lead
published: ''
source: linkedin
title: '🏗️ Terraform and Beyond — Post 028


  How do we bring existing cloud resources under Terraform management?


  ☁️ Imagine you'
url: https://www.linkedin.com/posts/er-tarun-bansal_terraform-terraformandbeyond-infrastructureascode-activity-7533617073780838400-jLbi
---

🏗️ Terraform and Beyond — Post 028

How do we bring existing cloud resources under Terraform management?

☁️ Imagine your team has already created an Azure resource manually through the portal.

Now you want Terraform to manage it.

Should you recreate it?
No. Terraform provides a way to import existing infrastructure into its state.

🔹 What does Terraform Import do?

Terraform Import connects an existing real-world resource to a resource address in your Terraform state.

It tells Terraform:
“This resource already exists. Start managing it through this configuration.”

🔹 How does it work?

1️⃣ Declare the existing resource in your Terraform configuration.
2️⃣ Identify the resource using its actual cloud resource ID.
3️⃣ Define an 𝚒𝚖𝚙𝚘𝚛𝚝 block (Terraform 1.5+) that maps the resource ID to its Terraform resource address.
4️⃣ Run 𝚝𝚎𝚛𝚛𝚊𝚏𝚘𝚛𝚖 𝚙𝚕𝚊𝚗 to review the proposed import.
5️⃣ Run 𝚝𝚎𝚛𝚛𝚊𝚏𝚘𝚛𝚖 𝚊𝚙𝚙𝚕𝚢 to complete the import.

You can also use the traditional command:
𝚝𝚎𝚛𝚛𝚊𝚏𝚘𝚛𝚖 𝚒𝚖𝚙𝚘𝚛𝚝 <𝚛𝚎𝚜𝚘𝚞𝚛𝚌𝚎-𝚊𝚍𝚍𝚛𝚎𝚜𝚜> <𝚛𝚎𝚜𝚘𝚞𝚛𝚌𝚎-𝙸𝙳>

🔹 What should we remember?

⚠️ Import does not create the resource or automatically generate a complete Terraform configuration.

It brings the existing resource into Terraform state. You must still ensure your configuration accurately represents the resource.

After importing, review the configuration and run 𝚝𝚎𝚛𝚛𝚊𝚏𝚘𝚛𝚖 𝚙𝚕𝚊𝚗 to identify any differences.

💡 Key takeaway:

Terraform Import helps you adopt existing infrastructure without recreating it.

This is especially useful when migrating manually managed cloud resources to Infrastructure as Code.

📂 Practical Terraform examples — GitHub link in the first comment.

Next: How do we safely move or rename Terraform resources without recreating infrastructure?

#Terraform #TerraformAndBeyond #InfrastructureAsCode #IaC #DevOps #Azure #Cloud #SimpleTechWithTarun #LogicIsGOD

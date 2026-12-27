---
icon: material/scale-balance
---

# Responsible and Ethical Use of Bioinformatics Resources

---

## Ethical Considerations

Please be sure to work with your PI and/or Dr. Rokita to understand which metadata, clinical data, and genomic data types are allowed to be stored in public and private spaces.
Please do not share any passwords, tokens, account numbers (e.g. AWS), or IP addresses externally or within GitHub comments, issues, or commits. 
If you have questions, please ask us!

## Submitting Jobs or Tasks

1. HPC: When utilizing the HPC, please be mindful when submitting large or many jobs, as this is a community resource.
2. AWS: We have created an EC2 service catalog product, "BTI Research" for use by researchers in the BTI. 
Each person can utilize their own instance without affecting others' compute.
3. [CAVATICA](https://cavatica.sbgenomics.com/): We primarily utilize CAVATICA for established upstream workflows. 
Jobs will be automatically scheduled and queued based on your user capacity.

## Fiscal Responsibility 

1. AWS: Please only launch an EC2 instance type and volume for the work you will need to do to minimize costs (We are charged for instances per hour and by storage). Below are some ways you can minimize costs.
    
    - Always `STOP` your instance once you are finished, or if are not actively working on the instance (e.g. you have 3 meetings and will not be working on it - you can stop it and come back later).
    - `TERMINATE` your instance once you no longer need it, or if you will not be using it for an extended period of time (weeks - months).

2. CAVATICA: Use of CAVATICA requires set up of a billing group and funds.
Please work with your PI and/or Dr. Rokita if you would like to run tasks in CAVATICA.

    - The NIH has Cloud Credits available for working with specific datasets through application (e.g. [CFDE](https://docs.cavatica.org/docs/common-fund-data-ecosystem) and/or [Kids First](https://commonfund.nih.gov/kidsfirst/cloudcredits)).

3. [Cancer Genomics Cloud (CGC)](https://www.cancergenomicscloud.org/): New users of the CGC get $300 in cloud credits when they create a new account, and this can be used to run and/or test new workflows as desired.
CGC has cloud credits available through [application](https://docs.cancergenomicscloud.org/docs/credits) as well.

## Responsible Use of Artificial Intelligence (AI) in Bioinformatics

Using AI for bioinformatics (e.g. chatbots, GitHub Copilot) can drastically streamline time to project completion as it can be very useful when converting code from one language to another, developing functions, working out bugs, and more.
However, it is very important to consider the information and data we enter into a chatbot or AI assistant.

!!! danger "Do not"
    - Paste any identifiable patient data into any tool other than Children's National Codex, Children's National Claude through Databricks, and Children's National Microsoft Copilot, whether in the form of files or free text. You must be logged into Codex and Copilot with your Children's National SSO login.
    - Paste any identifiable patient data into Claude unless it is connected through our Databricks workspace. Databricks uses your Children's National SSO login. Signing in to Claude with your Children's National email address and a personal password is **not** SSO, and the Rokita Lab Claude Team is **not** HIPAA-compliant. See [how to check your connection](coding-agents.md#using-claude-through-databricks).
    - Utilize unapproved AI software in conjunction with GitHub or your text editor, so that private repositories are not exposed.

Approved AI tools include Children's National Codex, Children's National Claude through Databricks, Children's National Microsoft Copilot, and Claude Code (through the Rokita Lab Claude Team, signed in with your Children's National email address, not SSO).
Codex and Claude Code may be used with GitHub and your text editor.
Each tool has different rules about which data you can use with it. For example, Claude through Databricks is approved for PHI, but the Rokita Lab Claude Team is not.
See [Coding Agents](coding-agents.md) for setup instructions and what data each tool can be used with.


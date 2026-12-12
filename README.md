# Mathias Gutehall

I'm a Principal Solution Architect. I help organizations turn a cloud decision into a platform their teams can run, mostly on AWS and Azure, and on GCP where it's already the estate.

I work from architecture through implementation: account structure, identity, guardrails, and a path teams can ship on. Infrastructure as code, containers, and automation are the usual tools, but the estate decides.

## Public work

- [aws-arch-agent](https://github.com/gutehall/aws-arch-agent): reviews CDK, CloudFormation, and Terraform locally against the Well-Architected pillars. No AWS credentials needed.
- [StackWise](https://github.com/gutehall/StackWise): read-only scan of a live AWS account against rules for security, cost, reliability, and performance. A local model can flag what the rules miss, so the data never leaves your machine.
- [aws-finops-agent](https://github.com/gutehall/aws-finops-agent): read-only cost-savings scan of one AWS account, written up as a self-contained HTML report. A self-hosted model can review the findings but can't change any amounts.
- [aws-org-reference](https://github.com/gutehall/aws-org-reference): builds a client's AWS organization from their own account list. Log archive and security accounts are required, shared networking is a separate apply, and the decisions are written down.
- [rds-dump-restore](https://github.com/gutehall/rds-dump-restore): copies PostgreSQL from RDS or Aurora in one AWS account to a database in another. A Fargate task streams the dump to S3, and the restore account loads the latest object.
- [SightLine](https://github.com/gutehall/Sightline): Sightline reviews infrastructure changes before you apply them. You give it a Terraform plan, a CloudFormation change set, or a CDK synth directory, and a short file of rules your architects care about.
- [aws-security-agent](https://github.com/gutehall/aws-security-agent): scans an AWS account read-only for security findings and writes a self-contained HTML report. Optional local LLM review via Ollama. 

## Elsewhere

- [dm3.io](https://dm3.io)
- [LinkedIn](https://www.linkedin.com/in/mathias-gutehall)
- [AI Lounge](https://ai.lounge.ai/@gutehall)

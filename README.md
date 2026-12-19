# platformpilot-infra

Terraform modules for all AWS infrastructure behind [PlatformPilot](https://github.com/yuvalRipkin/platformpilot): the EKS cluster the operator runs on, the RDS PostgreSQL database (with pgvector) the RAG service retrieves from, and the network and registry around them.

## Layout

```
.
├── bootstrap/       # Remote state backend: S3 bucket + DynamoDB lock table (apply once, first)
├── modules/
│   ├── vpc/         # VPC with public/private subnets and NAT Gateway
│   ├── eks/         # EKS cluster, managed node groups, IRSA
│   ├── rds/         # RDS PostgreSQL + pgvector, encrypted, TLS enforced
│   └── ecr/         # Container registry for the operator image
└── environments/
    └── dev/         # The dev environment composition
```

## Compliance-aware defaults

The modules are shaped by banking-grade constraints (designed against Directive 362) rather than retrofitted:

- **Encryption at rest** with KMS customer-managed keys for EBS, RDS storage, and the S3 state backend
- **Encryption in transit**: TLS enforced on RDS
- **Audit logging**: CloudTrail enabled, VPC Flow Logs to S3, Kubernetes audit policy on EKS
- **Log retention**: S3 lifecycle rules enforce a 24-month minimum
- **Access control**: IRSA for pod-level AWS permissions, no wildcard IAM policies, and GitHub Actions OIDC federation instead of long-lived access keys in CI

## State

Remote state lives in S3 with DynamoDB locking, created by `bootstrap/`. Everything else is applied from `environments/dev/`.

### Fuqiang Sun · 孙富强

Platform architect in Beijing. I work on the layer between cloud accounts and the
engineers who use them: account and IAM structure, Terraform module libraries, and
the self-service paths that let teams provision infrastructure safely without
opening a ticket.

**Currently** — a multi-tenant identity and authorization platform on Kubernetes.
Every tenant gets its own namespace, Terraform state, schema, Redis ACL and gateway
route from one onboarding workflow; Keycloak handles authentication, OPA makes the
authorization decisions, Linkerd carries service-to-service mTLS.

**Before** — LSEG, batch financial data delivery: 1,000+ jobs a day on AWS Glue,
datasets up to a billion records, fifteen AWS accounts across five groups with
production read-only to developers and everything provisioned through Terraform.

**In this account** — mostly small tools I needed and could not find:
`pixie-data-service` (Go, pulls data from the Pixie API) and `mv-files` (Python).
The rest of what I build is internal, so what I can publish here is design writing
rather than production code.

I write things down before I build them — isolation models, IaC change plans,
policy-cache consistency. In a distributed team that is not a soft skill; it is the
only way a decision survives the person who made it.

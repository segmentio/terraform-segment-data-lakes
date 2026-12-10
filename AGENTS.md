# terraform-segment-data-lakes

Terraform modules that create the AWS or Azure resources for a Segment Data Lake. AWS modules live in
`aws_datalake/`, Azure modules in `azure_datalake/`. This repo is public: do not commit secrets or
internal URLs.

## Commands

Run from the repo root (see `Makefile`):

- Lint: `make lint` (runs `tflint`)
- Regenerate module docs: `make docs` (needs `terraform-docs`)
- Install test dependencies: `make install` (Ruby bundler)
- Integration test: `make test` (kitchen converge/verify/destroy; needs AWS credentials, so it is not run in review)

The `Makefile` lint and docs targets point at `./modules/*`, which does not exist at the repo root;
the module directories are under `aws_datalake/modules` and `azure_datalake/modules`. Treat those
two targets as stale and run `tflint` or `terraform-docs` against the module directories directly (inferred, not verified).

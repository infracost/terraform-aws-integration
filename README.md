# Infracost AWS Integration

A Terraform module to set up an AWS integration for Infracost Cloud.

The module creates a cross-account role named `infracost-readonly` (plus `role_suffix`, if set). Infracost Cloud can only assume roles whose name starts with `infracost`, so keep that prefix if you copy or adapt this module.

See the [AWS Integration docs](https://www.infracost.io/docs/integrations/aws_integration/) for more information.

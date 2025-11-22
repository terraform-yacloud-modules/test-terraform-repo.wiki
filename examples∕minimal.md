# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "examples_minimal" {
  source = "git::https://github.com/terraform-yacloud-modules/test-terraform-repo.git?ref=examples/minimal/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |
| <a name="requirement_yandex"></a> [yandex](#requirement\_yandex) | >= 0.100.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_api_gateway"></a> [api\_gateway](#module\_api\_gateway) | ../../ | n/a |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-11-22)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/terraform-yacloud-modules/test-terraform-repo/pull/2)** - breaking change: add space ti required_providers
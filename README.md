<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/tflint-ruleset-aws-meta-banner-dark.png">
  <img alt="tflint-ruleset-aws-meta" src="art/tflint-ruleset-aws-meta-banner-light.png">
</picture>

# TFLint AWS Meta Ruleset

[![Build Status](https://github.com/myerscode/tflint-ruleset-aws-meta/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/myerscode/tflint-ruleset-aws-meta/actions)
[![Latest Release](https://img.shields.io/github/v/release/myerscode/tflint-ruleset-aws-meta)](https://github.com/myerscode/tflint-ruleset-aws-meta/releases/latest)
[![Go Reference](https://pkg.go.dev/badge/github.com/myerscode/tflint-ruleset-aws-meta.svg)](https://pkg.go.dev/github.com/myerscode/tflint-ruleset-aws-meta)
[![Go Report Card](https://goreportcard.com/badge/github.com/myerscode/tflint-ruleset-aws-meta)](https://goreportcard.com/report/github.com/myerscode/tflint-ruleset-aws-meta)
[![License](https://img.shields.io/github/license/myerscode/tflint-ruleset-aws-meta)](https://github.com/myerscode/tflint-ruleset-aws-meta/blob/main/LICENSE)

A TFLint ruleset for AWS best practices, focusing on preventing hardcoded values and promoting flexible, maintainable Terraform code.

This ruleset helps enforce multi-region and multi-partition compatibility by detecting hardcoded AWS regions and partitions in your Terraform configurations. It provides comprehensive coverage across IAM policies, provider configurations, and all AWS resource types where hardcoded values prevent flexible deployments.

## Requirements

- TFLint v0.42+
- Go v1.25

## Installation

TODO: This template repository does not contain release binaries, so this installation will not work. Please rewrite for your repository. See the "Building the plugin" section to get this template ruleset working.

You can install the plugin with `tflint --init`. Declare a config in `.tflint.hcl` as follows:

```hcl
plugin "aws-meta" {
  enabled = true

  version = "0.5.2"
  source  = "github.com/myerscode/tflint-ruleset-aws-meta"
}
```

## Rules

|Name|Description|Severity|Enabled By Default|Link|
| --- | --- | --- | --- | --- |
|aws_hardcoded_ids|Validates that there are no hardcoded AWS account IDs or AMI IDs|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_hardcoded_ids)|
|aws_meta_hardcoded|Validates that there are no hardcoded AWS regions or partitions in ARN values across all resource types|WARNING|✅|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_meta_hardcoded)|
|aws_iam_role_policy_hardcoded_region|Validates that there are no hardcoded AWS regions in IAM role policy documents|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_iam_role_policy_hardcoded_region)|
|aws_iam_role_policy_hardcoded_partition|Validates that there are no hardcoded AWS partitions in IAM role policy documents|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_iam_role_policy_hardcoded_partition)|
|aws_iam_policy_hardcoded_region|Validates that there are no hardcoded AWS regions in IAM policy documents|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_iam_policy_hardcoded_region)|
|aws_iam_policy_hardcoded_partition|Validates that there are no hardcoded AWS partitions in IAM policy documents|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_iam_policy_hardcoded_partition)|
|aws_provider_hardcoded_region|Validates that there are no hardcoded AWS regions in provider configuration|WARNING|❌|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_provider_hardcoded_region)|
|aws_service_principal_hardcoded|Validates that service principals don't use hardcoded DNS suffixes (e.g., amazonaws.com)|WARNING|✅|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_service_principal_hardcoded)|
|aws_service_principal_dns_suffix|Validates that service principals don't use dns_suffix interpolation|WARNING|✅|[docs](https://myerscode.github.io/tflint-ruleset-aws-meta/rules/aws_service_principal_dns_suffix)|

For detailed examples and usage information, see the [documentation site](https://myerscode.github.io/tflint-ruleset-aws-meta/).



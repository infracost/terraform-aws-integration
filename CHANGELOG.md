# Changelog

## [0.7.0](https://github.com/infracost/terraform-aws-integration/compare/v0.6.0...v0.7.0) (2026-12-09)


### Features

* grant Bedrock profile metadata access - TRK-1437 ([#26](https://github.com/infracost/terraform-aws-integration/issues/26)) ([ed5a94a](https://github.com/infracost/terraform-aws-integration/commit/ed5a94af80e1318a385a9eb179afef036884ea0e))


### Miscellaneous

* Drop invalid HeadObject IAM action from Terraform integration ([#29](https://github.com/infracost/terraform-aws-integration/issues/29)) ([7cda810](https://github.com/infracost/terraform-aws-integration/commit/7cda810e12398598f3eca59b92902b6d6a040d71))


### Documentation

* note the role name must start with infracost ([#28](https://github.com/infracost/terraform-aws-integration/issues/28)) ([a2d0104](https://github.com/infracost/terraform-aws-integration/commit/a2d01043f9ad5b1eaf61a652dd2dc9347f78cfe8))

## [0.6.0](https://github.com/infracost/terraform-aws-integration/compare/v0.5.0...v0.6.0) (2026-10-09)


### Features

* grant S3 agent configuration reads ([#25](https://github.com/infracost/terraform-aws-integration/issues/25)) ([bdff0e1](https://github.com/infracost/terraform-aws-integration/commit/bdff0e16a048b2e6be7ab6ab828f0e1d1b1657f6))


### Bug Fixes

* grant Bedrock catalog access to integration roles ([#24](https://github.com/infracost/terraform-aws-integration/issues/24)) ([f168fb4](https://github.com/infracost/terraform-aws-integration/commit/f168fb450b695997ac2075013b7d8f9d8801cc3c))


### Miscellaneous

* pin GitHub Actions to SHAs (FIX-831) ([#22](https://github.com/infracost/terraform-aws-integration/issues/22)) ([af11985](https://github.com/infracost/terraform-aws-integration/commit/af11985cf886d3f7d4d6cd03b0e034150bb7c512))

## [0.5.0](https://github.com/infracost/terraform-aws-integration/compare/v0.4.0...v0.5.0) (2026-09-25)


### Features

* **s3-storage-lens:** add enable_advanced_metrics variable ([#20](https://github.com/infracost/terraform-aws-integration/issues/20)) ([98e4bb2](https://github.com/infracost/terraform-aws-integration/commit/98e4bb247bcbbac99d33a7c44606b5a64cc5e604))

## [0.4.0](https://github.com/infracost/terraform-aws-integration/compare/v0.3.2...v0.4.0) (2026-09-01)


### Features

* add optional infracost-bedrock role for invoking Claude models ([#18](https://github.com/infracost/terraform-aws-integration/issues/18)) ([5eaf19e](https://github.com/infracost/terraform-aws-integration/commit/5eaf19eaebefbaa3b3beeecb8882aad5050d9fa2))

## [0.3.2](https://github.com/infracost/terraform-aws-integration/compare/v0.3.1...v0.3.2) (2026-07-06)


### Bug Fixes

* gate aws_organizations_organization data source on enable_data_exports ([#13](https://github.com/infracost/terraform-aws-integration/issues/13)) ([9953e8b](https://github.com/infracost/terraform-aws-integration/commit/9953e8b17f2d4794ecc598801e4b754de8d7aa37))
* remove bcm-pricing-calculator:* iam permission ([#16](https://github.com/infracost/terraform-aws-integration/issues/16)) ([8000903](https://github.com/infracost/terraform-aws-integration/commit/8000903a707359ee684d6001e0f0adc38e1a02d3))

## [0.3.1](https://github.com/infracost/terraform-aws-integration/compare/v0.3.0...v0.3.1) (2026-06-26)


### Bug Fixes

* grant Transit Gateway and Client VPN describe for idle checks ([#11](https://github.com/infracost/terraform-aws-integration/issues/11)) ([b94e441](https://github.com/infracost/terraform-aws-integration/commit/b94e441fc76adcd835b1985140629520d04013f3))

## [0.3.0](https://github.com/infracost/terraform-aws-integration/compare/v0.2.0...v0.3.0) (2026-06-15)


### Features

* add anomaly monitor provisioning submodule ([#9](https://github.com/infracost/terraform-aws-integration/issues/9)) ([2e5fb20](https://github.com/infracost/terraform-aws-integration/commit/2e5fb208b5af312679994f0b13b9534046e5e437))

## [0.2.0](https://github.com/infracost/terraform-aws-integration/compare/v0.1.2...v0.2.0) (2026-06-03)


### ⚠ BREAKING CHANGES

* remove account_region output and aws_region data source ([#7](https://github.com/infracost/terraform-aws-integration/issues/7))

### Miscellaneous

* remove account_region output and aws_region data source ([#7](https://github.com/infracost/terraform-aws-integration/issues/7)) ([a5dcbe9](https://github.com/infracost/terraform-aws-integration/commit/a5dcbe94a885a64d27891d4f0d2db0342beeaafe))

## [0.1.2](https://github.com/infracost/terraform-aws-integration/compare/v0.1.1...v0.1.2) (2026-05-29)


### Miscellaneous

* add managed view only access and clean permissions ([#4](https://github.com/infracost/terraform-aws-integration/issues/4)) ([5834454](https://github.com/infracost/terraform-aws-integration/commit/5834454b934dfdbf5ec759a4044500d66a8f96ea))

## [0.1.1](https://github.com/infracost/terraform-aws-integration/compare/v0.1.0...v0.1.1) (2026-05-28)


### Miscellaneous

* add cloudtrail lookup for cost spike correlation ([#2](https://github.com/infracost/terraform-aws-integration/issues/2)) ([0c46ead](https://github.com/infracost/terraform-aws-integration/commit/0c46ead7373125b590583c5e82a1b8a33bed9ca5))

## 0.1.0 (2026-05-26)


### Miscellaneous

* initial commit from cross-account-link ([6d4bf8c](https://github.com/infracost/terraform-aws-integration/commit/6d4bf8c7ff1523bf0fd9ba5c5b798af63a6e4869))

# Changelog

## v2.2.0

### Added

- The custom domain is optional: `domain_to_certificate` and `top_level_domain` default to `null`, which skips the ACM certificate, its validation records, the Route53 alias record, the API Gateway custom domain and the base path mapping. `api_gateway_url` then returns the stage's execute-api URL and `certificate_arn` is `null`.
- `top_level_domain` is validated: it is required when `domain_to_certificate` is set.

### Upgrading

No change for callers that set a domain. Those resources moved to `[0]` addresses; `moved` blocks carry the state over, so the plan shows no replacement.

## v2.1.0

- `permissions_boundary`: attach a permissions boundary to the execution role (root module and `modules/lambda`), for deploy roles that may only create bounded roles. Defaults to `null` (no change for existing callers); a value that isn't an IAM policy ARN is rejected at plan time.

The boundary also limits what `secret_arns` and any policy you attach to `lambda_role_name` can grant: an action the boundary doesn't allow stays denied.

## v2.0.0

### Breaking

- **HTTP API replaced by a regional REST API.** The `aws_apigatewayv2_*` resources are destroyed and `aws_api_gateway_*` ones created; the custom domain and Route53 record are recreated, so expect a short interruption on the API domain while it switches.
- `secret_name` (an existing secret, looked up by name) is replaced by `secret_arns` (a list). Pass `data.aws_secretsmanager_secret.x.arn` to keep the old behaviour.
- `handler` is replaced by `image_command` (a list, optional). Use `image_command = ["lambda.handler"]` for the old behaviour; leave it unset to run the image's CMD.
- Removed `region` (unused), `lambda_runtime` and `source_code_hash` (no effect on image functions).
- Requires AWS provider >= 6.26.0 and Terraform >= 1.5.
- API Gateway access logs are off by default (`access_logs_enabled`), since REST APIs need the account CloudWatch role. The log group is now `/aws/api_gw/<application_name>`.

### Fixed

- Provisioned concurrency was paid for but never used: API Gateway invoked the unqualified function (`$LATEST`) while provisioned concurrency sat on the published version. Traffic now goes through the `live` alias, which carries the provisioned concurrency.

### Added

- `response_streaming`, `integration_timeout_milliseconds`, `binary_media_types`, `stage_name`.
- `architectures`, `memory_size`, `timeout_seconds`, `log_retention_days`, `reserved_concurrency`, `vpc_config`, `tags`.
- API-wide throttling (`throttling_burst_limit`, `throttling_rate_limit`).
- Outputs `lambda_alias_arn`, `lambda_role_name`, `api_gateway_invoke_url`, `rest_api_id`.
- `terraform test` suite with a mocked provider, and `examples/streaming`.

## v1.1.0 and earlier

Container Lambda behind an HTTP API with a custom domain. No changelog was kept; see the git history.

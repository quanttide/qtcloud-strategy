# Changelog

## [Unreleased]

- 站点资源（OSS 桶 / CDN 域名 / CDN 规则 / DNS 记录）补 `manifests/terraform/` 并 import 进 terraform 状态；`deploy` 工作流先 `terraform apply` 再上传
- 收 qtstrategy 的 site：`src/site` 改组为本应用的 `src/lite`（包名 `qtcloud-strategy-lite`），补 `deploy-lite.yml`（tag `lite/**` → 桶 `qtcloud-strategy-lite` → CDN `lite.strategy.cloud.quanttide.com`）

## [0.0.1] - 2026-09-01

- 初始化项目结构和文档

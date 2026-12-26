# actiontest

<!-- github-actions-workflows -->
## GitHub Actions Workflows

本仓库 `.github/workflows/` 下共有 **4** 个 workflow：

| Workflow | 名称 | 触发 | Runner | 主要步骤 | 用到的 secrets / vars |
|---|---|---|---|---|---|
| `act.yml` | CI | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → Run a one-line script → Run a multi-line script | — |
| `act1.yml` | CI1 | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → curl before → Use local WARP composite action → curl after | — |
| `act2.yml` | CI2 | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → curl before → Use local WARP composite action → curl after | — |
| `ipv6test.yml` | ipv6test | workflow_dispatch | ubuntu-latest | build: uses:actions/checkout → Run a multi-line script → Set up WARP → Run a multi-line script | — |

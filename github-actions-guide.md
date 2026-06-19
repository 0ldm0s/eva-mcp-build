# GitHub Actions CI/CD 指南

> 本文档面向使用 eva-mcp-build 的第三方 MCP 开发者，说明 GitHub Actions 多平台编译的配置方法、免费版限制和注意事项。

## 一、免费版限制

GitHub Free 账户的 Private 仓库每月享有 **2,000 分钟**免费 Actions 额度。

### 分钟消耗倍率

不同操作系统的 runner 消耗倍率不同——macOS 是 Linux 的 10 倍：

| 操作系统 | 每分钟费率 | 消耗倍率 |
|---------|-----------|---------|
| Linux (x64) | $0.006 | 1x |
| Linux (arm64) | $0.005 | ~1x |
| Windows (x64) | $0.010 | ~2x |
| **macOS (M1/Intel)** | **$0.062** | **~10x** |

### 5 平台矩阵的单次消耗估算

假设每个平台编译耗时约 5 分钟（含依赖编译）：

| 平台 | Runner | 实际编译 | 免费分钟消耗 |
|------|--------|---------|------------|
| linux-x86_64 | ubuntu-latest | ~3min | 3 |
| linux-aarch64 | ubuntu-24.04-arm | ~3min | 3 |
| macos-aarch64 | macos-latest | ~5min | 50 |
| macos-x86_64 | macos-13 | ~5min | 50 |
| windows-x86_64 | windows-latest | ~5min | 10 |
| **合计** | | | **~116** |

**2000 / 116 ≈ 每月可完整编译 17 次**。

### 其他限制

| 项目 | 免费版额度 |
|------|-----------|
| Artifact 存储 | 500 MB |
| 缓存存储 | 10 GB |
| Public 仓库 | **无限免费** |

> 如果分钟数不够用，考虑升级 GitHub Pro（3,000 分钟/月）或使用 Public 仓库（无限免费，但代码和 Secrets 配置可见）。

## 二、⚠️ 重要：避免频繁触发 CI

### 不要改一点推一点

**每次推送 tag 都会触发 5 个平台的并行编译，消耗约 116 免费分钟。**

错误的开发习惯：

```
改了 1 行代码 → git tag v1.0.1 → git push --tags → 触发 CI（消耗 116 分钟）
发现 bug → 改 1 行 → git tag v1.0.2 → git push --tags → 再次触发 CI（又消耗 116 分钟）
又发现问题 → 改 1 行 → git tag v1.0.3 → git push --tags → 再次触发 CI（又消耗 116 分钟）
```

一天就消耗了 348 分钟，接近月度额度的 1/5。

### 正确的开发流程

```
1. 本地开发和测试
   - eva-mcp-build test    ← 本地编译 + 测试（不消耗 GitHub 分钟）
   - 反复修改、反复测试，直到满意

2. 确认无误后，一次性推送
   - git tag v1.0.0
   - git push --tags       ← 触发一次 CI（消耗 ~116 分钟）

3. 如果 CI 失败
   - 查看日志定位问题
   - 本地修复 + 本地测试
   - git tag v1.0.1
   - git push --tags       ← 再触发一次
```

**原则：本地充分测试后再推送。CI 是验证平台，不是开发平台。**

### CI 调试技巧

如果不确定 CI 能否通过，可以先只跑一个平台：

```yaml
# 临时限制只编译 Linux（消耗最少）
strategy:
  matrix:
    include:
      - os: ubuntu-latest
        platform: linux-x86_64
```

确认流程没问题后，再恢复完整 5 平台矩阵。

或者使用 `workflow_dispatch`（手动触发），不绑定 tag 推送：

```yaml
on:
  workflow_dispatch:  # 只在 Actions 页面手动点击时触发
```

## 三、平台矩阵配置

### 支持的平台

| 平台标识 | GitHub Runner | 架构 | 备注 |
|---------|--------------|------|------|
| linux-x86_64 | `ubuntu-latest` | x86_64 | 标准 Linux |
| linux-aarch64 | `ubuntu-24.04-arm` | ARM64 | ARM Linux（免费） |
| macos-aarch64 | `macos-latest` | ARM64 | Apple Silicon (M1/M2/M3) |
| macos-x86_64 | `macos-13` | x86_64 | Intel Mac |
| windows-x86_64 | `windows-latest` | x86_64 | Windows |

### 精简平台（节省分钟数）

所有 5 个平台都是推荐保留的——Intel Mac 保有量依然很大（2020 年前生产的 Mac 全部是 Intel 架构），Linux ARM 在服务器和嵌入式领域广泛使用。不建议移除任何平台。

如果月度分钟确实紧张，可以通过以下方式节省：

- **减少编译频率**：本地充分测试后再推送（参见第二章）
- **使用 Cargo 缓存**：`Swatinem/rust-cache@v2` 减少重复编译时间
- **升级 GitHub Pro**：3,000 分钟/月（$4/月）
- **使用 Public 仓库**：Actions 无限免费（但代码和配置可见）

### 特定平台场景：精简矩阵或免 CI

如果你的 MCP 工具只面向特定平台用户，可以根据实际情况精简甚至跳过 CI/CD：

**场景 1：仅 Windows（如 COM 操作、Windows API 交互类 MCP）**

目标用户只有 Windows，编译跨平台版本没有意义。推荐：**本地开发 → 本地编译 → 直接发布**，完全不走 CI/CD。

```bash
# 本地一条龙
eva-mcp-build build
eva-mcp-build submit --platform windows-x86_64
```

**场景 2：仅 Linux ARM（如树莓派集成控制类 MCP）**

目标设备是树莓派等 ARM Linux 设备。推荐：在 GitHub Actions 中只保留目标平台。

```yaml
matrix:
  include:
    - os: ubuntu-24.04-arm
      platform: linux-aarch64
```

或者如果开发者手头就有树莓派，直接本地编译本地发布。

**场景 3：仅 macOS（如 Apple 生态集成类 MCP）**

```yaml
matrix:
  include:
    - os: macos-latest
      platform: macos-aarch64
    - os: macos-13
      platform: macos-x86_64
```

**判断原则**：如果你的 MCP 工具调用了平台特定 API（Windows COM、macOS Metal、Linux 专有库等），目标用户只可能在那个平台上使用——编译其他平台版本是浪费。通用工具（如网络请求、文件处理、数据分析）则应该保留全平台。

## 四、Cargo.toml 依赖配置

### CI 模式（git 依赖）

rmcp fork 是公开仓库（`https://gitlab.com/0ldm0s/rmcp.git`），CI 中直接克隆：

```toml
[dependencies]
rmcp = { git = "https://gitlab.com/0ldm0s/rmcp.git", features = ["macros", "transport-io"] }
```

### 本地开发模式（path 依赖覆盖）

本地开发时用 `.cargo/config.toml` 覆盖为 path 依赖（方便修改 rmcp 源码）：

```toml
# .cargo/config.toml
# ⚠️ 此文件不要提交到 git（加入 .gitignore）
[patch."https://gitlab.com/0ldm0s/rmcp.git"]
rmcp = { path = "../../rust/rmcp/crates/rmcp" }
```

### 没有本地 rmcp 副本？

如果不需要修改 rmcp 源码，直接用 git 依赖即可，不需要 patch。Cargo 会自动克隆到缓存目录。

## 五、Secrets 配置

### 必须配置的 Secret

| Secret 名称 | 用途 | 来源 |
|-------------|------|------|
| `EVA_STORE_TOKEN` | Store API 认证 | 本地执行 `eva-mcp-build submit` 后获取 |

### 配置步骤

1. 在本地执行 `eva-mcp-build submit`，注册 MCP 后获取 API Token
2. 打开 GitHub 仓库 → Settings → Secrets and variables → Actions
3. 点击 "New repository secret"
4. Name: `EVA_STORE_TOKEN`，Value: （你的 API Token）
5. 保存

### 为什么必须用 Private 仓库

- Secrets 在 Public 仓库中也可配置，但 workflow 运行日志公开可见
- 虽然 Secrets 值本身会被遮蔽（显示为 `***`），但间接泄露风险更高
- Public 仓库的 Actions 日志任何人都能查看

**如果选择 Public 仓库，密钥安全性由开发者自行负责。**

## 六、完整 Workflow 模板

`eva-mcp-build init` 会自动生成此文件到 `.github/workflows/build-mcp.yml`。

```yaml
name: 编译 MCP（多平台）

on:
  push:
    tags: ['v*']
  workflow_dispatch:  # 手动触发（测试用）

env:
  CARGO_TERM_COLOR: always

jobs:
  build:
    strategy:
      fail-fast: false  # 一个平台失败不影响其他平台
      matrix:
        include:
          - os: ubuntu-latest
            platform: linux-x86_64
          - os: ubuntu-24.04-arm
            platform: linux-aarch64
          - os: macos-latest
            platform: macos-aarch64
          - os: macos-13
            platform: macos-x86_64
          - os: windows-latest
            platform: windows-x86_64

    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - name: 安装 Rust 工具链
        uses: dtolnay/rust-toolchain@stable

      - name: 安装 Go（eva-mcp-build 依赖）
        uses: actions/setup-go@v5
        with:
          go-version: '1.24'

      - name: 安装 eva-mcp-build
        run: go install eva-mcp-build@latest

      - name: Cargo 缓存
        uses: Swatinem/rust-cache@v2

      - name: 编译
        env:
          EVA_STORE_TOKEN: ${{ secrets.EVA_STORE_TOKEN }}
        run: eva-mcp-build build

      - name: 上传到 Store
        env:
          EVA_STORE_TOKEN: ${{ secrets.EVA_STORE_TOKEN }}
        run: eva-mcp-build submit --platform ${{ matrix.platform }}
```

## 七、工作流速查

| 需求 | 操作 |
|------|------|
| 测试 CI 是否正常 | `workflow_dispatch` 手动触发（不消耗 tag） |
| 正式发布新版本 | `git tag v1.0.0 && git push --tags` |
| 查看编译状态 | GitHub 仓库 → Actions 标签页 |
| 查看分钟消耗 | GitHub → Settings → Billing → Actions |
| 调试编译失败 | 点击失败的 job → 查看日志 |
| 精简平台节省分钟 | 修改 matrix include 列表 |

## 八、常见问题

### Q: CI 中编译失败，提示找不到 EVA_STORE_TOKEN？

A: 检查仓库 Settings → Secrets 中是否配置了 `EVA_STORE_TOKEN`。Secret 名称区分大小写。

### Q: macOS 编译特别慢？

A: macOS runner 消耗分钟数是 Linux 的 10 倍。考虑用 Cargo 缓存（`Swatinem/rust-cache@v2`）减少重复编译。首次编译后，后续编译会快很多。

### Q: 如何只更新一个平台的产物？

A: 修改 workflow 的 matrix，只保留目标平台，然后 `workflow_dispatch` 手动触发。其他平台的产物不受影响。

### Q: 免费分钟用完了怎么办？

A: GitHub 会暂停 Actions 运行（不会自动扣费，除非绑定了支付方式）。等待下月重置，或升级到 GitHub Pro（3,000 分钟/月），或使用 Public 仓库（无限免费）。

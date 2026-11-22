# envlens

[English](README.md) | [简体中文](README.zh-CN.md)

**你的 `.env.example` 是一份契约承诺。`envlens` 静态检查你的业务代码、本地 `.env` 与部署清单（Docker Compose / Kubernetes 等）是否真正兑现了这份承诺。**

`envlens` 是一个**零第三方依赖**的环境变量静态审计命令行工具，同时读取四类来源并精确报告行号级差异：代码中读取的变量、`.env.example` 声明的变量、本地 `.env` 定义的变量，以及部署清单供给的变量。

```console
$ envlens check .
ERROR   missing-from-example (7) — read in code but not declared in any example file
  SENTRY_DSN           src/app.py:9
  GITHUB_TOKEN         src/worker.go:9
  ...
ERROR   unprovisioned (5) — read in code but supplied by no runtime manifest
  OTEL_ENDPOINT        src/db.ts:2
  ...
13 errors · 5 warnings · 0 info
5 files scanned (Python 1, TypeScript 1, Ruby 1, Rust 1, Go 1)
```

## 操作工作流与流程图

```mermaid
flowchart LR
    A["1. 静态扫描四类来源<br/>(多语言源码 + .env.example + .env + Compose/K8s)"] --> B["2. 按 9 条规则审计对齐情况<br/>(envlens check . / --format github)"]
    B -->|示例文件缺漏变量| C["3. 生成或安全追加契约<br/>(envlens init / envlens fix)"]
    B -->|追踪单个变量链路| D["全链路溯源<br/>(envlens explain KEY)"]
    C --> B
```

## 9 条审计规则（支持 20+ 编程语言与 8 类部署清单）

| 规则 | 默认级别 | 含义 |
| --- | --- | --- |
| `missing-from-example` | error | 代码读取了变量，但未在示例文件中声明 |
| `unused-in-code` | warning | 示例文件声明了变量，但扫描源码中无人读取 |
| `local-missing` | warning | 示例文件有声明，但本地 `.env` 缺失 |
| `local-extra` | warning | 本地 `.env` 定义了未写入示例文件的变量 |
| `unprovisioned` | error | 代码读取了变量，但运行时部署清单未注入 |
| `secret-in-example` | error | 应提交到 Git 的示例文件中疑似包含真实密钥 |
| `duplicate-key` | warning | dotenv 文件内重复定义同一键名 |
| `invalid-line` | warning | 既非注释也非赋值的异常行 |
| `case-collision` | warning | 仅大小写不同而在 POSIX Shell 下冲突的变量 |

## 安装与常用工作流命令

```bash
git clone https://github.com/NPLMSHJTR/envlens.git
cd envlens
pipx install .   # 或 pip install .（仅需 Python 3.11+，零依赖）
```

```bash
# 1. 审计当前项目并输出行号级问题
envlens check .

# 2. 从代码反向生成初始 .env.example（仅当尚无示例文件时）
envlens init

# 3. 安全追加缺失键名，不改动已有注释与顺序
envlens fix

# 4. 追踪单个环境变量的声明、读取与部署供给位置
envlens explain DATABASE_URL

# 5. 在示例仓库上体验全部报错输出
envlens check examples/demo-service
```

## CI 与配置示例

支持输出 `text`、`json` 与 `github`（在 PR diff 上自动标注 `::error`），可通过根目录 `.envlens.toml` 或 `pyproject.toml` 中的 `[tool.envlens]` 配置忽略规则，亦可直接使用 GitHub Action `NPLMSHJTR/envlens@main`。

```bash
python -m pip install -e .
python -m unittest discover -s tests -t tests
```

## 开源协议

MIT，详见 [LICENSE](LICENSE)。

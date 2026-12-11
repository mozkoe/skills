---
name: git-commit
description: Standardizes Git commit workflow and Conventional Commits messages across projects. Use when the user asks to commit changes, follow commit conventions, draft a commit message, summarize functional changes for a commit, or include updated version numbers when committing (e.g., "提交代码", "按规范提交", "git commit", "写 commit message").
license: Complete terms in LICENSE.txt
---

# Git Commit 规范与提交流程

## 1. 提交前检查

在执行 `git commit` 之前，按顺序完成以下核验：

1. **查看工作区与差异**：执行 `git status -s`、`git diff --stat` 与 `git diff --cached --stat`，确认本次提交覆盖的确切文件，不凭记忆总结改动。
2. **对齐仓库提交风格**：执行 `git log -n 10 --oneline`，沿用目标仓库的语言（中文/英文）和前缀习惯。
3. **核对版本号变更**：检查 `manifest.json`、`package.json`、`pom.xml`、`build.gradle`、`pyproject.toml` 等版本文件是否有改动；若版本号已更新，必须在 Commit 信息与最终回复中明确写出新版本号（含 `versionCode` / 构建号，如有）。
4. **敏感信息与脏文件防线**：严禁提交密钥、证书、`.env`、本机路径凭据、未忽略的构建产物或与本次任务无关的改动。
5. **运行质量校验**：若仓库配置了 lint 或自动化测试（优先参考仓库 `AGENTS.md` / `package.json`），在提交前执行并确认通过；若因环境限制无法执行，向用户明确说明。

## 2. Commit Message 规范

采用 **Conventional Commits** 格式，默认使用简洁中文（若仓库历史为英文则改用英文）：

```text
<type>(<可选 scope>): <一句话概括核心变更>

- <主要功能点 / 修复点 1（说清改动与影响，必要时点明根因）>
- <主要功能点 / 修复点 2>
- <版本号更新与测试补充（如有）>
```

### 常用 `type`

| type | 适用场景 |
| --- | --- |
| `feat` | 新增功能 |
| `fix` | 修复 Bug / 缺陷 |
| `refactor` | 重构代码（不改变外部功能行为） |
| `perf` | 性能优化 |
| `style` | 代码格式、空白、分号等纯样式调整 |
| `test` | 新增或修改测试 |
| `docs` | 仅文档变更 |
| `chore` | 依赖、版本更新、脚手架或杂项维护 |
| `build` | 构建系统、打包配置变更 |
| `ci` | CI/CD 流水线配置变更 |
| `revert` | 回滚历史提交 |

### 编写要点

- **标题行（Subject）**：简洁明确、动词开头、不加句号；单次提交若同时包含版本升级，可在标题末尾标注版本（如 `（v1.0.7）`）并在正文列明 `versionName` / `versionCode`。
- **正文（Body）**：多点改动或重要缺陷修复必须补充 `- ` 列表，逐条说明**改了什么、解决了什么问题**，避免笼统的“修改代码 / 修复问题 / update”。
- **拆分建议**：若工作区混杂互不相关的改动，优先分文件 `git add <path>` 分批提交，而非无差别 `git add -A`。

## 3. 执行与边界约束

- 使用分段 `-m` 提交，确保标题与正文间保留空行：
  ```bash
  git add <确认无误的文件>
  git commit -m "<type>: <标题>" -m "- <要点1>
  - <要点2>"
  ```
- 提交完成后执行 `git log -n 1 --stat` 核对提交哈希、分支和实际入库文件。
- **不要**在用户未明确要求时执行 `git push`。
- **不要**未经用户同意使用 `--no-verify` 跳过钩子，或 `--amend` 改写已推送的历史提交。

## 4. 向用户汇报

提交成功后简洁汇报：
- 当前分支与短 Commit Hash
- 本次变更对应的版本号（如有版本更新）
- 最终 Commit Message 摘要
- 提交前已通过的检查项（lint / 单测）及未推送提示

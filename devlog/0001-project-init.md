# 0001 项目初始化与 GitHub 仓库建立

- 日期：2026-12-27
- 仓库：<https://github.com/Brellary/MAClans>
- 分支：`main`

## 目标

把本地从 MaaPracticeBoilerplate 模板复制出来的工程纳入 Git 管理，并推送到新建的 GitHub 仓库，借助仓库自带的 GitHub Actions 完成后续打包。

## 本地完成的操作

1. 在项目根目录执行 `git init`，把默认分支重命名为 `main`。
2. 添加远程仓库：

   ```powershell
   git remote add origin https://github.com/Brellary/MAClans.git
   ```

3. 添加 MaaCommonAssets 子模块：

   ```powershell
   git submodule add --depth 1 https://github.com/MaaXYZ/MaaCommonAssets assets/MaaCommonAssets
   ```

   这一步是必需的。本地 `assets/resource/model/ocr/` 被 `assets/resource/model/.gitignore` 忽略，不会提交到仓库；CI 打包时通过该子模块提供 OCR 模型，`tools/install.py` 中的 `configure_ocr_model()` 也会检查这个目录。

4. 把运行时生成的空文件 `validation-output.txt` 加入 `.gitignore`，避免提交无关文件。
5. 提交并推送初始化版本：

   ```powershell
   git add .
   git commit -m "init: MaaFramework project template"
   git push -u origin main
   ```

   提交号：`4467b00`，共 54 个文件。

## 对 GitHub 做了什么

- 创建并推送 `main` 分支。
- 推送了模板自带的两个工作流：
  - `.github/workflows/check.yml`：分支推送或 PR 时校验 pipeline 与 interface 的 schema。
  - `.github/workflows/install.yml`：分支推送时构建 Windows、macOS、Linux 与 Android 产物；推送 `v*` 标签时额外创建 GitHub Release。
- 子模块指针 `assets/MaaCommonAssets` 已随主仓库提交。
- 当时没有创建 tag，因此还没有正式 Release。

## GitHub 侧需要手动设置的项

- `Settings → Actions → General → Workflow permissions` 需要开启 `Read and write permissions`，否则后续 release 任务无法创建 Release。
- Android 正式签名需要在 `Settings → Secrets and variables → Actions` 中添加 `KEYSTORE_BASE64`、`KEYSTORE_PASSWORD`、`KEY_ALIAS`、`KEY_PASSWORD`；不配置时使用临时签名，仅供测试。

## 验证

- 本地 `git rev-parse HEAD` 与远端 `git ls-remote origin refs/heads/main` 一致。
- 推送到 `main` 后，仓库的 Actions 会自动触发 `check` 与 `install`。

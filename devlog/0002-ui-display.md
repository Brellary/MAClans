# 0002 界面显示能力补全

- 日期：2026-12-27
- 仓库：<https://github.com/Brellary/MAClans>
- 分支：`main`
- 提交：`b879fa4 feat: complete project interface display metadata`

## 目标

在不改变 MaaFramework 任务逻辑的前提下，把 `assets/interface.json` 从最小模板补全为可用的 Project Interface V2 界面描述：项目信息、多语言、图标、任务分组与说明、五种配置项、全局设置、预设和运行时提示，并让打包产物带上这些文件。

## 一、对 GitHub 做了什么

### 1. 提交并推送

本次修改以 `b879fa4` 提交到 `main` 并推送到 `https://github.com/Brellary/MAClans`。远程 `main` 与本地一致。上一次提交是 `4467b00`（初始模板与子模块），见 [0001](./0001-project-init.md)。

### 2. 提交内容

| 文件 | 变更 |
| --- | --- |
| [assets/interface.json](../assets/interface.json) | 补全项目信息、控制器/资源描述、分组、任务、配置项、全局选项、设置分区与预设 |
| [assets/locale/zh_cn.json](../assets/locale/zh_cn.json) | 新增中文翻译（73 个 key） |
| [assets/locale/en_us.json](../assets/locale/en_us.json) | 新增英文翻译（与中文 key 一一对应） |
| [assets/resource/pipeline/my_task.json](../assets/resource/pipeline/my_task.json) | 为 `MyTask1`、`MyTask2`、`MyTask3`、`FindSmallestNumber` 增加 `focus` 消息模板 |
| `assets/resource/image/icons/*.png` | 新增 23 个界面图标 |
| [tools/install.py](../tools/install.py) | 新增 `install_locale()`，打包时把 `assets/locale` 复制到 `install/locale` |
| [Android/pi-profile.yaml](../Android/pi-profile.yaml) | Android 应用 id 改为 `maclans`，显示名改为 `MAClans` |
| [.github/workflows/install.yml](../.github/workflows/install.yml) | 产物名从 `MaaXXX-*` 统一改为 `MAClans-*` |

### 3. 工作流影响

- 推送到 `main` 后，`check` 与 `install` 工作流会自动运行，运行记录在仓库的 Actions 页面。
- `install` 工作流监听 `assets/**`、`**.py`、`Android/**` 等路径，因此本次修改会触发桌面端和 Android 构建。
- **尚未打 `v*` 标签**，所以还没有创建正式 Release。准备发版时执行：

  ```powershell
  git tag v1.0.0
  git push origin v1.0.0
  ```

- 首次使用 Actions 时，需要在 `Settings → Actions → General → Workflow permissions` 中选择 `Read and write permissions`，否则 release 任务无法创建 Release。

## 二、从 MaaFramework 框架到有显示能力需要怎么做

### 1. 先理解各层的分工

- **MaaFramework 核心**负责执行 pipeline 和资源加载，本身不提供界面。
- **Project Interface（PI）** 是一个 `interface.json` 文件，描述“界面上应该显示什么、能配置什么”，是通用 UI 和任务逻辑之间的约定。
- **通用 UI（MXU 等）** 读取 `interface.json`，据此渲染任务列表、配置项、资源选择、图标和公告；用户勾选的任务最终仍然通过 `entry` 找到 pipeline 节点执行。
- 因此，“补界面显示能力”主要就是补好 `interface.json`、多语言文件和图片资源，并按需要补充 pipeline 的 `focus` 提示；界面不会自动实现任务逻辑。

### 2. 具体步骤

1. **确认 pipeline 入口**

   每个任务的 `entry` 必须对应 pipeline 中真实存在的节点名，例如 `MyTask1`、`FindSmallestNumber`。先有可执行入口，界面上的任务才有意义。

2. **补项目基础信息**

   在 `interface.json` 顶层设置 `interface_version: 2`、`name`、`label`、`title`、`icon`、`github`、`version`、`description`、`contact`、`license`、`welcome`。`label`、`title`、`description` 等字段支持以 `$` 开头的国际化 key。

3. **建立多语言**

   ```jsonc
   "languages": {
       "zh_cn": "locale/zh_cn.json",
       "en_us": "locale/en_us.json"
   }
   ```

   翻译文件是“key → 文本”的 JSON 对象；界面里所有需要翻译的字符串写成 `"$key"`。本次把翻译文件放在 `assets/locale/`，并在 `tools/install.py` 中新增复制逻辑，保证 `install/locale/` 随包发布。

   > 注意：不要把翻译文件放进 `assets/resource/`。`tools/validate_schema.py` 会把 `assets/resource` 下所有 JSON 当作 pipeline 校验，翻译文件会因此报错。

4. **补控制器和资源**

   给 `controller`、`resource` 数组的每一项补充 `label`、`description`、`icon`。控制器类型、窗口匹配规则等配置照旧保留。

5. **补任务分组和任务显示**

   顶层 `group` 声明分组，任务的 `group` 引用分组名。任务项可补充 `label`、`description`、`icon`、`default_check`。这样界面会按分组展示任务，并显示说明和图标。

6. **补配置项**

   PI V2 支持五种 `option`：

   - `select`：下拉单选，`cases` + `default_case`
   - `switch`：Yes / No 二选一
   - `checkbox`：多选，可配 `min_count` / `max_count` 和默认值数组
   - `input`：输入框，可配 `pipeline_type`（string / int / bool）、`verify` 校验正则
   - `hotkey`：快捷键捕获框

   配置项通过 `pipeline_override` 把用户的选择映射为 pipeline 字段覆盖，例如 `OcrTask.expected`、`OcrTask.enabled`、`OcrTask.only_rec`、`OcrTask.timeout`、`OcrTask.threshold`。配置项可以在任务级 `task.option`、资源级 `resource.option`、控制器级 `controller.option`、全局 `global_option` 中引用；`setting` 用于声明任务设置页的分区。

7. **加预设**

   `preset` 可以保存一套任务勾选状态和配置项取值，让用户一键切换场景。本次新增了“快速开始”和“完整示例”两个预设。

8. **加运行时显示提示**

   pipeline 节点的 `focus` 可以针对 `Node.PipelineNode.Starting`、`Node.PipelineNode.Succeeded`、`Node.PipelineNode.Failed` 等消息配置模板，并通过 `display` 选择展示渠道：`log`、`toast`、`notification`、`dialog`、`modal`。模板内容同样支持 `$` 国际化 key。

   示例：

   ```jsonc
   "focus": {
       "Node.PipelineNode.Starting": {
           "content": "$focus_task_running",
           "display": ["log", "toast"]
       },
       "Node.PipelineNode.Failed": {
           "content": "$focus_task_failed",
           "display": ["log", "modal"]
       }
   }
   ```

9. **校验**

   ```powershell
   python tools/validate_schema.py --schema-dir deps/tools --resource-dirs assets/resource --exclude-dirs assets/resource/announcement --interface-files assets/interface.json
   npx @nekosu/maa-tools check
   ```

   本次已通过两项校验；同时确认中英文 73 个 key 一致、23 个图标引用都存在，并用临时模拟的 `deps` 跑通了 `tools/install.py`，确认 `install/locale/` 会被复制。

10. **打包并发布**

    CI 中由 `tools/install.py` 把 `resource/`、`interface.json`、`locale/`、`agent/` 和 MaaFramework 运行时组装到 `install/`，再由工作流加入 MXU 并打 zip。推送 `v*` 标签后生成正式 Release。

### 3. 本次项目落地对照

| 界面能力 | 落地位置 |
| --- | --- |
| 品牌、标题、图标、欢迎公告 | `interface.json` 顶层字段 + 图标文件 |
| 中英双语 | `languages` + `assets/locale/*.json` |
| 控制器/资源说明 | `controller[].*`、`resource[].*` |
| 任务分组与说明 | `group`、`task[].group/description/icon` |
| 五类配置项 | `option` 下的 `任务选项1`、`功能开关`、`识别增强`、`超时时间`、`快捷键示例` |
| 全局设置页 | `global_option` + `setting` + `OCR 识别阈值` |
| 预设 | `preset` 下的“快速开始”“完整示例” |
| 运行时提示 | pipeline 的 `focus` |

### 4. 已知边界与后续待办

- 界面字段只负责展示，不会自动实现游戏逻辑；`MyTask1` 到 `MyTask3` 仍是空的占位节点。
- 桌面端 `window_regex` 仍是模板的 `Visual Studio`，需要改成实际目标窗口。
- “自定义识别与动作示例”需要先取消 `interface.json` 末尾 `agent` 配置的注释，并安装 Python 与 `MaaFw`，否则无法生效。
- `快捷键示例` 目前只保存按键，未绑定具体动作（现有 pipeline 没有可用的按键节点）。
- 尚未推送 `v*` 标签，正式 Release 需要自行打标签触发。

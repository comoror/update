# MiDiagTool 版本记录

**🤖 AIGC 声明：本文档全文由人工智能生成。**

> · **生成方式**：依据代码仓库提交历史与发布记录整理成文  
> · **生成工具**：`DeepSeek Harness`（本地 Git 仓库检索）  
> · **生成时间**：2026-12-16 11:17  
> · **资料来源**：`comoror/MiDiagTool` 提交历史、`comoror/update` 的 Release 与 `midiag/version.json` 变更记录  
> · **人工参与**：未人工核实；0.3.0 之前的版本无可靠记录，未收录  

---

## 0.4.1

**发布**：2026-12-16 · `midiag-v0.4.1`

- 系统信息与事件日志改为默认收集，界面移除这两个复选框
- 新增硬件安装日志 `C:\Windows\INF\setupapi.dev.log` 的默认收集
- 更新弹窗只展示版本号，不再展示变更说明
- 日志拷贝改为容错模式，单个文件被占用时跳过并记入 `_skipped_files.txt`

## 0.4.0

**发布**：2026-12-16 · `midiag-v0.4.0`

- 新增「超级小爱」日志收集：客户端 `%LOCALAPPDATA%\MI\XiaoaiAgent\logs`、
  `ProgramData\MI\XiaoaiAgent\Log`，以及 AIService 的 `Log` / `search_log` /
  `rag_log` / `rag_migrator_logs`，另含搜索条、搜索 SDK、场景识别、
  隐私授权日志与 `misso_log.txt`

> ⚠️ 该版本发布时仅打包了上述一项改动。同一版本的后续两次功能提交
> （复选框移除、setupapi 收集）未进入该产物，因此请使用 0.4.1。
> 该 Release 保留仅为不使已下载用户失效，不建议安装。

## 0.3.0

**发布**：2026-09-10 · `midiag-v0.3.0`

- 添加自动更新功能

## 0.0.1 – 0.2.0

早于本文件建立，无版本记录留档。

---

## 维护说明

- 每个版本发布时，在上方追加一节；条目按「用户可感知的变化」描述，不写实现细节。
- 更新弹窗的文案由 `midiag/version.json` 的 `notes` 字段控制：置空时弹窗只显示版本号。
- 本文件随静态资源一同发布，可通过 `https://update.0310298.com/midiag/CHANGELOG.md` 访问。

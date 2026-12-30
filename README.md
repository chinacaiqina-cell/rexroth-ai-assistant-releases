# Rexroth AI Assistant — Windows Releases

此仓库仅用于公开分发 Windows x64 安装包与 SHA-256 校验信息。源码、账号凭据和用户工程文件不在此发布。

- [最新安装包](https://github.com/chinacaiqina-cell/rexroth-ai-assistant-releases/releases/latest)
- 首次安装后，从 Windows 托盘设置中点击「检查软件更新」，无需 GitHub 账号或个人密钥。
- 首次配置 DeepSeek 时，在托盘设置将模型名称改为 `deepseek-flash`（旧版预填的 `deepseek-chat` 已退役；参见 [DeepSeek 官方模型说明](https://api-docs.deepseek.com/quick_start/pricing/)）。只更改模型时，已保存的 API Key 留空、不勾选清除即可保留；已正常使用的配置无需更改。
- 独立开发项目，非 Bosch Rexroth 官方产品。仅对已验证的离线工程对象进行原生读写；不直接连接、启动或下载 PLC。
- 目前为技术预览版，安装前请核对发布资产 SHA-256，实际工程使用前应完成独立离线验收。

## V3.5.0 快速离线验收（不需要 API Key）

安装包内旧版测试表中关于 V3.4.1 和前台库窗口的要求，以此节为准。

1. 更新到 V3.5.0；若电脑安装了多个 IndraWorks 版本，先核对实际运行的版本、补丁及安装路径。关闭 IndraWorks，在 Windows 托盘设置选择对应路径并执行「安装 / 修复原生接口」，再打开离线测试工程。图形接口和原生上下文接口应分别检查。
2. 在原生工程树依次选中两个不同 FB，点击助手的「使用当前选择」。当前上下文应准确切换，无需打开编辑器；无法确认时应提示手动定位，不沿用旧目标。
3. 保持原生 Library Manager 关闭，定位到目标 Application 下的程序，打开助手诊断，点击「读取当前库管理器」。原生库读取不需要前台库窗口。
4. 再打开该 Application 的原生 Library Manager 对照名称、命名空间、有效版本。未解析的占位符应标记待核实；不同工程的库数量可能不同。有效库版本并不代表具体系统变量已完成编译器绑定。
5. 若异常，记录安装版本、补丁和诊断状态/错误码；不要发送 API Key 或真实工程。模型对话和转换测试另外配置 API Key，并经授权后执行。

该版本的独立原生接口已在一个离线 14VRS 环境验证；完整安装版仍需不同电脑和补丁的实机复验。测试期间不连接、运行或下载 PLC，不修改生产工程。

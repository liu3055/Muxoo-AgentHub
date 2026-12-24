# 外置插件索引（本地留档）

本目录保存 Muxoo-AgentHub 当前使用的官方外置插件清单，与 GitHub 预发布 `plugins-latest` 上的资产保持一致：

- 清单与安装包发布地址：<https://github.com/liu3055/Muxoo-AgentHub/releases/tag/plugins-latest>
- 应用内置默认源（`electron/backend/plugin-updater.cjs` 的 `DEFAULT_FEED`）：
  `https://github.com/liu3055/Muxoo-AgentHub/releases/download/plugins-latest/plugin-index.json`
- 清单来源于上游插件仓库 `UltimateREN/AgentHub_skill` 的正式发布（当前为 v0.3.1），安装包与签名保持原样，仅将下载地址改为本仓库镜像地址。

| 文件 | 用途 |
|---|---|
| `plugin-index.json` | Windows 桌面版默认清单 |
| `plugin-index-win32-x64.json` | Windows x64 平台清单 |
| `plugin-index-linux-x64-glibc.json` | Linux x64（glibc）容器网关清单 |

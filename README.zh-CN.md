# Environmental Data

检索生命周期评价（LCA）背景数据集和已发布的环境产品声明（EPD），通过原始链接核对结果。

[English](README.md)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![CI](https://github.com/HiQ-AI/environmental-data/actions/workflows/validate.yml/badge.svg)](https://github.com/HiQ-AI/environmental-data/actions/workflows/validate.yml)

## 适用场景

- **可核验的碳足迹、LCA 与 CBAM / EPD 工作。** 为 AI Agent 和分析人员提供带数据库版本、系统模型、地区和原始链接的 LCI、LCIA 与 GWP100 因子，避免模型臆造数值。
- **对比候选过程与追溯上游。** 在选定背景因子前，核对参考产品、单位、地区与上游供应过程。

**Environmental Data 和 Tinker 怎么选：** 只读检索背景库与已发布 EPD 用 Environmental Data；要在 HiQ Editor 里创建、校验并提交草稿用 [Tinker](https://github.com/HiQ-AI/tinker)。

## 主要功能

- 按数据源、版本、系统模型和地区筛选数据集。
- 按账号权限获取生命周期清单（LCI）、影响评价结果（LCIA）和 GWP100。
- 追溯供应过程，比较结果前核对参考产品、单位和地区。

## 快速开始

已发布的 EPD 可公开查询，背景数据需 HiQ 账号。在 Claude Code 中添加插件市场并安装背景库插件：

```text
/plugin marketplace add HiQ-AI/environmental-data
/plugin install environmental-data@environmental-data
```

查询声明时改装 `epd-data@environmental-data`。Agent 会安装指定版本的 CLI，并在需要时引导你通过浏览器登录。详见 [Claude Code 和 Codex 安装指南](docs/INSTALLATION.md)。

## 与 AI Agent 配合使用

可以直接问：“查找华东电网低压电力数据，给出每千瓦时的 GWP100，并列出数据库版本、系统模型和原始链接。”

[背景库插件](plugins/environmental-data/README.md)支持搜索、匹配和复核，[EPD 插件](plugins/epd-data/README.md)用于查询声明。另见[原铝生产示例](docs/primary-aluminium-china.md)和[数据源清单](plugins/environmental-data/SOURCES.md)。

## HiQ 工具套件

各工具独立安装、独立使用，通过[命令约定 v1](https://github.com/HiQ-AI/cortex-cli/blob/main/command-contract-v1.md) 协同工作。

| 工具 | 定位 | 账号要求 |
| --- | --- | --- |
| [Fixer](https://github.com/HiQ-AI/fixer) | 人与 AI Agent 共用的任务账本与交接流 | 自部署 |
| [Merc](https://github.com/HiQ-AI/merc) | 本机多终端会话池与共享消息板 | 纯本机 |
| [Comms](https://github.com/HiQ-AI/comms) | 常驻 IM 消息守望守护进程与 CLI | 纯本机（需 `dws`） |
| [Handler](https://github.com/HiQ-AI/handler) | 数据库只读查询、临时提权与变更审批网关 | 自部署 |
| [Cortex CLI](https://github.com/HiQ-AI/cortex-cli) | 按清单安装、升级与自检各工具的管家入口 | 纯本机 |
| [Tinker](https://github.com/HiQ-AI/tinker) | LCA 数据集编辑器 CLI 与 stdio MCP 客户端 | 需 HiQ Editor 账号 |
| **[Environmental Data](https://github.com/HiQ-AI/environmental-data)** | 可溯源 LCA 背景库与已发布 EPD 检索 CLI | 需 HiQ 账号（EPD 公开） |

完整生态与协作架构见 [github.com/HiQ-AI](https://github.com/HiQ-AI)。

## 安全与许可

查询为只读操作。安装插件不会授予凭据或数据库许可。商业数据需管理员开通 CLI 权限并重新登录，访问范围取决于账号已获许可的数据库。`GRANT_REQUIRED` 表示访问受限，不代表数据缺失或数值为零。

本仓库提供[分发元数据](docs/DISTRIBUTION.md)和使用说明，不包含凭据、数据库或 CLI 二进制文件。仓库原创内容采用 [MIT](LICENSE) 许可，软件、数据和服务各自适用原有条款。详见[第三方声明](THIRD_PARTY_NOTICES.md)。

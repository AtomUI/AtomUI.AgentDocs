<img src="./resources/images/readme/agentdocs-banner.zh-CN.png" alt="AtomUI AgentDocs：面向 AI 编码 Agent 的 AtomUI 生态文档库"/>
<br/>
<div align="center">

[![llms.txt](https://img.shields.io/badge/llms.txt-ready-e8101f?style=flat-square)](https://llmstxt.org/)
[![MCP · CLI](https://img.shields.io/badge/MCP%20%C2%B7%20CLI-bundle.json-1677ff?style=flat-square)](#给程序使用)
[![License](https://img.shields.io/github/license/AtomUI/AtomUI.AgentDocs?style=flat-square&color=black)](LICENSE)

文档语言：[English](README.md) | [简体中文](README.zh-CN.md)

</div>

AtomUI 生态面向 AI 编码 Agent 的文档库。每个生态产品的每个发布版本，在这里都有一份自动生成的文档：

- **给模型阅读**：符合 [llms.txt 标准](https://llmstxt.org/) 的索引与 Markdown 页面；
- **给程序使用**：`manifest.json` 与结构化知识包 `bundle.json`，供 AtomUI CLI、MCP 等工具查询。

> 本仓库的全部文档由工具生成，请勿手工修改。发现文档问题，请到对应产品仓库修正源码注释或 Agent 叙述文档，
> 修正会随该产品的下一个版本发布到这里。

## 给 Agent 使用

把入口地址交给 Agent 即可：

| 入口 | 地址 |
| --- | --- |
| 全部产品 | `https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/main/llms.txt` |
| 某个产品（最新版本） | `https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/main/<Product>/llms.txt` |
| 某个产品的指定版本 | `https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/main/<Product>/<version>/llms.txt` |

可以放进 `AGENTS.md`、`CLAUDE.md` 或编辑器规则的提示词：

```text
使用 AtomUI 写代码之前，先阅读 https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/main/llms.txt，
打开本项目引用的产品与版本，并在使用任何组件前阅读该版本的规则指南。
AtomUI 的 API 可能与你训练数据中的不同：成员、默认值与 Token 一律以这些文档为准，不要猜测。
```

- 使用与项目引用版本一致的版本目录；没有完全相同的版本时，使用同 `major.minor` 中不高于它的最高版本。
- 上下文有限时读取 `llms-small-<lang>.txt`，需要全量上下文时读取 `llms-full-<lang>.txt`。
- 每个版本的 `guides/rules-<lang>.md` 列出该产品的硬性规则，写代码前应先读。

## 目录结构

```text
llms.txt                          全部产品索引
manifest.json                     库级清单：产品、最新版本、包 ID
<Product>/
├── llms.txt, llms-<lang>.txt     产品入口，指向最新版本
├── manifest.json                 产品级清单：版本列表
└── <version>/                    一个发布版本，发布后不可变
    ├── llms.txt, llms-<lang>.txt 版本索引
    ├── llms-full-<lang>.txt      全量文档
    ├── llms-small-<lang>.txt     精简文档
    ├── llms-semantic-<lang>.md   语义结构聚合
    ├── controls/, services/      组件页与服务页
    ├── guides/                   安装、主题、规则、迁移指南
    ├── api-<lang>.md             附加属性与静态辅助方法
    ├── tokens-<lang>.md          Design Token 参考
    ├── manifest.json             版本级清单：文件、章节与哈希
    └── bundle.json               结构化知识包
```

## 给程序使用

- 从 `manifest.json` 逐级发现产品、版本与文件；成员签名、默认值、Token 取值等结构化信息从 `bundle.json` 读取，不要解析 Markdown 页面。
- 版本目录不可变，可以按「产品 + 版本 + 路径」长期缓存，并用 manifest 中的 `sha256` 校验。
- 格式与读取规则由 [AtomUI.Tools](https://github.com/AtomUI/AtomUI.Tools) 中的 AtomUI Agent 文档标准与消费契约定义。

## 内容如何产生

各生态项目发布版本时，由自己仓库中的 workflow 调用 AtomUI.Tools 提供的工具 `atomui-agent-docs` 生成文档，并推送到本仓库：

- 类型、成员、默认值、伪类、Semantic Part、Token 等事实在编译期从源码抽取；
- 使用场景、注意事项、规则与示例来自各产品仓库中按标准编写的叙述文档与可编译的示例工程。

## 镜像

| 镜像 | 地址 |
| --- | --- |
| GitHub（主仓） | https://github.com/AtomUI/AtomUI.AgentDocs |
| Gitee | https://gitee.com/AtomUI/AtomUI.AgentDocs （即将提供，内容与主仓一致） |

## 许可证

[LGPL-3.0](LICENSE)

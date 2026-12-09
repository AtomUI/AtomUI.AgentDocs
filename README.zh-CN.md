# AtomUI Agent Docs

[English](README.md)

AtomUI 生态的版本化参考文档库。AI 编码 Agent 可以查询 NuGet 包 ID、C# 和 AXAML 命名空间、公开 API 及 Semantic Part。开发工具可以通过 JSON 读取同一份参考数据。

[浏览全部产品](llms.txt) · [浏览 AtomUI 文档](AtomUI/llms.txt) · [查看库级清单](manifest.json)

## 给编码 Agent 使用

将纯文本索引地址交给 Agent，即可按产品浏览库内已收录的文档。[纯文本 `llms.txt`](https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/HEAD/llms.txt)

在产品清单中查找项目引用的 NuGet 包版本。缺少精确匹配时，选用同一 `major.minor` 系列中不高于目标版本的最高正式版，并注明请求版本和实际查阅的文档版本。两者都不可用时，查阅目标版本的源码。[AtomUI 版本列表](AtomUI/manifest.json)

如果项目使用 AtomUI 6.3.3，可以将下面的示例写入 `AGENTS.md` 或编辑器规则。

```text
修改 AtomUI 代码前，请先阅读 6.3.3 版本的索引。
https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/HEAD/AtomUI/6.3.3/llms.txt
打开本次任务涉及的控件页。编写 C# 或 AXAML 时，使用文档列出的包 ID、命名空间和公开成员。
```

### 按需阅读

| 任务 | AtomUI 6.3.3 示例 |
| --- | --- |
| 查询控件的引入方式、属性或事件 | [Button 参考](AtomUI/6.3.3/controls/button/index-en.md) |
| 查看控件的 Semantic Part 和模板部件 | [Button 语义参考](AtomUI/6.3.3/controls/button/semantic-en.md) |
| 快速浏览控件及公开 API | [精简参考](AtomUI/6.3.3/llms-small-en.txt) |
| 阅读全量参考 | [全量参考](AtomUI/6.3.3/llms-full-en.txt) |
| 比较多个控件的语义结构 | [语义参考](AtomUI/6.3.3/llms-semantic-en.md) |

各版本收录的语言、指南和参考页以版本级清单为准。

## 给程序使用

1. 从库级 `manifest.json` 的 `products[].packages` 将 NuGet 包 ID 映射到所属产品。[库级清单](manifest.json)
2. 沿产品的 `manifest` 路径打开产品级清单，从 `versions` 选择版本。调用方未指定版本时使用 `latest`。[AtomUI 产品清单](AtomUI/manifest.json)
3. 从版本级清单获取知识包和页面路径、语言及 SHA-256 校验值。通过 `bundle.json` 查询 API 和主题数据，将链接指向的 Markdown 或文本页面交给 Agent 阅读。[版本级清单](AtomUI/6.3.3/manifest.json) · [知识包](AtomUI/6.3.3/bundle.json)

清单中的路径以该清单所在目录为基准。读取前确认程序支持清单和知识包的 `schemaVersion`，并根据 `sha256` 校验缓存文件。

## 更新文档

索引、页面和知识包由 `atomui-agent-docs` 根据各产品的源码和工程配置生成。内容修正在对应产品仓库完成，再重新生成相关文档。反馈问题时，请附上包版本、涉及的类型或成员，以及对应页面地址。[AtomUI 源码仓库](https://github.com/AtomUI/AtomUI) · [NuGet 生成工具](https://www.nuget.org/packages/AtomUI.Tools.Agent.Docs)

AtomUI 6.3.3 快照使用生成器的 `--allow-dirty` 模式，来源为 AtomUI `release/6.0` 工作区，HEAD 为 `595222189`。

## 许可证

[GNU 宽通用公共许可证第 3 版](LICENSE)

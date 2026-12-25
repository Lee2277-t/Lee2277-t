# LeeConstantine

先有具体问题，再有代码。做的两类东西：**给 AI agent 用的插件**，和**给会计 / 审计日常用的离线小工具**。

全部本地运行，绝大多数不联网、不上传数据。许可证：自有仓库为 MIT；fork 与二创内容以各自仓库的 LICENSE 为准（`awesome-dsh-plugin` 为 CC0，`kurumi-ysm` 为 CC BY-NC-SA 4.0，`dsh-market` 与 `dsh-subagent-bridge` 保留上游版权）。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Lee2277-t/awesome-lee2277)
[![Offline first](https://img.shields.io/badge/offline--first-green)](https://github.com/Lee2277-t/awesome-lee2277)
[![Repos](https://img.shields.io/badge/repos-42-informational)](https://github.com/Lee2277-t?tab=repositories)

## 直接在线试（无需安装、数据不出浏览器）

| 工具 | 解决什么 | 在线试用 |
|---|---|---|
| PDF 分页工具 | PDF / Word / PPT 按页、章节、关键词拆分 | <https://lee2277-t.github.io/pdf-page-tools/> |
| 勾稽助手 | 科目余额表 → 报表项目，逐项对账 | <https://lee2277-t.github.io/gouji-reconciler/> |
| 底稿填充 | 序时账按客户汇总，填进底稿明细表 | <https://lee2277-t.github.io/workpaper-filler/> |
| 截止测试 | 按资产负债表日切分单据流水 | <https://lee2277-t.github.io/cutoff-tester/> |
| 抽凭助手 | 认表、抽样、生成抽凭表、回录评估 | <https://lee2277-t.github.io/vouching-sampler/> |
| 函证助手 | 往来余额表 → 函证控制表与询证函 | <https://lee2277-t.github.io/confirmation-letter/> |
| 对账核销 | 应收应付逐家核对净额 | <https://lee2277-t.github.io/audit-reconciliation-desk/> |

## 从这三个开始

| 想做什么 | 看这里 |
| --- | --- |
| 浏览全部工具（42 个公开自有仓库索引） | [awesome-lee2277](https://github.com/Lee2277-t/awesome-lee2277) · [审计工具包 v1.2](https://github.com/Lee2277-t/awesome-lee2277/releases/tag/v1.2-toolbox) |
| 一键生成 12 个全宿主 MCP 配置（6 种宿主） | [MCP 配置生成器](https://lee2277-t.github.io/awesome-lee2277/mcp-config.html) |
| 大文件按页 / 章节 / 关键词拆分（已发 v1.3.0） | [pdf-page-tools](https://github.com/Lee2277-t/pdf-page-tools/releases/latest) |
| 让 agent 按需检索本机技能库 | [skill-hub](https://github.com/Lee2277-t/skill-hub) |

## 几个常用的

- **审计与财务**：[底稿填充 v0.9.2](https://github.com/Lee2277-t/workpaper-filler/releases/latest)、[快速填写 v0.2.1](https://github.com/Lee2277-t/workpaper-quickfill/releases/latest)、[快速审核 v1.2.0](https://github.com/Lee2277-t/workpaper-verifier/releases/latest)、[抽凭](https://github.com/Lee2277-t/vouching-sampler)、[勾稽](https://github.com/Lee2277-t/gouji-reconciler)、[截止测试](https://github.com/Lee2277-t/cutoff-tester)、[函证](https://github.com/Lee2277-t/confirmation-letter)、[双边对账](https://github.com/Lee2277-t/audit-reconciliation-desk)、[银行对账单识别](https://github.com/Lee2277-t/bank-statement-extractor)、[银行询证函批量生成](https://github.com/Lee2277-t/bank-confirmation-tool)、[Word 模板批量生成](https://github.com/Lee2277-t/word-batch-generator)、[信贷字段复核](https://github.com/Lee2277-t/credit-doc-field-review)
- **全宿主 MCP 工具 / DSH 插件**：[ocr-light](https://github.com/Lee2277-t/dsh-ocr-light)（⭐2，MCP）、[repo-audit](https://github.com/Lee2277-t/repo-audit)（MCP / CLI）、[miniapp-audit](https://github.com/Lee2277-t/miniapp-audit)（MCP）、[aigc-label](https://github.com/Lee2277-t/aigc-label)（MCP / CLI / Action）、[project-tools](https://github.com/Lee2277-t/project-tools)（MCP）、[tool-gate](https://github.com/Lee2277-t/tool-gate)（MCP / JS）、[skill-index](https://github.com/Lee2277-t/skill-index)（MCP / JS）、[zip-verify v1.1.1](https://github.com/Lee2277-t/zip-verify/releases/latest)（MCP / JS）、[font-subset](https://github.com/Lee2277-t/font-subset)（MCP / JS）、[resolve](https://github.com/Lee2277-t/resolve)（MCP / JS）
- **技能 / 知识库 / Agent 协作**：[agent-handoff-relay](https://github.com/Lee2277-t/agent-handoff-relay)、[skill-library-health v1.1.0](https://github.com/Lee2277-t/skill-library-health/releases/latest)、[skill-value-eval](https://github.com/Lee2277-t/skill-value-eval)、[kb-doctor v1.2.0](https://github.com/Lee2277-t/kb-doctor/releases/latest)、[dsh-subagent-bridge](https://github.com/Lee2277-t/dsh-subagent-bridge)
- **文档、媒体与系统**：[document-translator](https://github.com/Lee2277-t/document-translator)、[material-indexer](https://github.com/Lee2277-t/material-indexer)、[jingyin-watermark-remover](https://github.com/Lee2277-t/jingyin-watermark-remover)、[win-cache-relocator](https://github.com/Lee2277-t/win-cache-relocator)、[github-publish-playbook](https://github.com/Lee2277-t/github-publish-playbook)

## 置顶项目（建议从这 6 个看）

`pdf-page-tools` · `aigc-label` · `pbip-forge` · `workpaper-filler` · `skill-hub` · `agent-skills`

## 说明

- 离线工具只做归并和提示，不替代专业判断（尤其审计类，不能替代审计程序或作为审计证据）。
- 技能库里的第三方技能保留各自许可，见 [THIRD_PARTY_NOTICES](https://github.com/Lee2277-t/skill-library/blob/main/THIRD_PARTY_NOTICES.md)。
- 仓库大多在 Windows 上开发和验证，跨平台支持以各仓库 README 为准。

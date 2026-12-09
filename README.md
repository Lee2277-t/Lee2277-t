# LeeConstantine

先有具体问题，再有代码。做的两类东西：**给 AI agent 用的插件**，和**给会计 / 审计日常用的离线小工具**。

全部本地运行，绝大多数不联网、不上传数据。许可证：自有仓库为 MIT；fork 与二创内容以各自仓库的 LICENSE 为准（`awesome-dsh-plugin` 为 CC0，`kurumi-ysm` 为 CC BY-NC-SA 4.0，`dsh-market` 与 `dsh-subagent-bridge` 保留上游版权）。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/Lee2277-t/awesome-lee2277)
[![Offline first](https://img.shields.io/badge/offline--first-green)](https://github.com/Lee2277-t/awesome-lee2277)
[![Repos](https://img.shields.io/badge/repos-39-informational)](https://github.com/Lee2277-t?tab=repositories)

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
| 浏览全部工具（39 个仓库的索引） | [awesome-lee2277](https://github.com/Lee2277-t/awesome-lee2277) |
| 大文件按页 / 章节 / 关键词拆分（已发 v1.3.0） | [pdf-page-tools](https://github.com/Lee2277-t/pdf-page-tools/releases/latest) |
| 让 agent 按需检索本机技能库 | [skill-hub](https://github.com/Lee2277-t/skill-hub) |

## 几个常用的

- **审计实习**：[底稿填充](https://github.com/Lee2277-t/workpaper-filler)、[抽凭](https://github.com/Lee2277-t/vouching-sampler)、[勾稽](https://github.com/Lee2277-t/gouji-reconciler)、[截止测试](https://github.com/Lee2277-t/cutoff-tester)、[函证](https://github.com/Lee2277-t/confirmation-letter) —— 双击 HTML 或解压 ZIP 即用
- **DSH 插件**：[skill-index](https://github.com/Lee2277-t/dsh-skill-index)、[repo-audit](https://github.com/Lee2277-t/dsh-repo-audit)、[miniapp-audit](https://github.com/Lee2277-t/dsh-miniapp-audit)、[zip-verify](https://github.com/Lee2277-t/dsh-zip-verify)、[AIGC 标识](https://github.com/Lee2277-t/dsh-aigc-label)
- **文档**：[document-translator](https://github.com/Lee2277-t/document-translator)、[material-indexer](https://github.com/Lee2277-t/material-indexer)

## 置顶项目（建议从这 6 个看）

`pdf-page-tools` · `dsh-aigc-label` · `pbip-forge` · `workpaper-filler` · `skill-hub` · `agent-skills`

## 说明

- 离线工具只做归并和提示，不替代专业判断（尤其审计类，不能替代审计程序或作为审计证据）。
- 技能库里的第三方技能保留各自许可，见 [THIRD_PARTY_NOTICES](https://github.com/Lee2277-t/skill-library/blob/main/THIRD_PARTY_NOTICES.md)。
- 仓库大多在 Windows 上开发和验证，跨平台支持以各仓库 README 为准。

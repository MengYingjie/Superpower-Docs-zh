# Superpower Skills 替换规范

## Why
用户希望在当前项目的基础上，保留原有的设计风格与界面结构（基于 HTML/CSS/JS 的极客/霓虹风格），但将文档的主题从 "OpenSpec" 替换为 "Superpower Skills"。这意味着需要对文案、概念、Logo 文本以及相应的页面段落进行系统性替换，以契合新的产品或概念。

## What Changes
- 全局替换页面标题、Logo 文本、Footer 文本及相关链接描述，将 "OpenSpec" 修改为 "Superpower Skills"。
- 更新 `index.html` 中的 Hero 区域文案，体现 "Superpower Skills" 的价值主张。
- 更新侧边栏（Sidebar）的导航目录，移除/修改 OpenSpec 特有的命令（如 `/opsx:*`），变更为 Superpower Skills 的相关能力分类或章节。
- 修改 `sections/` 目录下的所有动态加载内容文件（如 `getting-started.html`, `concepts.html`, `commands.html` 等），将原有的 OpenSpec 流程替换为 Superpower Skills 对应的内容。
- **BREAKING**：原有的 OpenSpec 概念（Proposal, Specs, Design, Tasks, Archive）和工作流命令将被彻底移除并替换，旧有链接如果被外部引用可能会失效。

## Impact
- Affected specs: 页面导航、内容动态加载机制（需要与新的文件/章节对齐）
- Affected code:
  - `index.html`
  - `script.js`（可能需要修改加载的 section 列表）
  - `sections/*.html`（所有内容片段）
  - 可能会更新部分 `assets/` 中的图片占位符或文本。

## MODIFIED Requirements
### Requirement: 核心文案替换
系统 SHALL 在保留原有深色霓虹 UI 风格的前提下，将页面内所有出现的 "OpenSpec" 品牌字样替换为 "Superpower Skills"，并相应调整相关的产品描述。

### Requirement: 导航与内容架构更新
系统 SHALL 呈现一套适配 "Superpower Skills" 的全新目录结构（例如：入门、核心能力、技能参考、进阶配置等），并确保侧边栏的锚点跳转和动态内容加载能正常工作。

## REMOVED Requirements
### Requirement: OpenSpec 工作流命令参考
**Reason**: 新文档主题不再涉及 `/opsx:*` 等特定的 CLI 或聊天命令。
**Migration**: 移除相关的章节和 HTML 片段，代之以 Superpower Skills 的使用说明。

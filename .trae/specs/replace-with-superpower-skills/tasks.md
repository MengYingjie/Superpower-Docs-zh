# Tasks

- [x] Task 1: 核心结构与全局文案替换: 在 `index.html` 中替换品牌名称与主文案
  - [x] SubTask 1.1: 替换页面 `<title>`, Logo 文本, Hero 区域的标题及描述，将 "OpenSpec" 改为 "Superpower Skills"
  - [x] SubTask 1.2: 替换 Footer 区域的文本及链接
  - [x] SubTask 1.3: 调整 Hero 区域的优势点（philosophy-item）和统计数据，以贴合 Superpower Skills 主题

- [x] Task 2: 导航与目录调整: 更新侧边栏及顶部导航
  - [x] SubTask 2.1: 调整顶部导航的链接，对应 Superpower Skills 的核心板块（例如：技能库、使用指南、进阶）
  - [x] SubTask 2.2: 重构侧边栏（`#sidebar`）内容，移除 OpenSpec 的专属概念与命令章节，重新规划目录结构
  - [x] SubTask 2.3: 更新动态加载区（`.dynamic-section`）的 `id`，以便与新的内容片段对应

- [x] Task 3: 动态内容片段替换: 修改 `sections/` 目录中的文件
  - [x] SubTask 3.1: 将原有的 OpenSpec HTML 片段（如 `getting-started.html`, `concepts.html` 等）重命名或替换为新的 Superpower Skills 内容片段
  - [x] SubTask 3.2: 填充新的技能描述、使用场景与配置说明，确保代码风格（深色主题、发光特效等）一致
  - [x] SubTask 3.3: 如果有遗留的演示终端区域（`demo-terminal`），将其内容替换为 Superpower Skills 的示例对话

- [x] Task 4: 脚本逻辑同步: 更新 `script.js` 以支持新的结构
  - [x] SubTask 4.1: 修改 `script.js` 中 `sections` 的加载数组，以匹配 Task 3 中定义的片段名称
  - [x] SubTask 4.2: 确保滚动监听与新侧边栏目录完美联动

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 3]

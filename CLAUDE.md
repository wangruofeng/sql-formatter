# sql-formatter — 项目约定

纯前端、单文件的 SQL 格式化与美化工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有解析与渲染在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。
- 输出区语法着色**禁止**使用 `innerHTML` 拼接用户 SQL，必须用 `createElement` / `DocumentFragment` 安全渲染。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本）。
- `favicon.svg` — 站点图标。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。
- `CLAUDE.md` — 本文件，记录项目约定。

## UI 约定

- **按钮文案保持极简**：每个按钮都带 SVG 图标，图标已承担表意，文字尽量短（如「示例」「复制结果」「下载」「清空」）。
- 工具栏按钮（示例 / 复制结果 / 下载 .sql / 清空）+ 分段控件（格式化/压缩、大写/小写/保持、逗号换行 开/关、方言）。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/sql-formatter`，新标签页打开）、深浅色主题切换。
- 主题 localStorage key 为 `sql-theme`。

## 格式化约定

- 基于手写 tokenizer + 规则排版，**不是完整 parser**，复杂嵌套可能不完美。
- 字符串字面量与注释被标记为受保护 token，不参与关键字匹配与大小写转换。
- 关键字大小写仅影响 `KEYWORD` 类型 token，标识符保持原样。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/sql-formatter/

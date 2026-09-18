# SQL 格式化与美化工具

一个纯前端的单文件 SQL 格式化工具，双击 `index.html` 即可使用，无需安装、无需后端、无任何外部依赖。

## 功能特性

- 📝 **左右分栏实时预览**：左侧输入 SQL，右侧即时显示格式化结果（防抖 300ms）。
- 🎨 **语法着色**：关键字、字符串、数字、注释、标识符、运算符、标点七类配色，使用 `createElement` 安全渲染，避免 `innerHTML` 注入风险。
- 🔤 **关键字大小写切换**：大写 / 小写 / 保持原样，标识符不受影响。
- 📐 **规则排版**：
  - 主关键字（SELECT / FROM / WHERE / GROUP BY / ORDER BY / JOIN / UNION 等）换行并顶格；
  - WHERE / ON 后的 AND / OR 缩进 +4；
  - 括号子查询开括号后换行缩进 +4，闭括号回退；
  - SELECT 列表逗号后可选换行缩进。
- 🗜️ **压缩模式**：去除多余空白，将每条语句合并为单行。
- 🌐 **多方言支持**：通用 / MySQL / PostgreSQL（影响关键字集合与标识符引号提示）。
- 🛡️ **字符串与注释保护**：`'...'`、`"..."`、`\`...\``、`--`、`/* */` 内部内容不参与关键字匹配。
- 📋 **工具栏**：示例、复制结果、下载 `.sql`、清空。
- 📊 **实时统计**：输入 / 输出的行数与字符数。
- 🌗 **深浅色主题**：localStorage 记忆主题偏好。

## 使用方式

直接用浏览器打开 `index.html` 即可：

```bash
open index.html        # macOS
# 或拖入浏览器
```

点击「示例」可快速体验一条含子查询、JOIN、注释的复杂 SQL。

## 技术说明

- 单一 HTML 文件，原生 HTML / CSS / JavaScript，零依赖、零构建步骤。
- 所有解析与渲染均在浏览器本地完成，不上传任何数据。
- 格式化基于手写 tokenizer 与规则排版，**不是完整 SQL parser**。它能很好地处理常见 SELECT / INSERT / UPDATE / DELETE / CREATE TABLE 结构，但复杂嵌套、数据库专属语法或边界情况可能排版不完美，遇到时可手动微调。

## 在线访问

已通过 GitHub Pages 部署，可直接访问：

🔗 **https://blog.wangruofeng007.com/sql-formatter/**

源码仓库：https://github.com/wangruofeng/sql-formatter

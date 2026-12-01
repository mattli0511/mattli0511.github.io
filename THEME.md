---
# 仅作文档使用，不参与站点构建（避免生成 /THEME.html）
published: false
title: Material You 主题说明
---

# Material You 主题说明

本博客已切换到 **Material You（Material Design 3）** 风格，以蓝色 `#0B57D0` 为主色调，
支持浅色 / 深色 / 跟随系统三种模式，并提供新增的 **“AI 生成”文章布局**。

---

## 1. 目录结构

```
_layouts/
  material.html     # M3 基础布局：应用栏、导航、侧边栏、页脚、脚本（核心）
  minimal.html      # 兼容层：layout: minimal 的旧页面转发到 material，无需改动
  default.html      # 普通页面布局（index / about / subscribe-rss）：正文卡片 + 排版
  post.html         # 普通文章布局
  ai.html           # 新增：“AI 生成”文章布局
_includes/
  post-header.html  # 文章标题 / 日期 / 作者 / 阅读时长 / 标签
  post-card.html    # 列表页的文章卡片
  ai-token-cost.html# 正文底部的词元（token）消耗统计
assets/css/
  material.css      # M3 设计令牌与全部组件样式（可在此调整配色）
  style.css         # 留给你自己的覆盖样式（最后加载）
```

## 2. 布局一览

| 布局 | 用途 | 说明 |
|:--|:--|:--|
| `material` | 全站基础布局 | 一般不需要直接使用 |
| `minimal` | 旧页面的兼容入口 | 与以前写法一致，自动获得新外观 |
| `default` | 普通页面 | Markdown 正文自动套用 `.m3-prose` 排版 |
| `post` | 普通文章 | 标题、日期、作者、阅读时长、标签 |
| `ai` | **AI 生成的文章** | 在 `post` 的全部能力上增加 AI 徽章与词元统计 |

## 3. 使用“AI 生成”布局

把文章的 front matter 改成：

```yaml
---
layout: ai
title: "我的一篇 AI 文章"
date: 2026-12-01 20:00:00 +0800
tokens: 12800          # 必填：本次生成消耗的词元总数
ai_model: DeepSeek-V3.2 # 可选：模型名，显示为芯片徽章
token_note: 含 3 轮修改  # 可选：补充说明，显示在统计行下方
---
```

正文底部会自动出现：

> 本文章及其步骤（如有）共花费 **12800** 个词元（token）

* 数值也可以写成 `token` / `ai_tokens` / `token_count`，四者任选其一。
* 未填写时会显示“未知”，不会破坏版式。
* 也可以在任意文件中手动插入：`{% include ai-token-cost.html tokens=12345 %}`。
* 想做更细的统计（例如分步骤计数），把总数填进 `tokens` 即可——文案里的“步骤（如有）”
  已经涵盖这种情况。

示例文章见 `_drafts/ai-layout-example.md`（草稿，默认不发布）。
本地预览草稿：

```bash
bundle exec jekyll serve --drafts
```

## 4. 配色与字体

所有颜色都集中在 `assets/css/material.css` 顶部的设计令牌里：

```css
:root {
  --md-primary: #0b57d0;            /* 主色 */
  --md-primary-container: #d3e3fd;  /* 主色容器（芯片、图标底） */
  --md-surface: #f8faff;            /* 页面底色 */
  --md-surface-container-low: #f2f4fa; /* 卡片底色 */
  ...
}
```

* 想换主色调：替换 `--md-primary`、`--md-primary-container`、`--md-tertiary` 等少数几个
  令牌即可，组件会自动跟着变。
* 深色模式令牌在 `:root[data-theme="dark"]` 与 `@media (prefers-color-scheme: dark)`
  两处，保持两处一致即可。
* 字体使用系统字体栈（Roboto → Noto Sans SC → 苹方 / 微软雅黑），不依赖 Google Fonts，
  国内访问不会因字体请求而阻塞渲染。

## 5. 右上角明暗切换

* 点击月亮 / 太阳图标：在浅色与深色之间切换，并记录到 `localStorage`。
* `Shift + 点击`：恢复“跟随系统”。
* 首次访问、没有记录时，默认跟随系统。

## 6. 保留下来的原有功能

* 顶部导航与移动端汉堡菜单（点击外部 / 按 `Esc` / 选中链接都会关闭）
* 页内锚点平滑滚动，并排除脚注链接（`footnote` / `reversefootnote`）
* 关于博客卡片、社交链接（GitHub / 哔哩哔哩 / VK）、RSS
* 侧边栏“最近更新”列表（不足 4 篇时也不会报错）
* 页脚版权（自动更新年份）、RSS 图标
* 文章标题渐变、日期、标签；列表页按 `categories: note / article` 过滤
* 标签页 `tags/GitHub Pages.html`
* 脚注样式、表格样式、代码块、`dl` 定义列表、404 页面
* SEO 标签（`jekyll-seo-tag`）、RSS（`jekyll-feed`）、AsciiDoc 插件
* 分页结构（`.pagination` / `.pager`）——启用 `paginate` 后即可使用

顺带的小改进：

* 文章增加“作者 / 约 X 分钟”元信息与阅读进度条；
* 代码块右上角增加“复制”按钮；
* 右下角回到顶部按钮；
* 表格在窄屏上可以横向滚动，不再撑破卡片；
* 深色模式、焦点可见性、`prefers-reduced-motion` 与打印样式。

## 7. 旧页面兼容

原模板基于 Tailwind，历史页面里可能写着 `glassmorphism`、`text-gray-600`、`grid`、
`p-6` 之类的类名。`material.css` 第 17 节保留了这些类的兼容映射：
它们仍能正常显示，只是样式换成了 M3 的色调与圆角。

新写页面建议使用语义化的 `m3-*` 类（`m3-card`、`m3-chip`、`m3-btn`、`m3-post-card` 等）。

## 8. 本地预览

```bash
bundle exec jekyll serve          # 正式内容
bundle exec jekyll serve --drafts # 含草稿（可看到 AI 布局示例）
```

> 构建时若出现 `_layouts/webfonts/*.woff2: invalid byte sequence` 之类的警告，
> 是仓库里 `_layouts/default_files/`、`_layouts/webfonts/` 两份多余的资源副本导致的，
> 与主题无关，删掉这两个目录即可消除。

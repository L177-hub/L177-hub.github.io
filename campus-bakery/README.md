# Campus Crumb — 校园面包售卖网站（L177 作业）

纯 HTML + CSS，无 JavaScript、无框架、无外部库。整站 5 个页面 + 1 个样式文件 + 5 张图片。

## 文件结构

```
index.html     首页：介绍、四个卖点、今日出炉表格、位置
menu.html      菜单与价格：3 张价格表、过敏原清单、存放建议
order.html     预订与自提：四步下单、自提点时间表、付款与取消
about.html     关于我们：故事、烘烤流程、AI 使用说明、技术说明
search.html    搜索页：关键词索引 + 全站页面表（导航栏 Search 入口）
style.css      全站唯一样式表（颜色、字体、表格、按钮、响应式全在这里）
assets/        5 张图片（hero / assorted / pickup / baker / rye）
```

## 上传到 GitHub Pages（3 分钟）

1. 新建仓库，名字必须是 `你的用户名.github.io`，例如 `l177-hub.github.io`（公开 Public）。
2. 把这个文件夹里的**所有内容**（不是文件夹本身）传到仓库根目录：
   `index.html`、`menu.html`、`order.html`、`about.html`、`search.html`、`style.css`、`assets/`
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://你的用户名.github.io/`。

用命令行也可以：

```bash
git init
git add .
git commit -m "Campus Crumb bakery website"
git branch -M main
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```

## 提交到 Moodle 的两个链接

- 代码仓库：`https://github.com/l177-hub/l177-hub.github.io`
- 已发布页面：`https://l177-hub.github.io/`

（把 `l177-hub` 换成你自己的用户名；两个链接都要贴，别只贴一个。）

## 评分点对照

| 评分项 | 本站对应 |
| --- | --- |
| 两个链接正确 | 仓库根目录有 `index.html`，用户名 `.github.io` 仓库 → 站点根路径可直接打开 |
| 标题和元描述有关键信息 | 5 个页面各有独立 `<title>` 和 `<meta name="description">`，写明面包、价格、自提、时间 |
| 单独的 style.css | 只有一个 `style.css`，没有任何 `style="…"` 或 `<style>` 块 |
| 表格 + 列表 + CSS 按钮 | 6 张带 `<caption>` 的表格、`ul`/`ol` 列表、`.button` 胶囊按钮（含 hover/active） |
| 每页有内容 + 说明 AI | 每页都有正文；`about.html#ai` 有完整 AI 使用说明，页脚每页都有提示 |
| 每页都有图片 | 首页 hero、菜单拼盘、自提点、揉面、黑麦面包，全部带 `alt` |
| 导航可用 | 顶部导航 5 项，含 `aria-current`；页脚有二级导航；搜索页可跳到各段落 |
| 效果支持可及性 | 跳转链接、键盘焦点框、`prefers-reduced-motion` 关闭动画、表格表头单元格 |
| 响应式 | 980px / 720px 两档断点，手机端表格自动收窄，按钮全宽 |
| 验证过、易用 | 标签闭合已校验、无横向溢出、链接全部指向存在的文件 |

## 注意

- 改文件名或挪动 `assets/` 会导致图片裂开（路径是相对路径）。
- 交作业如果要求只交 HTML/CSS，这个文件夹就是全部内容，不要再加脚本。
- 图片是 AI 生成的示意图，`about.html` 里已经如实说明，符合「用 AI 要提及」的要求。

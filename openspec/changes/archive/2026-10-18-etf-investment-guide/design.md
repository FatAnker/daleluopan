## Context

大乐罗盘前端是单文件 SPA（`public/index.html`，约 9900 行，HTML+CSS+JS 全内联，零构建）。标签页由 `NAV_TABS` 单一注册表驱动，桌面顶部导航、移动端底部主导航（`NAV_MOBILE_MAIN`，固定 5 个 + 更多）与"更多"面板共用这份数据。站点无 CSP / `X-Frame-Options` 限制，`public/` 由 `express.static` 直接托管。

待接入的《ETF 投资指南 · 从认知到执行》是一份 1216 行的独立文档，结构为：内联 `<style>`（约 227 行，自带深色配色与 CSS 变量）、`<body>`（约 950 行，23 个带锚点的 `<section>`：`c0`–`c22` 与附录 `ap`）、末尾 `<script>`（进度条、目录高亮 IntersectionObserver、移动端菜单）。文档完全自包含，无任何外链、图片或外部脚本。

它的布局依赖三个"整页"假设：`#nav` 侧边目录 `position:fixed` 宽 290px、`#bar` 顶部进度条 `position:fixed`、`main{margin-left:290px}`。

## Goals / Non-Goals

**Goals:**
- 在站内新增一个"ETF 投资指南"标签页，可直接浏览完整文档（含目录导航、阅读进度、章节锚点）。
- 文档内容零改动落地，后续更新文档不需要改 SPA 代码。
- 桌面与移动端入口由 `NAV_TABS` 单一数据源驱动，不破坏既有导航布局约束。
- 不增加首屏加载负担。

**Non-Goals:**
- 不改写文档的配色、版式或内容（不把它"SPA 主题化"）。
- 不做内容检索、目录外置、阅读进度持久化。
- 不加权限控制（访客即可阅读）。
- 不动后端 API、数据库与采集进程。

## Decisions

### 决策 1：用 iframe 承载文档，而不是把内容内联进 `index.html`

**选择**：新增 `public/etf-guide.html` 原样保存文档，标签页内放 `<iframe src="/etf-guide.html">`。

**理由**：
- 文档的三个"整页"依赖（`#nav`/`#bar` 的 `position:fixed`、`main{margin-left:290px}`）在 iframe 内会相对 iframe 自身视口解析，行为与设计完全一致；若内联进 SPA，这些 `fixed` 元素会相对浏览器视口定位，直接盖住站点头部。
- 内联需要为约 227 行 CSS 做选择器命名空间隔离（`#nav`、`#bar`、`#menu`、`main`、`.card`、`.kpi` 等均与 SPA 既有语义重叠），并改写 `fixed` 定位与 `margin-left`，回归风险高；同时会让 `index.html` 再增约 950 行。
- iframe 让文档可独立替换：更新内容只需覆盖 `public/etf-guide.html`，SPA 零改动。

**已评估的替代方案**：
- *内联 + CSS 前缀隔离*：保真度差、回归风险高、文件膨胀，否决。
- *独立页面 + 顶部导航链接跳走*：跳出 SPA，失去统一导航与登录态，否决。
- *抽取内容为 Markdown 由后端渲染*：需要新增渲染依赖与解析逻辑，且会丢失原文档的设计与交互，否决。

### 决策 2：文件命名为 ASCII 的 `etf-guide.html`

源文件名是中文（`ETF投资指南.html`）。改为 ASCII 名，避免静态资源 URL 编码、`tar` 打包/解压、以及未来接入 CDN 或反向代理时的转义差异。与项目既有资源命名习惯一致（`qrcode-wechat.jpg`、`favicon-180.png`）。

### 决策 3：iframe 首次激活才加载

`iframe` 初始不带 `src`，用户首次切到该标签时再赋值。避免 68KB 文档与一次文档渲染进入首屏关键路径，也避免它对 `loadData` 等数据请求造成带宽竞争。用模块级标志位保证只加载一次，重复切回不再重载（保留用户的阅读位置）。

### 决策 4：高度用视口单位 + JS 兜底

iframe 需要显式高度（文档自身滚动）。采用 `height: calc(100vh - <站点头部偏移>)`，并对不支持 `dvh` 的浏览器用 JS 在 `resize` 时按 `window.innerHeight` 重算，规避移动端浏览器地址栏导致的 `100vh` 抖动。

### 决策 5：文档保持自身的深色设计，不随站点主题切换

文档自带完整配色（`:root` 定义 `--bg:#0c0a0d` 等），是一份有明确美术方向的"电子书"。iframe 内它保持原样，站点深浅主题切换不影响它。这是**有意接受**的取舍：把它改成随主题切换需要重写全文的硬编码颜色，收益低且会破坏设计。

### 决策 6：入口位置 —— 桌面放在"严选 ETF"之后，移动端进"更多"面板

桌面侧与 ETF 主题聚合；移动端底部主导航受 `mobile-layout` 规范约束（一行 5 个主标签 + 更多，不换行不溢出），因此新入口只进"更多"面板，不进 `NAV_MOBILE_MAIN`。

## Risks / Trade-offs

- **[移动端双层滚动 / 100vh 抖动]** → iframe 高度用 `dvh` 优先、`vh` 兜底，并在 `resize` 时按 `window.innerHeight` 重算；iframe 内部滚动，父页面在该标签下不再出现第二条滚动条。
- **[文档为纯深色，浅色主题下反差明显]** → 已知取舍（决策 5）；在标签页说明区注明"指南为独立排版文档"。
- **[iframe 加载失败（文件缺失/部署遗漏）]** → 监听 `iframe.onload`/`onerror` 与超时，失败时在占位区显示提示与"在新窗口打开"链接，而不是留白。
- **[打包遗漏新静态文件]** → `scripts/package-deploy.sh` 打包整个 `public/`，理论上自动包含；仍需在发布前验证包内存在 `public/etf-guide.html`。
- **[文档内锚点在 iframe 内跳转]** → 锚点跳转发生在 iframe 内部，不影响父页面 URL 与 SPA 路由（SPA fallback 只处理非 `/api` 路径，`/etf-guide.html` 由 `express.static` 命中，不会被 fallback 吞掉）。

## Migration Plan

1. 将源文件复制为 `public/etf-guide.html`（内容不改）。
2. 在 `index.html` 的 `NAV_TABS` 中 `etf` 之后插入 `{ tab: 'etf-guide', label: 'ETF 投资指南', short: 'ETF指南', icon: '📚' }`。
3. 新增 `#tab-etf-guide` 容器（说明区 + iframe 占位），接入标签切换的首次懒加载。
4. 本地 `npm start` 冒烟：桌面点击入口可见文档、目录与进度条可用；移动端"更多"面板出现入口；未登录访客可见。
5. 打包发布，验证包内含 `public/etf-guide.html`，部署后线上复验。

**回滚**：移除 `NAV_TABS` 中的该条目与 `#tab-etf-guide` 容器即可回到现状；`public/etf-guide.html` 留着不影响任何既有功能。纯前端新增，无需数据迁移。

## Open Questions

- 是否需要"在新窗口打开"常驻入口（便于打印/阅读长文）？当前方案仅在 iframe 加载失败时给出该链接；若需要常驻，实现成本极低。
- 后续若指南更新，是覆盖 `public/etf-guide.html`，还是要支持多版本并列？当前按"单版本覆盖"设计。

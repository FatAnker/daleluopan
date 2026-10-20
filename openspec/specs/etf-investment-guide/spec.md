# etf-investment-guide Specification

## Purpose
TBD - created by archiving change etf-investment-guide. Update Purpose after archive.
## Requirements
### Requirement: 站内提供 ETF 投资指南标签页

系统 SHALL 提供名为"ETF 投资指南"的标签页（`data-tab="etf-guide"`），访客与登录用户均可访问，用于浏览《ETF 投资指南 · 从认知到执行》完整文档（7 篇 22 章 + 附录）。文档内容 MUST 原样呈现，包含其自带的侧边章节目录、阅读进度条与章节锚点跳转。

#### Scenario: 打开 ETF 投资指南标签页
- **WHEN** 用户点击"ETF 投资指南"导航标签
- **THEN** 页面展示完整指南文档，可浏览全部 23 个章节（含附录）

#### Scenario: 访客访问指南
- **WHEN** 未登录访客点击"ETF 投资指南"标签
- **THEN** 文档正常展示，不出现登录提示或权限拦截

#### Scenario: 文档目录与进度可用
- **WHEN** 用户在指南内滚动阅读
- **THEN** 侧边目录随当前章节高亮，顶部阅读进度条随滚动位置更新

### Requirement: 指南文档由独立的自包含静态文件承载

指南文档 SHALL 存放为 `public/etf-guide.html`（ASCII 文件名），随 `express.static` 直接对外提供；该文件 MUST 完全自包含（无外部脚本、样式、图片与网络请求）。`/etf-guide.html` MUST 由静态资源路由命中，MUST NOT 被 SPA fallback 拦截返回 `index.html`。

#### Scenario: 直接访问文档地址
- **WHEN** 浏览器请求 `/etf-guide.html`
- **THEN** 返回指南文档 HTML 本身，而非站点首页

#### Scenario: 文档离线自包含
- **WHEN** 在断网条件下（除本站外无外部请求）打开指南
- **THEN** 文档样式与交互全部正常，无内容缺失

### Requirement: 标签页首次激活时才加载文档

`etf-guide` 标签页内的文档容器 MUST 在页面初始加载时不发起文档请求，仅在该标签首次被激活时才加载；已加载后再次切回 MUST NOT 重新加载（保留用户阅读位置）。

#### Scenario: 首屏不加载文档
- **WHEN** 用户打开站点停留在默认标签（指数行情）
- **THEN** 不存在对 `/etf-guide.html` 的请求

#### Scenario: 首次切换到指南
- **WHEN** 用户首次点击"ETF 投资指南"标签
- **THEN** 发起一次 `/etf-guide.html` 请求并渲染文档

#### Scenario: 切走再切回
- **WHEN** 用户从指南切到其他标签后再切回
- **THEN** 不再重复请求文档，阅读位置保持在离开时的位置

### Requirement: 文档加载失败时给出可见提示

当文档加载失败（文件缺失、网络错误或超时）时，标签页 MUST 显示明确的错误提示与"在新窗口打开"入口，MUST NOT 留下无解释的空白区域。

#### Scenario: 文档加载失败
- **WHEN** `/etf-guide.html` 请求失败或超时
- **THEN** 标签页显示加载失败提示，并提供在新窗口打开文档的链接

### Requirement: 文档区高度适配视口且完整可见

文档容器 SHALL 按视口高度设置（CSS 用 `dvh` 优先、`vh` 兜底，JS 在加载与 `resize` 时按 `window.innerHeight` 精算覆写），使整块文档区落在首屏可视范围内——用户无需滚动父页面即可看到文档区全貌，阅读时只滚动文档内部。站点公共的底部免责声明与 footer 造成的父页面滚动与其余标签页一致，不计入本要求。

#### Scenario: 桌面端阅读
- **WHEN** 用户在桌面端（视口高 ≥ 900px）打开指南
- **THEN** 文档区自容器顶部铺至视口底部，整块完整可见；阅读长文时仅文档内部滚动

#### Scenario: 移动端地址栏伸缩
- **WHEN** 移动端用户滚动导致浏览器地址栏收起/展开
- **THEN** 文档容器高度随 `window.innerHeight` 重算，底部不被地址栏或底部固定导航遮挡

### Requirement: 标签页沿用统一页面骨架且不重复导航标题

`etf-guide` 标签页 SHALL 沿用站点统一的页面骨架（内容起始说明区 + 内容区），页面内 MUST NOT 出现与导航标签同名的大标题。

#### Scenario: 查看指南标签页骨架
- **WHEN** 用户打开"ETF 投资指南"标签页
- **THEN** 页面仅有简短说明区与文档内容区，不重复显示"ETF 投资指南"大标题


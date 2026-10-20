## 1. 落地指南文档静态文件

- [x] 1.1 将 `/Users/daleshi/Downloads/ETF投资指南.html` 复制为 `public/etf-guide.html`，内容零改动
- [x] 1.2 校验文件自包含：无外链、无外部图片/脚本，中文编码正确（UTF-8）
- [x] 1.3 本地启动后直接访问 `/etf-guide.html`，确认静态路由命中、未被 SPA fallback 吞掉

## 2. 前端标签页与导航接入

- [x] 2.1 在 `NAV_TABS` 注册表 `etf` 之后插入 `{ tab: 'etf-guide', label: 'ETF 投资指南', short: 'ETF指南', icon: '📚' }`，不加入 `NAV_MOBILE_MAIN`
- [x] 2.2 新增 `#tab-etf-guide` 容器：说明区（不重复导航标题）+ iframe 占位
- [x] 2.3 补充 iframe 容器 CSS：`dvh` 优先 / `vh` 兜底、最小高度、无边框、圆角
- [x] 2.4 实现首次激活懒加载：切到该标签时才给 iframe 赋 `src`，模块级标志位保证只加载一次

## 3. 健壮性与适配

- [x] 3.1 iframe 加载失败/超时时显示提示与"在新窗口打开"链接，不留白
- [x] 3.2 窗口 `resize` 时按 `window.innerHeight` 重算 iframe 高度，规避移动端地址栏抖动
- [x] 3.3 确认文档区完整落在首屏可视范围内，移动端不被底部导航遮挡

## 4. 验证与发布

- [x] 4.1 桌面端冒烟：点击入口可见文档，侧边目录高亮与顶部进度条正常
- [x] 4.2 移动端冒烟：宽度 ≤ 768px 时"更多"面板出现入口，点击可正常阅读
- [x] 4.3 确认未登录访客可见该标签
- [x] 4.4 前端脚本语法校验（`new Function` 提取 `<script>` 校验）+ `openspec validate --change etf-investment-guide`
- [x] 4.5 `npm run package:deploy` 打包，确认包内含 `public/etf-guide.html`
- [x] 4.6 部署到线上并复验（桌面 + 移动端）

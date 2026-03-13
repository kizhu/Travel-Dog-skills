# 页面结构 — 各板块规范

每篇旅行攻略按以下板块顺序排列。每个板块使用 `min-height: 100vh` + flex 居中布局（行程板块除外，自然滚动）。

## 1. 首屏（Hero Section）

- 全屏高度
- 背景: Unsplash 目的地照片 + 深色渐变遮罩
- 内容: 目的地名称（大号展示字体）、出行日期、标语/副标题
- CSS 环境粒子飘浮（主题相关: 花瓣、雪花、落叶等）
- 粒子容器 `position: fixed` 覆盖全视口, `pointer-events: none`, `z-index: 9999`
- 图片来源链接: absolute 定位, 右下角, 小字

## 2. 预报/最佳时间板块（forecast-banner）

- 全屏, 照片背景 + 遮罩
- 卡片展示最佳出行时间段（如花期预报、天气窗口）
- 卡片单行排列 (`flex-wrap: nowrap`)，放大展示
- 每张卡片: 日期范围、状态/描述、视觉指示器
- 季节性旅行（赏樱、赏枫）: 展示花期/变色预报
- 全年目的地: 展示最佳月份 + 天气概览

## 3. 互动地图板块

- 用 `.map-section-wrapper` div 包裹，带淡背景图
- 地图容器限制最大宽度（~1100px 居中）
- 景点标记为彩色圆点，悬停显示提示
- 地图下方景点列表: 卡片含名称、描述、标签、贴士
- 地图可以是嵌入式 iframe（Google Maps/Kakao）或样式化的网格展示
- 如无有意义的地图数据，替换为"必去景点"网格

## 4. 行程规划板块（可超出视口高度）

- 顶部可选照片横幅
- 时间轴布局: 逐日行程
- 每天: 上午/下午/晚上时段
- 每个时段: 活动名称、地点、时长、费用估算、简短贴士
- 视觉时间轴连接线（竖线 + 圆点）
- 这是唯一允许超出一屏滚动的板块

## 5. 实用贴士板块

- 全屏, 照片背景 + 遮罩
- 实用旅行贴士按类别组织
- 类别: 交通、货币、语言、网络、安全、礼仪
- 每条贴士: 图标（SVG，不用 emoji）+ 标题 + 简要描述
- 网格布局, 2-3 列

## 6. 出行准备板块

- 可选照片横幅
- 清单式布局
- 类别: 证件、行李、必装 App、预订清单
- 每项: 勾选样式指示器 + 项目名 + 备注
- 可包含费用汇总表

## 各板块通用规则

- `min-height: 100vh; display: flex; align-items: center; justify-content: center;`
- 照片背景使用 `background-size: cover; background-position: center;`
- 遮罩通过 `::before` 伪元素 + 主题渐变实现
- 内容容器最大宽度 ~1200px，充足内边距
- 板块过渡: 自然流动（无 scroll-snap）
- 所有图片来源: `position: absolute; bottom: 12px; right: 16px; font-size: 11px;`
- 图片来源链接使用 `> *:not(.photo-credit)` 选择器避免 flex 干扰

## Unsplash 图片集成

- 使用 Unsplash 源 URL: `https://images.unsplash.com/photo-{id}?w={width}&h={height}&fit=crop&q=80&auto=format`
- 搜索匹配主题关键词 + 目的地的照片
- 每个主要板块都应有背景照片
- 始终附带摄影师来源链接
- 不要使用 `background-attachment: fixed`（会导致板块间视觉穿透）

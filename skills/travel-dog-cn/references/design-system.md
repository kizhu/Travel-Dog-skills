# 设计系统 — CSS 规则与视觉标准

## 一屏一板块布局
```css
.section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}
```
- 例外: 行程板块使用 `min-height: auto`，自然流动
- 每个板块是一个自包含的视觉单元

## 字体

### 中文版（固定，无需变化）
```css
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700;900&family=Noto+Sans+SC:wght@300;400;500;700&display=swap');

--font-display: 'Noto Serif SC', serif;    /* 标题、首屏文字 */
--font-body: 'Noto Sans SC', sans-serif;   /* 正文、卡片、贴士 */
```

### 字号层级
```
首屏标题:    3.5-4rem (mobile: 2.2rem)
板块标题:    2-2.5rem (mobile: 1.5rem)
卡片标题:    1.1-1.3rem
正文:        0.95-1rem
图片来源:    0.75rem
```

## 照片背景 + 遮罩
```css
.photo-section {
  position: relative;
  background: url('unsplash-url') center/cover no-repeat;
  /* 绝对不要用 background-attachment: fixed — 会导致穿透 */
}

.photo-section::before {
  content: '';
  position: absolute;
  inset: 0;
  /* 使用 theme-engine.md 中的主题遮罩渐变 */
  z-index: 1;
}

.photo-section .content {
  position: relative;
  z-index: 2;
}
```

## 图片来源
```css
.photo-credit {
  position: absolute;
  bottom: 12px;
  right: 16px;
  font-size: 11px;
  opacity: 0.6;
  z-index: 3;
}
.photo-credit a { color: inherit; text-decoration: underline; }

/* 关键: 防止 flex 父元素重新定位 credit */
.parent-flex > *:not(.photo-credit) {
  /* flex 规则写这里 */
}
```

## CSS 环境粒子
- 容器: `position: fixed; inset: 0; pointer-events: none; z-index: 9999; overflow: hidden;`
- 页面加载时通过 JavaScript 生成粒子
- 每个粒子随机化: 大小、位置、动画时长、延迟、透明度
- 粒子形状用纯 CSS (border-radius 技巧), 绝对不用 emoji
- 粒子数量: 花瓣/落叶 15-25个, 雪花 30-50个, 都市/极光 8-10个
- 颜色来自主题的 JS 颜色数组

## 卡片与容器
```css
.card {
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(12px);
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
}
/* 深色主题变体 */
.dark .card {
  background: rgba(255,255,255,0.08);
  border: 1px solid rgba(255,255,255,0.12);
}
```

## 颜色使用
- 所有颜色通过 CSS 自定义属性，来自 theme-engine.md
- `--primary`: 主强调色、粒子基色、高亮
- `--primary-deep`: 悬停状态、标题、强调
- `--primary-light`: 卡片背景、淡填充
- `--accent`: 副强调色、特殊标注
- `--bg`: 页面背景
- `--text-dark`: 标题、主文字
- `--text-mid`: 副文字、描述
- `--night`: 深色板块背景

## 响应式断点
```css
@media (max-width: 768px) {
  .section { min-height: auto; padding: 60px 20px; }
  /* 卡片竖排 */
  /* 缩小字号 */
  /* 减少粒子数量提升性能 */
}
```

## SVG 图标（禁止 Emoji）
- 所有图标必须是内联 SVG 或 CSS 绘制
- 常用旅行图标: 飞机、地图钉、时钟、钱包、WiFi、盾牌、餐具、火车
- 样式: `width: 20px; height: 20px; stroke: currentColor; fill: none; stroke-width: 1.5;`
- 图标颜色匹配主题的 --primary 或 --text-mid

## 动画原则
- 页面加载: 交错渐入 + translateY (20px -> 0)
- 卡片: `animation-delay` 每个递增 0.1s 产生瀑布效果
- 悬停: 微缩放 scale(1.02) + 阴影增加, 0.3s ease
- 环境粒子: 持续、微妙、不干扰阅读
- 无滚动触发动画（保持简洁）

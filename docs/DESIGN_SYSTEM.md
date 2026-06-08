# Design System

## 视觉风格

每天五分钟亲子英语的视觉风格应温暖、干净、亲子、低焦虑。界面要像一份家长可以轻松打开的陪伴小卡片，而不是课程平台、考试工具或游戏化闯关产品。

核心方向：

- 奶油白背景。
- 温暖橙主色。
- 薄荷绿辅助色。
- 柔和黄色强调色。
- 深咖黑文字色。
- 卡片式布局。
- 圆角按钮。
- 大字号。
- 低信息密度。
- 不做强刺激动画。

## 颜色

| Token | 用途 | 色值 |
| --- | --- | --- |
| `color.background` | 页面背景 | `#FFF8EF` |
| `color.surface` | 卡片背景 | `#FFFFFF` |
| `color.primary` | 主按钮、重点操作 | `#F28C38` |
| `color.primaryPressed` | 主按钮按下态 | `#D97320` |
| `color.secondary` | 辅助标签、轻按钮 | `#9BD8C2` |
| `color.secondarySoft` | 辅助浅背景 | `#E8F7F1` |
| `color.accent` | 温和强调、完成态背景 | `#F7D77A` |
| `color.textPrimary` | 主文字 | `#2F241D` |
| `color.textSecondary` | 次级文字 | `#6F6258` |
| `color.textMuted` | 辅助说明 | `#9A8E84` |
| `color.border` | 细边框 | `#E8DCCF` |
| `color.danger` | 谨慎操作 | `#C85C4A` |

## 字号

| Token | 用途 | 字号 | 行高 |
| --- | --- | --- | --- |
| `font.display` | 首页重点数字、完成反馈 | 32 | 40 |
| `font.title` | 页面标题 | 24 | 32 |
| `font.sectionTitle` | 区块标题 | 20 | 28 |
| `font.bodyLarge` | 英文短句 | 19 | 28 |
| `font.body` | 正文 | 17 | 25 |
| `font.caption` | 提示、标签 | 14 | 20 |
| `font.tab` | 底部导航文字 | 12 | 16 |

规范：

- 英文短句优先使用 `font.bodyLarge`。
- 页面说明和中文解释使用 `font.body`。
- 不使用过小文字承载关键内容。
- 不使用负字距。

## 间距

| Token | 值 |
| --- | --- |
| `space.xs` | 4 |
| `space.sm` | 8 |
| `space.md` | 12 |
| `space.lg` | 16 |
| `space.xl` | 24 |
| `space.2xl` | 32 |

规范：

- 页面左右安全边距：20。
- 卡片内边距：16-20。
- 卡片之间距离：12-16。
- 主按钮与内容之间距离：24。
- 底部导航需避开 iOS Home Indicator。

## 圆角

| Token | 用途 | 值 |
| --- | --- | --- |
| `radius.sm` | 标签、输入容器 | 8 |
| `radius.md` | 卡片、普通按钮 | 14 |
| `radius.lg` | 主按钮、大卡片 | 18 |
| `radius.full` | 圆形图标按钮 | 999 |

## 按钮

### 主按钮

- 背景：`color.primary`。
- 文字：白色。
- 字号：17。
- 字重：600。
- 高度：52。
- 圆角：`radius.lg`。
- 横向内边距：20。
- 用于“开始今日 5 分钟”“完成今日互动”等核心动作。

### 次按钮

- 背景：`color.secondarySoft`。
- 文字：`color.textPrimary`。
- 高度：48。
- 圆角：`radius.md`。
- 用于“查看学习记录”“去主题库看看”等辅助动作。

### 图标按钮

- 尺寸：40 x 40。
- 背景：`color.secondarySoft` 或透明。
- 圆角：`radius.full`。
- 用于播放、复制、收藏、设置。

### 危险按钮

- 仅用于“清除本地数据”。
- 默认不使用大面积红色填充，优先使用红色文字和二次确认。

## 卡片

- 背景：`color.surface`。
- 圆角：`radius.md` 或 `radius.lg`。
- 边框：1px `color.border`。
- 阴影：轻微、低对比，不制造悬浮感。
- 内边距：16-20。
- 卡片内信息不超过 2-3 个层级。
- 不在卡片里嵌套卡片。

## 底部导航

- Tab：首页、主题库、收藏、记录。
- 高度：建议 64，加 iOS 安全区。
- 背景：`color.surface`。
- 顶部分割线：`color.border`。
- 选中态：`color.primary`。
- 未选中态：`color.textMuted`。
- 图标在上，文字在下。
- 不使用强动效，仅保留轻微颜色变化。

## 动效

- 页面切换使用系统默认过渡。
- 按钮点击可使用轻微透明度或缩放反馈。
- 打卡完成可使用温和淡入。
- 不做粒子、连续闪烁、强弹跳、老虎机、排行榜式刺激反馈。

## 信息密度

- 首页只突出今日任务。
- 每屏尽量只承载一个主要目标。
- 英文短句分块展示，避免连续大段文字。
- 重要按钮始终清晰可见，但不强迫用户连续操作。

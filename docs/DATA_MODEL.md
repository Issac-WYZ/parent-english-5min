# Data Model

本文档定义「每天五分钟亲子英语」MVP-01 使用的数据模型。MVP-01 以本地静态内容和 AsyncStorage 本地状态为主，不依赖登录、后端或云同步。

## 1. LearningTheme

亲子英语主题。每个主题对应一个生活场景，包含 3 句短句和 1 个亲子小游戏。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `id` | `string` | 主题唯一 ID，用于路由、收藏、打卡记录关联 |
| `category` | `string` | 主题分类，如起床、穿衣、吃饭 |
| `title` | `string` | 英文主题标题 |
| `subtitle` | `string` | 中文主题标题 |
| `goal` | `string` | 主题目标，说明家长和孩子要完成什么 |
| `ageRange` | `string` | 适合年龄，如 `2-8` |
| `estimatedMinutes` | `number` | 预计完成分钟数 |
| `difficulty` | `"easy" | "medium"` | 内容难度 |
| `phrases` | `Phrase[]` | 3 句核心短句 |
| `game` | `ParentChildGame` | 亲子小游戏 |
| `encouragement` | `string` | 主题鼓励语 |
| `tags` | `string[]` | 标签，用于后续筛选或搜索 |
| `createdAt` | `string` | 创建时间，ISO 字符串或日期字符串 |
| `updatedAt` | `string` | 更新时间，ISO 字符串或日期字符串 |

MVP-01 使用字段：全部使用。

后续预留：`tags` 可用于搜索、推荐和内容分组；`difficulty` 可用于个性化推荐。

## 2. Phrase

英文短句。每个主题固定包含 3 句核心短句。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `id` | `string` | 短句唯一 ID |
| `english` | `string` | 英文短句，用于展示、播放和收藏 |
| `chinese` | `string` | 中文意思 |
| `usageTip` | `string` | 使用提示，告诉家长什么时候说 |
| `pronunciationTip` | `string` | 发音提示，帮助家长轻松开口 |
| `parentGuide` | `string` | 家长引导语，说明如何带孩子回应 |
| `childResponseExamples` | `string[]` | 孩子可能回应，可以是英文、中文或动作 |
| `isCore` | `boolean` | 是否为核心短句 |

MVP-01 使用字段：全部使用。

后续预留：`isCore` 可用于扩展补充短句时区分核心内容和拓展内容。

## 3. ParentChildGame

亲子小游戏。每个主题包含 1 个 1-3 分钟可完成的线下互动游戏。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `id` | `string` | 游戏唯一 ID |
| `title` | `string` | 游戏名称 |
| `goal` | `string` | 游戏目标 |
| `instructionEnglish` | `string` | 家长可直接说的英文指令 |
| `instructionChinese` | `string` | 英文指令的中文解释 |
| `steps` | `string[]` | 游戏步骤 |
| `childResponseExamples` | `string[]` | 孩子可能回应 |
| `parentEncouragement` | `string` | 家长鼓励语 |
| `safetyNote` | `string | undefined` | 可选安全提示 |

MVP-01 使用字段：除 `safetyNote` 外全部使用；有安全提醒的场景使用 `safetyNote`。

后续预留：`safetyNote` 可用于户外、洗澡、运动类主题。

## 4. FavoritePhrase

本地收藏短句。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `id` | `string` | 收藏记录唯一 ID |
| `phraseId` | `string` | 被收藏短句 ID |
| `themeId` | `string` | 所属主题 ID |
| `english` | `string` | 冗余保存英文，便于收藏列表展示 |
| `chinese` | `string` | 冗余保存中文，便于收藏列表展示 |
| `createdAt` | `string` | 收藏时间 |

MVP-01 使用字段：全部使用。

后续预留：可增加 `category`、`note`、`lastPracticedAt`。

## 5. CheckInRecord

本地打卡记录。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `id` | `string` | 打卡记录唯一 ID |
| `date` | `string` | 打卡日期，建议使用 `YYYY-MM-DD` |
| `themeId` | `string` | 今日完成主题 ID |
| `completed` | `boolean` | 是否完成 |
| `childFeedback` | `"interested" | "normal" | "not_engaged"` | 孩子反馈 |
| `parentNote` | `string | undefined` | 家长备注，可选 |
| `createdAt` | `string` | 创建时间 |

MVP-01 使用字段：全部使用。

后续预留：可增加 `durationMinutes`、`completedPhraseIds`、`source`。

## 6. AppSettings

本地 App 设置。

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `childAge` | `number | undefined` | 孩子年龄，后续用于推荐 |
| `preferredDailyTime` | `string | undefined` | 偏好的每日练习时间 |
| `ttsRate` | `number` | 语音播放速度 |
| `ttsVoice` | `string | undefined` | TTS 声音设置 |
| `hasCompletedOnboarding` | `boolean` | 是否完成引导 |

MVP-01 使用字段：`ttsRate`、`hasCompletedOnboarding`。

后续预留：`childAge`、`preferredDailyTime`、`ttsVoice`。

## MVP-01 真正使用的字段

- `LearningTheme`：全部字段用于本地主题展示和主题详情。
- `Phrase`：全部字段用于短句卡片、语音播放、收藏。
- `ParentChildGame`：除部分主题的 `safetyNote` 外全部字段用于小游戏页。
- `FavoritePhrase`：全部字段用于收藏页。
- `CheckInRecord`：全部字段用于打卡、最近 7 天记录和反馈统计。
- `AppSettings`：MVP-01 先使用 `ttsRate` 和 `hasCompletedOnboarding`。

## 后续版本预留字段

- `LearningTheme.tags`：用于搜索、推荐、筛选。
- `LearningTheme.difficulty`：用于按年龄或能力推荐。
- `Phrase.isCore`：用于未来加入拓展短句。
- `ParentChildGame.safetyNote`：用于户外、洗澡等场景提醒。
- `AppSettings.childAge`：用于年龄推荐。
- `AppSettings.preferredDailyTime`：用于提醒或推荐时间。
- `AppSettings.ttsVoice`：用于选择语音。

## 本地存储 Key 命名建议

| Key | 存储内容 |
| --- | --- |
| `@parentEnglish5min:favorites` | `FavoritePhrase[]` |
| `@parentEnglish5min:checkIns` | `CheckInRecord[]` |
| `@parentEnglish5min:settings` | `AppSettings` |
| `@parentEnglish5min:lastDailyThemeDate` | 最近一次生成今日主题的日期 |
| `@parentEnglish5min:dailyThemeId` | 当前今日主题 ID |

## 数据文件建议

- 首批主题内容放在 `content/themes.json`。
- 后续 Expo 项目可复制或引用为 `src/data/themes.ts`。
- 静态主题内容不写入 AsyncStorage。
- AsyncStorage 只保存用户状态：收藏、打卡、设置、今日主题选择。

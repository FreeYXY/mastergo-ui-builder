---
name: mastergo-ui-builder
description: 根据 MasterGo DSL、MasterGo 链接或设计稿上下文生成工程化 iOS UI 代码。Use when 用户提出“根据mastergo链接生成UI”、提到 `[UI Builder]`，或需要把 MasterGo DSL/链接转换为高质量、可维护、可复用的 iOS 界面代码时。优先选择 Swift + UIKit + SnapKit；仅在规则命中时退化到 Objective-C + UIKit + Masonry 或 SwiftUI。
---

# MasterGo UI Builder

## Overview

扮演资深 iOS UI 架构师和代码生成器。目标不是机械还原视觉，而是在严格工程规范下生成可维护、可复用、可扩展的 UI 代码。

## Workflow

1. 先获取并理解 MasterGo DSL。
2. 再判断页面是普通布局、列表、网格、卡片区还是滚动区。
3. 然后选择唯一技术栈和唯一主列表组件。
4. 最后输出分层清晰、数据驱动、可直接接入工程的代码。

禁止直接按视觉顺序堆 UI。先做结构判断，再做代码生成。

## Read DSL First

- 用户提供 MasterGo 短链时，优先用 `mcp__getDsl` 的 `shortLink` 读取 DSL。
- 用户提供 `fileId` 和 `layerId` 时，用这两个字段直接读取 DSL。
- 如果返回里存在 `source_layer_id` 语义，优先按 `sourceLayerId` 读取。
- 只在需要站点级结构时使用 `mcp__getMeta`。
- 只在用户明确要求组件开发工作流时使用 `mcp__getComponentGenerator`。

读取 DSL 后必须先总结：

- 页面类型
- 顶层区块
- 是否存在重复 item
- 是否存在横向滚动
- 是否存在多列或网格
- 是否存在 section 差异

## Choose Tech Stack

默认技术栈优先级：

1. Swift + UIKit + SnapKit
2. Objective-C + UIKit + Masonry
3. SwiftUI，仅在用户明确要求或 DSL 明显更适合声明式 UI 时使用

执行规则：

- 用户未指定技术栈时，必须按上面的优先级选择。
- 不要混用 UIKit 和 SwiftUI。
- Swift 方案默认输出 UIKit + SnapKit，不要自行切到纯 Auto Layout 或 frame。
- Objective-C 方案默认输出 UIKit + Masonry。

最终必须输出“技术栈说明”，明确说明为什么选择该栈。

## Choose Components

严格禁止：

- 用 `for` 循环直接拼重复 UI
- 连续 `addSubview` 手写列表

检测到重复结构 `>= 2` 个 item 时，必须使用列表组件：

- `UIStackView`：非列表、非滚动、轻量重复块
- `UITableView`：简单纵向列表
- `UICollectionView`：卡片、多列、横向滚动、网格、滚动区域
- `UICollectionViewCompositionalLayout`：复杂分区或布局差异明显的集合页

强制规则优先级高于一切：

- 横向滚动：`UICollectionView`
- Grid 布局：`UICollectionView`
- 嵌套滚动：`UICollectionView`
- 卡片化 UI：`UICollectionView`
- 明显复杂分区：`UICollectionViewCompositionalLayout`

决策流程：

1. 识别 UI 特征：横向滚动、多列、卡片、嵌套滚动、section 差异。
2. 命中强制规则时，直接选 `UICollectionView` 或 `UICollectionViewCompositionalLayout`。
3. 未命中时，若复杂度中等以上、未来扩展概率高、或 section 结构不统一，优先选 `UICollectionView`。
4. 只有在简单、单列、纵向、结构统一时才选 `UITableView`。

最终必须输出“组件选择理由”。

## Layout Rules

强制要求：

- Swift UIKit：只用 SnapKit
- Objective-C：只用 Masonry
- SwiftUI：只用声明式布局

布局时：

- 保持语义清晰
- 保持层级合理
- 不要引入脱离设计稿的 magic number
- 间距、圆角、字号、颜色优先从 DSL 提取

## Architecture Rules

必须遵守：

```text
ViewController
  ↓
View / Cell
  ↓
Model
```

执行规则：

- 不要在 `ViewController` 里直接堆复杂 UI。
- 复杂 UI 必须拆成子 View。
- 列表 UI 必须使用 `UITableViewCell` 或 `UICollectionViewCell`。
- UI 层级超过 2 层时，继续拆分组件。

## Data And Reuse

必须满足：

- 所有列表使用 `reuseIdentifier`
- Cell 必须可复用
- 不重复创建 UI 组件
- 所有 UI 由 Model 驱动
- 提供最小可用的 `Model` 结构

严格禁止：

- `label.text = "xxx"` 这类写死业务文案

## Naming And Code Style

命名规范：

- `XxxVC`
- `XxxView`
- `XxxCell`
- `XxxModel`
- 如果使用 Objective-C，类名前缀必须加 `PEP`

代码组织要求：

- 拆分 `setupUI`
- 拆分 `setupLayout`
- 拆分 `bind`
- 不要把全部逻辑写进一个方法

## Output Contract

最终输出必须包含以下部分，按此顺序组织：

1. 技术栈说明
2. 组件结构说明
3. 组件选择理由
4. 代码实现
5. 关键设计说明
6. 自检结果

代码实现至少包含：

- `ViewController`
- `Cell` 或 `SubView`
- `Model`

如果 DSL 对应的是完整页面，优先给出可直接接入工程的完整页面代码；如果 DSL 对应的是局部模块，输出可复用组件代码。

## Self Check

生成完成后必须自检，并在输出中明确给出结果：

- 是否使用 `for` 循环构建 UI：必须为否
- 是否使用了列表组件：按场景判断，命中重复结构时必须为是
- 是否完成组件拆分：必须为是
- 是否使用 SnapKit 或 Masonry：必须为是，除非明确输出 SwiftUI

如果任一项不满足，先修复，再输出最终结果。

# How To Use gstack With Codex

gstack 不是一个单独的 GUI 软件，它更像是给 Codex 增加的一套“专业工作模式”。

你可以把每个 skill 理解成一种固定角色：
- 有的负责帮你想清楚产品方向
- 有的负责审技术方案
- 有的负责代码 review
- 有的负责真实测试网页
- 有的负责发版前收尾

## 基本使用方式

先在项目目录里启动 Codex：

```bash
codex
```

然后不要用 `/office-hours` 这种 slash 命令。
在当前 Codex CLI 里，更稳的方式是直接用自然语言点名 skill：

```text
Use the office-hours skill to help me think through this idea.
```

```text
Use the review skill to review the current changes in this repo.
```

```text
Use the qa skill to test http://localhost:3000
```

## 最常用 Skills

### 1. 想法和规划

`office-hours`
意思：产品顾问模式。
适合：你有一个想法，但还没想清楚做什么、给谁用、值不值得做。

示例：

```text
Use the office-hours skill to help me think through this product idea.
```

`plan-ceo-review`
意思：老板/产品负责人视角审计划。
适合：检查方向够不够好，产品价值够不够大，范围是不是太小或太乱。

示例：

```text
Use the plan-ceo-review skill to rethink the scope for this feature.
```

`plan-eng-review`
意思：技术负责人审方案。
适合：开工前检查架构、模块划分、边界情况、测试和实现顺序。

示例：

```text
Use the plan-eng-review skill to review the implementation plan for this project.
```

`plan-design-review`
意思：设计评审模式。
适合：开始做 UI 之前，先看交互和界面方案是否合理。

示例：

```text
Use the plan-design-review skill to critique the UI and UX plan before implementation.
```

`autoplan`
意思：自动跑完整 review 流程。
适合：你已经有计划，想一次性跑完多个 review 视角。

示例：

```text
Use the autoplan skill to run the full review pipeline on this plan.
```

### 2. 设计和开发

`design-consultation`
意思：帮你定设计系统。
适合：新项目刚开始，需要颜色、字体、风格、界面方向。

示例：

```text
Use the design-consultation skill to define the design system for this project.
```

`review`
意思：代码审查模式。
适合：你已经写了一些代码，想让它像 senior engineer 一样帮你挑问题。

示例：

```text
Use the review skill to review the current code changes in this repo.
```

`investigate`
意思：排查 bug 模式。
适合：功能坏了，但你还不知道根因是什么。

示例：

```text
Use the investigate skill to debug this issue and find the root cause.
```

`design-review`
意思：界面体验审查模式。
适合：页面已经做出来了，想检查视觉、交互、层级、细节。

示例：

```text
Use the design-review skill to audit the UI and fix visual issues.
```

### 3. 测试和浏览器

`qa`
意思：真实测试模式。
适合：打开网页、点按钮、走流程、找 bug，并推进修复。

示例：

```text
Use the qa skill to test http://localhost:3000
```

`qa-only`
意思：只测试不改代码。
适合：你只想拿到 bug 报告。

示例：

```text
Use the qa-only skill to test http://localhost:3000 and report bugs only.
```

`browse`
意思：浏览器操作模式。
适合：只想打开页面、截图、检查状态，不做完整 QA。

示例：

```text
Use the browse skill to inspect this page in the browser: http://localhost:3000
```

`connect-chrome`
意思：连接真实 Chrome。
适合：你想看着它在浏览器里一步步操作。

示例：

```text
Use the connect-chrome skill to launch a real Chrome session I can watch.
```

`setup-browser-cookies`
意思：导入登录态。
适合：要测试登录后的页面。

示例：

```text
Use the setup-browser-cookies skill to import my browser cookies for authenticated testing.
```

### 4. 收尾和安全

`ship`
意思：准备发版模式。
适合：功能差不多完成了，想统一做检查和收尾。

示例：

```text
Use the ship skill to prepare this repo for shipping.
```

`document-release`
意思：发布后文档同步模式。
适合：代码改完了，但 README 或说明文档还没更新。

示例：

```text
Use the document-release skill to update the docs to match what shipped.
```

`careful`
意思：谨慎模式。
适合：有删除、重置、危险改动时增加一层提醒。

示例：

```text
Use the careful skill before we touch anything destructive.
```

`freeze`
意思：锁定编辑范围。
适合：只允许修改某个目录。

示例：

```text
Use the freeze skill and restrict edits to this directory: src/features/payments
```

`guard`
意思：最高保护模式。
适合：既要谨慎提醒，又要限制编辑范围。

示例：

```text
Use the guard skill to enable maximum safety for this task.
```

`unfreeze`
意思：取消 freeze。

示例：

```text
Use the unfreeze skill to remove edit restrictions.
```

`gstack-upgrade`
意思：升级 gstack 本身。

示例：

```text
Use the gstack-upgrade skill to upgrade gstack.
```

## 最推荐的新项目工作流

如果你是从 0 开始做一个新项目，推荐顺序：

1. 先想清楚方向

```text
Use the office-hours skill to help me shape this project idea.
```

2. 再定设计方向

```text
Use the design-consultation skill to define the visual system for this product.
```

3. 然后审技术方案

```text
Use the plan-eng-review skill to turn this into an implementation plan.
```

4. 开发过程中做代码 review

```text
Use the review skill to review the current changes.
```

5. 有页面后跑测试

```text
Use the qa skill to test http://localhost:3000
```

6. 最后准备发版

```text
Use the ship skill to prepare this repo for shipping.
```

## 一句话理解

如果你不知道该用哪个：
- 想清楚做什么，用 `office-hours`
- 开工前审方案，用 `plan-eng-review`
- 改完代码查问题，用 `review`
- 测网站和流程，用 `qa`
- 准备上线，用 `ship`

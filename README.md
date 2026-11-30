# SwiftUI Liquid Glass 实战避坑指南

**简体中文** · [English](README.en.md)

> 一个 UI 设计师的十四轮玻璃厂实习记录。  
> 从 Figma 到原生 iOS，用 AI Coding Agent 实现真正的 Liquid Glass。

![Platform](https://img.shields.io/badge/iOS-26%2B-black?logo=apple)
![Framework](https://img.shields.io/badge/SwiftUI-Swift-orange?logo=swift&logoColor=white)
![Status](https://img.shields.io/badge/Status-Work%20in%20progress-lightgrey)

**[阅读完整指南 →](GUIDE.zh-CN.md)** · [English guide](GUIDE.en.md)

## 为什么写这份指南？

给 SwiftUI 控件加一个玻璃效果并不难。难的是理解材质、布局和交互之间的关系，避免在反复调试中出现视觉回归。

这份指南源于个人原生 iOS App Gavanie 的实际设计与开发过程。我们希望整理的不只是 Apple 官方 API 的用法，还有那些反复调试才弄明白的判断思路、失败经验，以及与 AI Coding Agent 协作时踩过的坑。

如果你也在用 AI 做原生 iOS 前端，希望这份经验能帮你少走一些弯路。

## 指南涵盖什么？

| 主题 | 内容 |
| --- | --- |
| 原生 Liquid Glass | 系统组件、自定义玻璃与兼容降级 |
| 玻璃粘连与变形 | GlassEffectContainer、间距、稳定 ID 与融合 |
| 从设计到实现 | Figma、背景明暗与前景可读性 |
| 玻璃交互 | 触摸反馈、视觉连续性与动效评价 |
| 玻璃覆盖与系统菜单 | 安全区、玻璃采样、原生预览高亮 |
| 调试方法 | 材质对照、动画变量与布局责任划分 |
| 真机验收 | 视觉效果、辅助功能与证据分级 |
| AI 辅助开发 | 需求表达、排查思路与验收边界 |

## 适合谁阅读？

- 正在用 SwiftUI 开发原生 iOS App 的设计师和开发者。
- 希望实现更自然的 Liquid Glass 交互与动效的人。
- 使用 Codex、Claude Code 等 AI Coding Agent 进行前端开发的人。

## 当前进度

v0.3 中英文指南仅分享 Liquid Glass 的设计思路、排查方向与经验教训，不提供产品专属动效源码、具体参数、实现流程或录屏。

本文是独立开发经验分享，不是 Apple 官方教程。以 iOS 26+ 公共 API 为基础，不承诺复刻 Apple 私有渲染器；源码检查、编译通过和实际真机验收也会明确区分。

## 官方参考

- [Apple — Applying Liquid Glass to custom views](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views)
- [Apple — GlassEffectContainer](https://developer.apple.com/documentation/swiftui/glasseffectcontainer)
- [Apple — Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)

## 反馈与交流

欢迎通过 [Issues](https://github.com/Janiecc/swiftui-liquid-glass-guide/issues) 分享可复现的问题、真机观察与技术勘误。建议注明系统版本、设备或模拟器环境，截图与示例请使用脱敏或合成数据。

作者：Janie ｜ AI 技术协作：GPT: Gavin、Codex、DeepSeek

*好的动效不是叠更多动画，而是让每一次变化都发生在正确的层级。*

## 版权与使用声明

© 2026 Janie. All rights reserved.

欢迎个人学习、技术交流及注明出处的合理引用。除适用法律或 GitHub 服务条款允许的情形外，未经授权，不得全文转载、重新发布或商业化分发本指南的原创内容及实验图片。

本仓库仅分享技术经验，不授予 Gavanie 的源代码、原创 UI 设计及动效实现的使用许可。

第三方素材及商标的权利归各自权利人所有。

部分实验截图包含用于展示材质效果的第三方图片素材，原作者或授权来源暂未能确认，本站不主张对这些素材拥有版权。若您是相关权利人，认为图片使用侵犯了您的权益，请通过 [Issues](https://github.com/Janiecc/swiftui-liquid-glass-guide/issues) 联系作者，我们会及时核实并移除或替换相关图片。

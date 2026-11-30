# SwiftUI Liquid Glass — A Practical Field Guide

[简体中文](README.md) · **English**

> Real-world lessons from an independent UI designer building a native iOS chat interface with SwiftUI and AI coding agents.

![Platform](https://img.shields.io/badge/iOS-26%2B-black?logo=apple)
![Framework](https://img.shields.io/badge/SwiftUI-Swift-orange?logo=swift&logoColor=white)
![Status](https://img.shields.io/badge/Status-Work%20in%20progress-lightgrey)

**[Read the full guide →](GUIDE.en.md)** · [中文指南](GUIDE.zh-CN.md)

## Why this guide exists

Adding a glass effect is easy. Understanding the relationship between material, layout and interaction, while avoiding visual regressions, is a different problem.

This guide grew out of the design and development of Gavanie, a personal native iOS app. It documents design reasoning, debugging lessons, and practical lessons from working with AI coding agents — rather than simply repeating Apple's API documentation.

The goal is to help designers and developers spend less time debugging the same problems.

## What the guide covers

| Topic | Focus |
| --- | --- |
| Native Liquid Glass | Choosing system controls, glass effects and fallback materials |
| Glass interaction | Containers, spacing, stable IDs and fusion |
| Design to implementation | Figma, wallpaper contrast and foreground readability |
| Glass interaction and motion | Touch feedback, visual continuity and evaluation |
| Glass coverage and system menus | Safe areas, background sampling and native preview lifting |
| Debugging | Isolating material and animation variables |
| Verification | Device checks, accessibility and evidence-based acceptance |
| AI-assisted development | Requirements, diagnostic reasoning and acceptance boundaries |

## Who it is for

- UI/UX designers building their own native iOS apps.
- SwiftUI developers exploring Liquid Glass beyond basic controls.
- People working with Codex, Claude Code or other AI coding agents.

## Project status

The bilingual v0.3 guide shares Liquid Glass design reasoning, diagnostic directions and lessons learned. It does not provide proprietary animation source code, specific parameters, implementation sequences or recordings.

This is an independent community guide, not an official Apple resource. It uses public APIs for iOS 26 and later, does not claim to reproduce Apple's private rendering implementation, and distinguishes source checks, successful builds and actual device validation.

## References

- [Apple — Applying Liquid Glass to custom views](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views)
- [Apple — GlassEffectContainer](https://developer.apple.com/documentation/swiftui/glasseffectcontainer)
- [Apple — Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)

## Feedback

Corrections, reproducible examples and observations from real devices are welcome via [Issues](https://github.com/Janiecc/swiftui-liquid-glass-guide/issues). Please include the iOS version and device or simulator, and use synthetic data in screenshots or examples.

Created by Janie | AI-assisted technical collaboration: GPT: Gavin, Codex, DeepSeek.

*Good motion is not about adding more animations. It is about making every change belong to the right layer.*

## Copyright & Usage

© 2026 Janie. All rights reserved.

Personal learning, technical discussion, and reasonable quotations with attribution are welcome. Except as permitted by applicable law or GitHub's Terms of Service, full reproduction, republication, or commercial distribution of this guide's original content and experimental images requires prior permission.

This repository shares technical experience only. It does not grant a license to Gavanie's source code, original UI designs, or animation implementations.

Third-party materials and trademarks belong to their respective rights holders.

Some experimental screenshots contain third-party images used to demonstrate material effects whose original authors or licensing sources have not yet been identified. We claim no copyright over those materials. If you are a rights holder and believe an image infringes your rights, please contact the author via [Issues](https://github.com/Janiecc/swiftui-liquid-glass-guide/issues). We will promptly review your request and remove or replace the relevant image as appropriate.

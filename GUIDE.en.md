# SwiftUI Liquid Glass — A Practical Field Guide

[Home](README.en.md) · [简体中文](GUIDE.zh-CN.md) · **English**

> Fourteen rounds of glass-factory training: an independent UI designer's field notes.

v0.3 · Janie | AI-assisted technical collaboration: GPT: Gavin, Codex, DeepSeek

These notes come from native iOS development. They discuss how to understand Liquid Glass, recognize problems and evaluate design directions. This is neither official Apple documentation nor a complete app implementation guide. We share transferable design reasoning and debugging lessons, not proprietary motion code, parameters, timing, implementation sequences or product-specific configurations.

## 1. Understand the material before chasing its appearance

Liquid Glass is not the same as a translucent fill, background blur or older Material. A surface that looks like glass does not necessarily exhibit the system material's dynamic optics and interaction feedback.

System components are generally the best place to begin exploring. Greater customization calls for a clearer distinction between surfaces that actually need glass and the content itself. Not every interface benefits from glass, and layering more effects does not necessarily make an interface more native.

## 2. Native frosted Material, Regular, Clear and Tint: visual comparison

Apple provides glass styles such as Regular and Clear. Tint applies color to a glass material; it is not a separate base glass style.

We compared native frosted Material and four Liquid Glass combinations in an actual interface. These are visual tendencies and development observations, not optical guarantees from Apple or an absolute ranking of materials.

| Combination | Visual observation | What to watch for |
| --- | --- | --- |
| Native frosted Material (Ultra Thin Material) | In our bubble comparisons, primarily conveys the underlying color palette, with little recognizable texture or detail; visually resembles a nearly opaque frosted color surface | Useful when background detail should recede, but lacks the pronounced edge highlights and see-through appearance of Liquid Glass; not itself Liquid Glass |
| Regular | More frosted appearance, softer background detail and generally clearer separation between foreground and background | May reduce the sense of transparency |
| Clear | More readily preserves background color, texture and the sense of seeing through the surface | Text and icons may become less distinct over busy backgrounds |
| Regular + Tint | Frosting and coloration coexist, producing a more concentrated surface color | In some of our experiments, the surface looked nearly or even completely opaque, losing the intended see-through appearance |
| Clear + Tint | Retains some transparency while giving the glass a more defined color character | Not ideal on every background; complex textures, local contrast or similar colors may still compromise readability or glass quality |

### Why can tinted glass stop looking like glass?

Tint is not simply a fixed color overlay. The final appearance also depends on the base material, tint color and alpha, underlying content and system rendering.

Regular already has a relatively pronounced frosted appearance and softens the background. In some of our experiments, additional tint made background detail almost invisible, creating the appearance of a solid surface. Here, “opaque” describes what we saw, not a measured optical transmission rate of zero.

Clear with Tint is not a universal solution either. A combination that looks convincing over one background may appear muddy, blend into another background or leave foreground content insufficiently distinct. These are risks to evaluate in context, not fixed rendering rules.

### The same glass can look like a different material on another background

<p align="center">
  <img src="assets/glass-comparison-light.jpeg" width="330" alt="Frosted materials and Liquid Glass on a teal landscape and a light background">
  <img src="assets/glass-comparison-saturated.jpeg" width="330" alt="Frosted materials and Liquid Glass on a saturated blue background">
</p>

*Left: teal landscape wallpaper and light input area. Right: saturated blue wallpaper. Both are static material experiments, not the final product configuration.*

Our static visual comparisons illustrate two conditions:

- Over a pale blue, near-white background, the four Liquid Glass combinations look relatively similar overall; some surfaces appear almost white. The name Clear alone does not guarantee a more transparent appearance.
- Over a highly saturated blue background with substantial light-to-dark variation, Regular visibly brightens the surface, while Clear more readily reveals the underlying brightness variation. Adding Tint changes the surface color, edge contrast and perceived visual weight.
- Custom frosted optics and native Ultra Thin Material look relatively similar in both bubble comparisons. Native frosted Material primarily conveys the underlying colors rather than recognizable background details and appears nearly opaque, while Liquid Glass in these samples exhibits more pronounced edge highlights and a sense of transparency. Here, opacity describes the screenshot appearance, not a claim that Ultra Thin Material is inherently fully opaque. Conventional frosted Material and Liquid Glass are distinct material systems even when their appearance overlaps.

**The background is itself part of glass design.** In our experience, most glass combinations are easier to accommodate on soft, light or otherwise non-extreme palettes. Pure white and pure black backgrounds, however, can make glass boundaries, highlights or layering feel awkward or blend into the background. Busy, highly saturated, high-lightness backgrounds and areas with strong local contrast deserve particular caution: glass may pick up too much background color and compromise hierarchy or readability.

If your product allows arbitrary wallpapers, do not judge material suitability solely on the default wallpaper. Nor must every surface use Liquid Glass; conventional frosted Material or a non-glass surface may sometimes better serve the design.

These are visual comparisons and development observations, not measurements of the system rendering algorithm or guarantees across devices.

### How do you evaluate suitability?

Do not decide using a single flat-color background. Compare very light and dark backgrounds, saturated colors, complex photographs and areas of strong local contrast. Evaluate three separate goals: the quality of the glass itself, the appropriate visibility of the underlying content and foreground readability. These goals cannot always be maximized simultaneously.

Another common mistake is treating material tint and whole-view opacity as equivalent. The latter may fade text and icons as well, compromising readability without achieving the desired glass appearance.

This section shares material differences and observation criteria only. It does not disclose our product's final material combination, tint configuration or parameters. Reevaluate suitability for different layouts, backgrounds, system appearances and accessibility settings.

## 3. Why does glass sometimes stop fusing?

Glass fusion is a relationship between real glass surfaces, not a guaranteed consequence of placing two ordinary views close together. Apple's GlassEffectContainer is an important starting point for understanding how glass surfaces interact.

We encountered a case where the interface looked largely unchanged but glass fusion disappeared. Repeated animation adjustments did not resolve it. The view structure turned out to deserve more attention than the material.

Consider these questions when diagnosing a similar problem:

- Do the participating glass surfaces still exist?
- Have their container or geometric relationships changed?
- Could occlusion, clipping or background layers affect the result?
- Has the material changed, or has the view carrying it changed?

Layout spacing and glass-fusion conditions are distinct concepts. Static screenshots also cannot explain the entire dynamic contact process. A decorative connection is not evidence of successful native fusion.

## 4. Light and dark Figma scenes are not system themes

Light and dark wallpapers do not necessarily correspond to system Light and Dark Mode. Background colors, system appearance, glass materials and foreground text are separate dimensions.

While pursuing glass readability, we once unintentionally changed the underlying image's original appearance. This reminded us that improving a control's contrast should not come at the cost of altering the entire background.

Automatic adaptation must also consider local contrast, complex images and scrolling content. Overall brightness does not establish readability at every control's location. Allow room for exceptional cases.

## 5. Glass motion: define what natural means first

Glass is a material; motion is part of the interaction. Native material capabilities do not constitute a complete product animation.

When evaluating motion, consider:

- Whether touch feedback corresponds to gestures and state changes.
- Whether shape changes distort text or icons.
- Whether transitions introduce flicker, jumps, duplicate content or unnatural connections.
- Whether rapid or interrupted interactions leave the interface in a correct state.
- Whether essential functionality remains usable with Reduce Motion enabled.

We found that many apparent animation-curve problems were actually conflicts between layout, content and visual surfaces. Identifying the layer responsible for a problem is more useful than endlessly tuning motion.

This guide does not describe the composition, production sequence or implementation of any proprietary animation.

## 6. Glass coverage and layout

The visible edge of glass does not always correspond to a control's actual layout. This is particularly relevant to safe areas, scrolling regions and overlays.

Gaps at the screen edge, unexpected clipping and abnormal background sampling may originate in layout boundaries or rendering layers. Do not immediately adjust material settings whenever a gap appears. Determine whether the problem concerns coverage, view structure or the material itself.

## 7. Native menus and preview highlighting

Long-press preview highlighting, background blur and menu transitions form a coordinated experience. Excessive wrapping of system interactions may unexpectedly change the underlying view's layout, updates and material appearance.

Some of our experiments improved one aspect of the menu while introducing regressions in the original interface. Other preview directions appeared promising but proved inconsistent.

Evaluate custom approaches beyond the instant the menu appears: the original control should remain correct, background changes should be reflected, and the interface should recover after the interaction. Investigate system capabilities first rather than assuming a custom preview is necessarily better.

## 8. Controlled comparisons beat repeated guessing

Isolate variables when debugging glass. Material, tint, background, shape, layout and interaction state can all affect the result. Changing too many at once makes improvements difficult to attribute.

Compare results using the same device, background and interaction conditions. Record observable behavior rather than subjective conclusions alone. Once an approach satisfies the design goals, converge instead of pursuing theoretical perfection indefinitely.

## 9. A successful build is not visual acceptance

Glass requires observation during real interactions. Source correctness, build success and satisfactory device visuals are different kinds of evidence.

Consider readability across backgrounds, touch feedback, transition continuity, coverage and accessibility, including Reduce Motion, Reduce Transparency, Dynamic Type and VoiceOver. Do not mark unexecuted checks as passed. This guide makes no unmeasured performance claims or cross-device guarantees.

## 10. Working with AI coding agents

When describing glass requirements to an agent, state the desired experience, the native behavior to preserve, the layout that must remain intact and the acceptance criteria. “Make it look like Apple” is not a sufficient specification.

When problems arise, ask for possible causes and distinguish evidence from guesses. Avoid expanding a local visual defect into a full-screen refactor. Prefer official documentation, actual device observations and explicit acceptance boundaries.

## Official references

- [Applying Liquid Glass to custom views](https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views)
- [Glass](https://developer.apple.com/documentation/swiftui/glass)
- [GlassEffectContainer](https://developer.apple.com/documentation/swiftui/glasseffectcontainer)
- [Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)
- [Apple HIG — Context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus)

---

We share lessons and design reasoning, not a ready-to-copy product implementation.

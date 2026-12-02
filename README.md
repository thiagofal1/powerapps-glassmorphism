# Power Apps Glassmorphism

A practical Agent Skill for designing modern **Power Apps Canvas** interfaces with glassmorphism while preserving app behavior, responsive layout, and accessibility.

> **Status: initial foundation.** CSS behavior inside Power Apps must be verified in the target Studio/player. Browser support alone does not prove support in the HTML Text control.

## What's included

- Antigravity-compatible skill under `.agents/skills/powerapps-glassmorphism/`.
- Glassmorphism principles and CSS fallbacks.
- Power Apps HTML Text implementation guidance.
- Visual tokens, palettes, and accessibility review.
- Initial HTML card and native-interaction examples.

## Install in a workspace

Copy the `.agents/skills/powerapps-glassmorphism/` directory into the root of your Antigravity workspace. Antigravity's documented default skill directory is `.agents/skills`. The skill contains a required `SKILL.md` and optional reference/example files. See the [official Agent Skills documentation](https://antigravity.google/docs/skills).

## Use

Ask the agent to create or modernize a Canvas App screen, for example:

- "Create a responsive operations dashboard with a dark glassmorphism visual system."
- "Modernize this Canvas App screen without changing formulas or data behavior."
- "Build a glass KPI card using HTML Text for decoration and native controls for interaction."

The agent should discover the skill from its description when relevant; you can also mention `powerapps-glassmorphism` explicitly.

## Core implementation principle

| Responsibility | Preferred implementation |
| --- | --- |
| Data, formulas, validation, navigation | Power Fx |
| Inputs, buttons, galleries, forms, accessible interaction | Native Canvas controls |
| Decorative glass surfaces | HTML Text / HtmlViewer, when appropriate |
| Responsive page structure | Auto-layout containers and responsive formulas |

The HTML Text control is not a full browser or a native button. Microsoft documents that ARIA mapping is not automatically defined, it has no TabIndex for keyboard focus, and its `OnSelect` is ignored for hyperlinks inside `HtmlText`. Keep essential actions and accessible interaction in native controls. See [Microsoft Learn: HTML text control](https://learn.microsoft.com/power-apps/maker/canvas-apps/controls/control-html-text).

## Important limitations

- `backdrop-filter` is a browser CSS property, not a guarantee that a Power Apps HTML control will render it.
- Do not assume JavaScript, arbitrary CSS, pseudo-elements, external assets, or browser APIs work in the control.
- The PnP reference uses a fixed 768 × 1366 layout; these dimensions are not universal.
- Test the actual Canvas App Studio/player and target devices.
- This repository currently contains guidance and examples, not certified import-ready component YAML.

## Repository structure

```text
.agents/skills/powerapps-glassmorphism/
├── SKILL.md
├── references/
│   ├── glassmorphism-foundations.md
│   ├── power-apps-html.md
│   └── visual-design-system.md
└── examples/
    ├── html-glass-card.md
    └── native-interaction-overlay.md
```

## Source inspiration and attribution

- [PnP Power Platform Snippets — Glass Effect Template](https://github.com/pnp/powerplatform-snippets/tree/main/power-apps/glass-effect-template), credited in its README to Leonardo Russo.
- [CSS.glass](https://css.glass/), a glassmorphism CSS generator.
- [Kristine — How to make your Power Apps less ugly in 1 second](https://kristine.dev/blog/how-to-make-your-power-apps-less-ugly-in-1-second).
- [Google Antigravity — Agent Skills](https://antigravity.google/docs/skills).
- [Microsoft Learn — HTML text control](https://learn.microsoft.com/power-apps/maker/canvas-apps/controls/control-html-text).
- [MDN — backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter).

The examples here are original adaptations and summaries, not a verbatim copy of the PnP template. Consult each upstream project's license and terms. This repository has not yet selected a license; do not assume open-source reuse rights until a license is added.

## Roadmap

- [x] Initial skill structure and operating rules
- [x] Glassmorphism and Power Apps implementation guidance
- [x] Initial HTML/CSS and native-control examples
- [ ] Validate CSS behavior in current Power Apps Studio/player
- [ ] Add tested Canvas component YAML exports
- [ ] Add light/dark screen examples
- [ ] Add validation tooling and contribution workflow

## Contributing

When proposing a pattern, document:
1. Power Apps control and source representation.
2. Studio/player and device tested.
3. CSS properties verified.
4. Accessibility and interaction checks.
5. Known limitations and fallback.


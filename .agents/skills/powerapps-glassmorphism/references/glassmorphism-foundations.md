# Glassmorphism foundations

## Anatomy of a glass surface

A convincing glass surface combines several cues:
1. Translucent fill.
2. A visible, sufficiently varied background behind the surface.
3. Backdrop blur, where supported.
4. Fine, partially transparent border.
5. Soft shadow for separation.
6. Consistent rounded geometry.

Blur alone is not glassmorphism. If the background is flat or opaque, translucency and blur may be imperceptible.

## CSS properties

| Property | Purpose | Guidance |
| --- | --- | --- |
| `background: rgba(...)` | Translucent tint | Adjust opacity for contrast. |
| `backdrop-filter: blur(...)` | Blurs content behind element | Browser feature; verify in Power Apps player. |
| `-webkit-backdrop-filter` | Prefixed browser declaration | Not a Power Apps support guarantee. |
| `border` | Fine glass edge | Use subtle alpha. |
| `box-shadow` | Elevation | Prefer broad, low-opacity shadows. |
| `border-radius` | Shape | Use consistent tokens. |
| `saturate(...)` | Optional color intensity | Test; avoid oversaturation. |

Browser-oriented starting point (not a compatibility guarantee):

```css
.glass {
  background: rgba(255, 255, 255, 0.16);
  border: 1px solid rgba(255, 255, 255, 0.28);
  border-radius: 20px;
  box-shadow: 0 12px 32px rgba(15, 23, 42, 0.16);
  backdrop-filter: blur(14px) saturate(140%);
  -webkit-backdrop-filter: blur(14px) saturate(140%);
}
```

## Practical starting ranges

These are design starting points, not platform guarantees:
- Fill alpha: 0.10–0.28 over dark/colorful backgrounds.
- Border alpha: 0.18–0.42.
- Blur: 8–20 px for medium surfaces.
- Radius: 12–24 px for cards.
- Shadow: soft, broad, low opacity.

Increase fill opacity if readability suffers. Accessibility and legibility take priority over visual fidelity.

## Failure modes and fallbacks

- No visible blur: use translucent tint, border, and shadow; increase fill opacity if necessary.
- Washed-out text: strengthen surface opacity or use a solid content region.
- Visual noise: simplify background and reduce number of glass surfaces.
- Heavy borders/shadows: reduce alpha and blur.
- Poor performance: reduce overlapping large effects and test lower-powered devices.

## CSS.glass workflow

Use [CSS.glass](https://css.glass/) to explore visual values, not as a paste-and-ship source:
1. Generate a browser CSS treatment.
2. Inspect every property.
3. Keep only necessary declarations.
4. Test the markup in the actual Power Apps HTML control and player.
5. Record player/device, properties verified, and fallback.

## Source inspiration

- [CSS.glass](https://css.glass/) — visual CSS generator.
- [MDN: backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) — browser CSS behavior.
- [PnP Glass Effect Template](https://github.com/pnp/powerplatform-snippets/tree/main/power-apps/glass-effect-template) — Canvas screen example using HTML-based glass surfaces. Its README uses translucent backgrounds, borders, shadows, and backdrop-filter declarations. This is a reference example, not proof of universal player support.

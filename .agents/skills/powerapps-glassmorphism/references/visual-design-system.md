# Visual design system

## 60:30:10 color heuristic

Use this as a starting point, not a strict measurement:
- 60% dominant base: page background and structural areas.
- 30% supporting surfaces: cards and panels.
- 10% accent: primary actions, focus, and meaningful status.

Reference inspiration: [Kristine — How to make your Power Apps less ugly in 1 second](https://kristine.dev/blog/how-to-make-your-power-apps-less-ugly-in-1-second). Adapt palettes to the product brand and accessibility needs rather than copying colors blindly.

## Starter tokens

### Dark glass

| Token | Value | Use |
| --- | --- | --- |
| Canvas | `#101827` | Page background |
| Glass fill | `rgba(255,255,255,0.12)` | Translucent surface |
| Strong surface | `rgba(17,24,39,0.88)` | Fallback/dense content |
| Border | `rgba(255,255,255,0.24)` | Edge |
| Text | `#F8FAFC` | Primary text |
| Muted text | `#CBD5E1` | Secondary text |
| Accent | `#38BDF8` | Action/highlight |
| Shadow | `rgba(0,0,0,0.20)` | Elevation |

### Light glass

| Token | Value | Use |
| --- | --- | --- |
| Canvas | `#EAF0F6` | Page background |
| Glass fill | `rgba(255,255,255,0.62)` | Translucent surface |
| Strong surface | `rgba(255,255,255,0.92)` | Fallback/dense content |
| Border | `rgba(255,255,255,0.78)` | Edge |
| Text | `#172033` | Primary text |
| Muted text | `#475569` | Secondary text |
| Accent | `#2563EB` | Action/highlight |
| Shadow | `rgba(15,23,42,0.10)` | Elevation |

## Spacing and shape

| Token | Value |
| --- | ---: |
| space-1 | 4 px |
| space-2 | 8 px |
| space-3 | 12 px |
| space-4 | 16 px |
| space-6 | 24 px |
| space-8 | 32 px |
| radius-sm | 8 px |
| radius-md | 14 px |
| radius-lg | 20 px |
| radius-xl | 28 px |

## Typography and accessibility

- Reuse the app's existing typography when possible.
- Establish hierarchy: screen title, section title, body, metadata.
- Avoid excessive letter spacing and long all-caps labels.
- Evaluate contrast on the final rendered surface, not the nominal background.
- Do not communicate status by color alone.
- Preserve native labels, focus indicators, and keyboard navigation.
- Provide a higher-opacity/solid fallback where blur is unavailable.
- Test real Portuguese text, including long labels and numbers.

## Review questions

1. Is the primary action obvious?
2. Is contrast adequate across all cards?
3. Are there too many competing glass surfaces?
4. Does the design work without blur?
5. Does it remain legible with real data?
6. Does it adapt to phone, tablet, and desktop?

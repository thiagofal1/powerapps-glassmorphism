# Example: decorative HTML glass card

This is a visual starting point, not a certified Power Apps component. Validate CSS in the target Canvas player.

## HTML Text `HtmlText` formula

```powerfx
"<div style='"
    & "box-sizing:border-box;"
    & "width:100%;"
    & "min-height:180px;"
    & "padding:24px;"
    & "border-radius:20px;"
    & "border:1px solid rgba(255,255,255,0.28);"
    & "background:rgba(255,255,255,0.16);"
    & "box-shadow:0 12px 32px rgba(15,23,42,0.18);"
    & "color:#FFFFFF;"
    & "font-family:Segoe UI,Arial,sans-serif;"
    & "'>"
    & "<div style='font-size:12px;opacity:0.82;letter-spacing:1px;'>OVERVIEW</div>"
    & "<div style='font-size:28px;font-weight:600;margin-top:12px;'>Operations</div>"
    & "<div style='font-size:14px;line-height:1.5;margin-top:8px;'>A translucent surface with subtle border and soft elevation.</div>"
    & "</div>"
```

## Optional blur enhancement

Only add after testing in the actual player:

```css
backdrop-filter: blur(14px) saturate(140%);
-webkit-backdrop-filter: blur(14px) saturate(140%);
```

If ignored, translucent fill, border, and shadow should still provide a deliberate surface. Increase fill opacity when needed for contrast.

## Setup

- Add HTML Text and assign the formula to `HtmlText`.
- Size through parent layout rather than fixed sample coordinates.
- Make the control fill transparent only if supported and needed.
- Keep action buttons as separate native controls.
- Test actual background imagery and realistic content.

## Checklist

- [ ] Markup renders without clipping.
- [ ] Fill, border, radius, and shadow render as expected.
- [ ] Blur is tested or explicitly unverified.
- [ ] Contrast is acceptable.
- [ ] Card resizes at narrow and wide widths.
- [ ] No interaction depends on HTML.

# Power Apps HTML implementation guide

## Responsibility split

| Need | Preferred implementation |
| --- | --- |
| Display-only rich visual card | HTML Text, if markup/CSS is supported |
| Submit, navigate, select, edit, validate | Native control + Power Fx |
| Form/data-bound editing | Native form and inputs |
| Repeating data | Native gallery; HTML may decorate template |
| Modal/dialog action | Native state and controls; HTML may decorate |
| Responsive structure | Auto-layout containers and responsive formulas |

## HTML Text constraints

Treat HTML Text as a constrained renderer, not a general browser. Microsoft documents that ARIA mapping for elements inside the control is not automatically defined, the control itself has no TabIndex and cannot act as a keyboard-focusable button, and its OnSelect property is ignored for hyperlinks inside HtmlText:
- Set markup through the `HtmlText` property.
- Do not assume JavaScript execution.
- Do not assume arbitrary CSS, external fonts, remote images, embedded media, pseudo-elements, filters, or advanced selectors work until tested.
- Do not depend on HTML links/embedded controls for core app interactions. Microsoft specifically notes that the control's OnSelect is ignored for hyperlinks in HtmlText; interactive HTML links also require the app's Simplified tab indexes setting to be enabled to avoid incorrect tab order.
- Keep markup compact; avoid deeply nested layouts.
- Encode dynamic text before concatenating it into HTML. Never inject untrusted user content as raw markup.
- Check clipping, scrolling, sizing, and control bounds.
- Consult [Microsoft Learn: HTML text control](https://learn.microsoft.com/power-apps/maker/canvas-apps/controls/control-html-text) for current behavior.

## Power Fx string example

```powerfx
"<div style='background: rgba(255,255,255,0.16); border: 1px solid rgba(255,255,255,0.3); border-radius: 16px; padding: 20px; color: white;'>"
    & "<strong>Operations</strong>"
    & "<p>Decorative glass surface</p>"
    & "</div>"
```

For dynamic content, explicitly encode values before HTML composition. Do not assume concatenated Power Fx strings are automatically HTML-encoded.

## Hybrid interactive card

1. Use a native container/button as the interaction surface.
2. Add decorative HTML only if it does not block required interaction.
3. Keep `OnSelect`, `AccessibleLabel`, `DisplayMode`, and focus behavior on the native control.
4. Test keyboard navigation, screen-reader labels, touch target, hover/pressed states.
5. If overlay hit testing is unreliable, use native fills/borders instead.

Never claim HTML is click-through without testing z-order and pointer behavior in the actual player.

## Responsive layout

- Prefer auto-layout containers.
- Use `Parent.Width` / `Parent.Height` where appropriate.
- Use relative widths and sensible max widths.
- Avoid copying phone-sized fixed coordinates to tablet/desktop.
- Test narrow, medium, and wide viewports with realistic Portuguese labels.

## Security and reliability

- Do not concatenate untrusted values into HTML without encoding.
- Avoid secrets or authenticated data in external URLs.
- Consider tenant policies, network restrictions, privacy, and availability of remote assets.
- Prefer no external dependencies for critical UI assets.

## Validation record

Record control type, Studio/player, device/browser, viewport, CSS properties verified, accessibility/interaction checks, and known fallbacks. Browser preview is not a Canvas player test.

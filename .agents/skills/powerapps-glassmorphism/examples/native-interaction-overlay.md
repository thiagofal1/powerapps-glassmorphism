# Example: native interaction with decorative glass

When a card must be clickable or a dialog contains actions, keep interaction in native Canvas controls.

## Responsibility split

- Native button owns `OnSelect`, `AccessibleLabel`, `DisplayMode`, focus, hover, and pressed behavior.
- Decorative HTML Text may render the glass appearance.
- The visual layer must not obscure or block the native control.

## Recommended approach

1. Create a responsive container.
2. Add a native button or suitable native control as the interaction surface.
3. Style native fill, border, and radius where possible.
4. If needed, add decorative HTML and verify z-order/hit testing.
5. Keep the action formula on the native control.

Example:

```powerfx
// OnSelect
Navigate(scrDetails, ScreenTransition.Fade)

// AccessibleLabel
"Open operations details"
```

## Modal guidance

- Use native containers for modal layout.
- Use native rectangle/container for backdrop where possible.
- Use native labels and buttons for title, body, close, and confirmation.
- Keep keyboard focus order understandable.
- Test that decorative HTML does not block close/confirm controls.

Do not claim HTML is click-through or supports keyboard/focus semantics without an explicit test.

## Checklist

- [ ] Native action still fires.
- [ ] Touch and mouse work.
- [ ] Keyboard focus is visible and correctly ordered.
- [ ] Accessible label describes the action.
- [ ] Decorative layer does not block interaction.
- [ ] Modal can be closed and does not trap the user.

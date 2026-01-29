# [Component Name]

> Brief one-line description of the component.

## Preview

<!-- Add exported images from Figma -->
![Component preview](./preview.png)

---

## Variants

| Variant | Description | Use When |
|---------|-------------|----------|
| `primary` | Description | When to use |
| `secondary` | Description | When to use |
| `ghost` | Description | When to use |

---

## Sizes

| Size | Height | Font Size | Padding |
|------|--------|-----------|---------|
| `sm` | 32px | 14px | 6px 12px |
| `md` | 40px | 14px | 8px 16px |
| `lg` | 48px | 16px | 12px 24px |

---

## States

| State | Description | Visual Change |
|-------|-------------|---------------|
| Default | Normal state | — |
| Hover | Mouse over | Background darkens |
| Active | Being clicked | Background darkens more |
| Focus | Keyboard focus | Focus ring visible |
| Disabled | Not interactive | Opacity 50%, cursor not-allowed |
| Loading | Processing | Spinner replaces content |

---

## Anatomy

```
┌─────────────────────────────────┐
│  [Icon]  Label Text  [Icon]    │
└─────────────────────────────────┘
    ↑         ↑           ↑
 Leading   Content    Trailing
  Icon                  Icon
```

- **Leading Icon** (optional): 16px, 8px gap from text
- **Label**: Required, centered
- **Trailing Icon** (optional): 16px, 8px gap from text

---

## Tokens Used

| Property | Token | Value |
|----------|-------|-------|
| Background | `brand.primary` | #2563EB |
| Text | `text.inverse` | #FFFFFF |
| Border radius | `radius.md` | 6px |
| Font size | `fontSize.sm` | 14px |
| Font weight | `fontWeight.semibold` | 600 |

---

## Spacing

| Property | Value |
|----------|-------|
| Padding (horizontal) | 16px |
| Padding (vertical) | 8px |
| Icon gap | 8px |
| Min width | 80px |

---

## Usage Rules

### Do ✓

- Use for primary actions
- Include clear, action-oriented labels
- Maintain consistent sizing within a context

### Don't ✗

- Don't use multiple primary variants in one view
- Don't use for navigation (use links instead)
- Don't truncate button labels

---

## Accessibility

- Minimum touch target: 44x44px
- Visible focus state required
- Color contrast: 4.5:1 minimum
- Disabled buttons should remain visible (don't hide)

---

## Code Example

```jsx
// React example
<Button variant="primary" size="md">
  Click me
</Button>

<Button variant="secondary" size="sm" disabled>
  Disabled
</Button>

<Button variant="ghost" size="lg" leftIcon={<PlusIcon />}>
  Add item
</Button>
```

---

## Related Components

- [Link](#) — For navigation
- [IconButton](#) — Icon-only buttons
- [ButtonGroup](#) — Multiple related buttons

---

## Changelog

| Version | Change |
|---------|--------|
| 1.0.0 | Initial release |

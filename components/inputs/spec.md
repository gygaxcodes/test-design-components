# Text Input

> Single-line text entry field for forms.

## Preview

<!-- Export from Figma -->
*Add preview images exported from Figma*

---

## Variants

| Variant | Description | Use When |
|---------|-------------|----------|
| `default` | Standard text input | General text entry |
| `password` | Masked input with toggle | Password fields |
| `search` | With search icon and clear | Search functionality |
| `number` | With increment/decrement | Numeric values |

---

## Sizes

| Size | Height | Font Size | Padding (Y/X) |
|------|--------|-----------|---------------|
| `sm` | 32px | 14px | 6px / 12px |
| `md` | 40px | 16px | 8px / 12px |
| `lg` | 48px | 16px | 12px / 16px |

---

## States

| State | Border | Background | Text |
|-------|--------|------------|------|
| Default | `border.default` #E2E8F0 | `background.card` #FFFFFF | `text.primary` #0F172A |
| Hover | `neutral.gray300` #CBD5E1 | #FFFFFF | #0F172A |
| Focus | `brand.primary` #2563EB (2px) | #FFFFFF | #0F172A |
| Filled | #E2E8F0 | #FFFFFF | #0F172A |
| Disabled | #E2E8F0 @ 50% | `neutral.gray50` #F8FAFC | `text.disabled` #CBD5E1 |
| Error | `semantic.error` #EF4444 | #FFFFFF | #0F172A |
| Success | `semantic.success` #22C55E | #FFFFFF | #0F172A |

---

## Anatomy

```
        Label *
┌────────────────────────────────────────┐
│  [Icon]  Placeholder / Value  [Icon]  │
└────────────────────────────────────────┘
        Helper text or error message
```

| Element | Required | Description |
|---------|----------|-------------|
| Label | Recommended | Above input, 4px gap |
| Leading Icon | No | 16px, 8px from text |
| Input | Yes | — |
| Trailing Icon | No | Clear, toggle, etc. |
| Helper Text | No | Below input, 4px gap |

---

## Tokens Used

| Property | Token | Value |
|----------|-------|-------|
| Border | `border.default` | #E2E8F0 |
| Border (focus) | `brand.primary` | #2563EB |
| Border (error) | `semantic.error` | #EF4444 |
| Background | `background.card` | #FFFFFF |
| Text | `text.primary` | #0F172A |
| Placeholder | `text.placeholder` | #94A3B8 |
| Label | `text.secondary` | #475569 |
| Border radius | `radius.md` | 6px |

---

## Usage Rules

### Do ✓

- Always include a visible label (or aria-label)
- Use placeholder for examples, not instructions
- Show validation state after user interaction
- Include helper text for complex inputs

### Don't ✗

- Don't use placeholder as the only label
- Don't show error state before user attempts input
- Don't disable inputs without explanation

---

## Accessibility

| Requirement | Implementation |
|-------------|----------------|
| Label | `<label for="">` or `aria-label` |
| Error | `aria-invalid="true"` + `aria-describedby` |
| Required | `required` + visual indicator (*) |
| Autocomplete | Use appropriate `autocomplete` values |

---

## Code Example

```jsx
<TextInput
  label="Email address"
  placeholder="you@example.com"
  type="email"
  required
/>

<TextInput
  label="Password"
  type="password"
  showToggle
  error="Password must be at least 8 characters"
/>

<TextInput
  label="Search"
  variant="search"
  placeholder="Search..."
  onClear={() => {}}
/>
```

---

## Changelog

| Version | Change |
|---------|--------|
| 0.1.0 | Initial draft — needs Figma export |

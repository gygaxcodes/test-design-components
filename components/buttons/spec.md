# Button

> Interactive element that triggers actions when clicked.

## Preview

<!-- Export from Figma: all variants in a grid -->
<!-- ![Button variants](./preview.png) -->

*Add preview images exported from Figma*

---

## Variants

| Variant | Description | Use When |
|---------|-------------|----------|
| `primary` | Solid background, high emphasis | Main call-to-action, form submissions |
| `secondary` | Subtle background, medium emphasis | Secondary actions, cancel buttons |
| `outline` | Border only, no fill | Alternative to secondary, less visual weight |
| `ghost` | No background or border | Tertiary actions, toolbar buttons |
| `destructive` | Red/danger styling | Delete, remove, destructive actions |
| `link` | Appears as text link | Inline actions, navigation within text |

---

## Sizes

| Size | Height | Font Size | Padding (Y/X) | Icon Size |
|------|--------|-----------|---------------|-----------|
| `sm` | 32px | 14px | 6px / 12px | 16px |
| `md` | 40px | 14px | 8px / 16px | 16px |
| `lg` | 48px | 16px | 12px / 24px | 20px |

---

## States

### Primary Variant States

| State | Background | Text | Border |
|-------|------------|------|--------|
| Default | `brand.primary` #2563EB | `text.inverse` #FFFFFF | none |
| Hover | `brand.primaryHover` #1D4ED8 | #FFFFFF | none |
| Active | `brand.primaryActive` #1E40AF | #FFFFFF | none |
| Focus | #2563EB | #FFFFFF | + focus ring |
| Disabled | #2563EB @ 50% opacity | #FFFFFF | none |
| Loading | #2563EB | spinner | none |

### Secondary Variant States

| State | Background | Text | Border |
|-------|------------|------|--------|
| Default | `neutral.gray100` #F1F5F9 | `text.primary` #0F172A | none |
| Hover | `neutral.gray200` #E2E8F0 | #0F172A | none |
| Active | `neutral.gray300` #CBD5E1 | #0F172A | none |
| Focus | #F1F5F9 | #0F172A | + focus ring |
| Disabled | #F1F5F9 @ 50% opacity | #0F172A @ 50% | none |

### Outline Variant States

| State | Background | Text | Border |
|-------|------------|------|--------|
| Default | transparent | `brand.primary` #2563EB | 1px `border.default` #E2E8F0 |
| Hover | `neutral.gray50` #F8FAFC | #2563EB | 1px #E2E8F0 |
| Active | `neutral.gray100` #F1F5F9 | #1D4ED8 | 1px #CBD5E1 |
| Focus | transparent | #2563EB | + focus ring |
| Disabled | transparent | #2563EB @ 50% | 1px #E2E8F0 @ 50% |

### Ghost Variant States

| State | Background | Text |
|-------|------------|------|
| Default | transparent | `text.secondary` #475569 |
| Hover | `neutral.gray100` #F1F5F9 | `text.primary` #0F172A |
| Active | `neutral.gray200` #E2E8F0 | #0F172A |
| Focus | transparent | #475569 + focus ring |
| Disabled | transparent | #475569 @ 50% |

### Destructive Variant States

| State | Background | Text |
|-------|------------|------|
| Default | `semantic.error` #EF4444 | #FFFFFF |
| Hover | `semantic.errorDark` #DC2626 | #FFFFFF |
| Active | #B91C1C | #FFFFFF |
| Focus | #EF4444 + focus ring | #FFFFFF |
| Disabled | #EF4444 @ 50% | #FFFFFF |

---

## Anatomy

```
┌──────────────────────────────────────┐
│   [Icon]   Label Text   [Icon]      │
│     ↑          ↑           ↑        │
│  Leading    Content    Trailing     │
│   Icon                   Icon       │
└──────────────────────────────────────┘
```

| Element | Required | Size | Gap from text |
|---------|----------|------|---------------|
| Leading Icon | No | 16px (sm/md), 20px (lg) | 8px |
| Label | Yes | Per size spec | — |
| Trailing Icon | No | 16px (sm/md), 20px (lg) | 8px |

---

## Spacing & Layout

| Property | Value |
|----------|-------|
| Min width | 80px |
| Border radius | `radius.md` 6px |
| Icon gap | 8px |
| Focus ring | 2px white + 2px primary |
| Full width | Optional, fills container |

---

## Typography

| Size | Font | Weight | Letter Spacing |
|------|------|--------|----------------|
| sm/md | 14px | 600 (semibold) | 0 |
| lg | 16px | 600 (semibold) | 0 |

---

## Usage Rules

### Do ✓

- Use one primary button per view/section for the main CTA
- Use clear, action-oriented labels ("Save changes", "Submit form")
- Match button size to context (sm for dense UI, lg for landing pages)
- Use destructive variant for irreversible actions
- Include loading state for async actions

### Don't ✗

- Don't use multiple primary buttons in the same section
- Don't use buttons for navigation (use links)
- Don't truncate or wrap button labels
- Don't use icon-only buttons without tooltip/aria-label
- Don't disable buttons without explaining why

---

## Accessibility

| Requirement | Implementation |
|-------------|----------------|
| Touch target | Minimum 44x44px (use padding if needed) |
| Focus visible | 4px focus ring, meets 3:1 contrast |
| Color contrast | Text meets 4.5:1 ratio |
| Screen reader | Role="button", aria-label for icon-only |
| Disabled state | aria-disabled="true", not removed from DOM |
| Loading state | aria-busy="true", announce to screen reader |

---

## Code Example

```jsx
// Basic usage
<Button variant="primary" size="md">
  Save changes
</Button>

// With icons
<Button variant="secondary" leftIcon={<DownloadIcon />}>
  Download
</Button>

// Destructive
<Button variant="destructive" size="sm">
  Delete account
</Button>

// Loading state
<Button variant="primary" isLoading>
  Saving...
</Button>

// Full width
<Button variant="primary" fullWidth>
  Continue
</Button>

// Disabled with tooltip
<Tooltip content="Complete required fields first">
  <Button variant="primary" disabled>
    Submit
  </Button>
</Tooltip>
```

---

## Related Components

- **IconButton** — Icon-only button (square, needs aria-label)
- **ButtonGroup** — Multiple related buttons in a row
- **Link** — For navigation, not actions

---

## Changelog

| Version | Change |
|---------|--------|
| 0.1.0 | Initial draft |

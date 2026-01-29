# Design System

> Source of truth for UI components, design tokens, and patterns. Used by AI/Replit to generate consistent apps.

## 🎯 Purpose

This repository contains everything needed to generate new applications with a consistent design language:

- **Design Tokens**: Colors, typography, spacing, shadows
- **Component Specs**: Detailed specifications for each UI component
- **Patterns**: Common component combinations and layouts
- **Assets**: Icons and images

## 📁 Structure

```
design-system/
├── tokens/                 # Design tokens (JSON)
│   ├── colors.json
│   ├── typography.json
│   ├── spacing.json
│   ├── shadows.json
│   └── radii.json
│
├── components/             # Component specifications
│   ├── _TEMPLATE.md        # Template for new components
│   ├── buttons/
│   ├── inputs/
│   ├── cards/
│   └── ...
│
├── patterns/               # Reusable component combinations
│   ├── _TEMPLATE.md
│   └── ...
│
└── assets/
    └── icons/
```

## 🤖 For AI/Replit

When generating a new app:

1. **Read `tokens/`** — Use these exact values for colors, fonts, spacing
2. **Read `COMPONENT_INDEX.md`** — See all available components
3. **Read component `spec.md` files** — Follow specifications exactly
4. **Read `patterns/`** — Use these for common UI combinations
5. **Follow the rules** — Each spec contains Do/Don't guidelines

### Quick Reference

| Need | Look Here |
|------|-----------|
| Brand colors | `tokens/colors.json` |
| Font sizes | `tokens/typography.json` |
| Spacing values | `tokens/spacing.json` |
| Button specs | `components/buttons/spec.md` |
| Form layout | `patterns/form-layout.md` |

## 🔄 Workflow

```
Figma (Design) → GitHub (This Repo) → Replit (Build Apps)
```

1. Designers update components in Figma
2. Export tokens + specs to this repo
3. Create PR with screenshots
4. Merge to main
5. AI/Replit uses updated specs for new apps

## 📋 Component Spec Format

Each component has a `spec.md` with:

- **Variants**: Different versions (primary, secondary, etc.)
- **Sizes**: Dimension options
- **States**: Default, hover, active, disabled, etc.
- **Usage Rules**: When and how to use
- **Spacing**: Padding, margins, gaps
- **Do/Don't**: Guidelines and restrictions

## 🏷️ Versioning

We use semantic versioning:

- `MAJOR`: Breaking changes to existing components
- `MINOR`: New components or variants added
- `PATCH`: Bug fixes, documentation updates

Check `CHANGELOG.md` for version history.

## 📝 Contributing

See `CONTRIBUTING.md` for:

- How to add new components
- Export process from Figma
- PR guidelines

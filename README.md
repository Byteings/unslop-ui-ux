# Unslop UI/UX Engineer

A globally available OpenCode skill for eliminating AI-generated design slop and producing professional, production-quality interfaces.

## Overview

**Unslop UI/UX Engineer** combines senior product design, frontend engineering, design systems, and anti-AI-slop principles to transform template-driven interfaces into professionally designed applications.

## Features

- **AI Slop Elimination**: Actively rejects 20+ generic AI design patterns including random gradients, emoji icons, excessive rounded cards, glassmorphism, glowing effects, and generic templates
- **Professional Design Intelligence**: Senior product designer analysis before every implementation (product, users, purpose, hierarchy, actions, visual identity, layout, interactions)
- **Figma MCP Integration**: Inspect Figma frames, components, styles, variables; fall back to `craft-anything` image generation when Figma MCP unavailable
- **Design System**: Consistent CSS tokens for colors, typography, spacing, borders, shadows, iconography, buttons, inputs, animation principles, breakpoints
- **Professional Typography**: Product-appropriate font choices, scaled sizes (xs: 12px to 3xl: 30px), weights 400-600, proper line heights
- **Layout & Composition**: Sidebar + content, split hero, stacked column, grid, table, hero + sections patterns; never force every section into a card
- **Component Quality**: Buttons, navbars, sidebars, dropdowns, modals, tooltips, forms, search, tables, cards, tabs, empty/loading/error states with proper hover/focus/active/disabled/loading states
- **Purposeful Animation**: Subtle motion only; hover transitions, button feedback, page transitions; respects `prefers-reduced-motion`; one easing curve, few durations
- **Responsive Design**: Adapts across desktop/laptop/tablet/mobile; prevents horizontal overflow, broken components, text clipping, overlapping elements, unusable navigation
- **Accessibility**: Semantic HTML, keyboard navigation, visible focus indicators, proper labels, 4.5:1 contrast minimum, ARIA when appropriate, screen reader compatibility, reduced-motion support
- **Frontend Engineering**: Reuse existing code/dependencies, preserve functionality, follow project conventions, modular maintainable code, avoid breaking changes

## Installation

The skill is globally available at:
`~/.config/opencode/skills/unslop-ui-ux/SKILL.md`

No project-specific configuration needed - all OpenCode models and projects can access `@unslop-ui-ux`.

## Usage

```bash
# Create a new interface
@unslop-ui-ux create --product "A task management application for freelancers" --type "web app"

# Redesign an existing interface
@unslop-ui-ux redesign --current "Existing dashboard template" --target "Professional dashboard"

# Improve an existing interface
@unslop-ui-ux improve --target "Current interface to improve"

# Review an implementation
@unslop-ui-ux review --implementation ./src/components
```

## Design Principles

The skill rejects:
- Generic SaaS landing pages
- Purple/blue gradients without design reason
- Random gradient text
- Excessive rounded cards
- Unnecessary glassmorphism
- Overused glowing effects
- Random floating decorative elements
- Emoji as interface icons
- Generic hero sections
- Repetitive card grids
- Unnecessary badges and labels
- Excessive whitespace
- Inconsistent spacing
- Poor typography
- Default-looking buttons
- Identical dashboards
- Unnecessary animations
- Space-filling components
- AI-generated-looking designs

## License

MIT License - see LICENSE file for details.

## Verification

The skill is correctly installed when:
- `opencode skills list` includes `unslop-ui-ux`
- `@unslop-ui-ux` can be used as a skill reference
- Skill is discoverable at global config directory
- Not restricted to one project

## Related Repositories

This skill is complemented by the [unslop-anything](https://github.com/erkamyaman/unslop-anything.git) repository, which contains additional UI/UX engineering skills and utilities:n- **claude/charming-carson-5s0j01** - UI/UX charm and polish enhancementsn- **claude/gallant-einstein-da6nfm** - Design system and token utilitiesn- **claude/nifty-mayer-lr1cx7** - Animation and motion design patternsn- **feat/competitor-gaps** - Competitive analysis and design differentiationn- **feat/style-presets** - Pre-styled component librariesn- **fix-docs-tests-1206** - Documentation and test fixesn- **fix/536-oops-error-all-in-one** - Error handling and debugging utilitiesn- **main** - Core skill maintenance and updatese- **readme-rebuild-1206** - Documentation structure and formattingn- **renovate/actions-checkout-7.x** - Automated dependency updatese

To explore the unslop-anything repository, visit: https://github.com/erkamyaman/unslop-anything.git

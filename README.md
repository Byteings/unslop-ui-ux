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

## Enhanced Reference Integration

This skill integrates with external design reference platforms to accelerate the design intelligence process:

- **Mobbin** — Mobile UI pattern library for iOS and Android design inspiration. Use `@unslop-ui-ux research-mobbin --pattern "<pattern>" --platform "mobile"` to browse proven interaction patterns and avoid anti-patterns.
- **Squarespace Showcase** — Professional template designs for layout composition, typography, and color palette inspiration. Use `@unslop-ui-ux research-squarespace --category "<category>"` to study well-crafted business, portfolio, and ecommerce sites.
- **Figma MCP** — Direct design system inspection when available via `@unslop-ui-ux figma-inspect --project <id> --frame <frame-id>`.
- **craft-anything** — AI-assisted image generation for design concepts and hero visuals when no MCP is available.
- **ddg web search** — General UI/UX research queries via `@unslop-ui-ux websearch --query "<topic>"`.

All reference gathering follows the Unslop Design Reference Intelligence methodology: identify 2-3 key elements, determine their purpose, adapt principles (not copy), maintain design language consistency, and document decisions.

## Related Repositories

This skill is complemented by the [unslop-anything](https://github.com/erkamyaman/unslop-anything.git) repository, which contains additional UI/UX engineering skills and utilities:

- **claude/charming-carson-5s0j01** - UI/UX charm and polish enhancements
- **claude/gallant-einstein-da6nfm** - Design system and token utilities
- **claude/nifty-mayer-lr1cx7** - Animation and motion design patterns
- **feat/competitor-gaps** - Competitive analysis and design differentiation
- **feat/style-presets** - Pre-styled component libraries
- **fix-docs-tests-1206** - Documentation and test fixes
- **fix/536-oops-error-all-in-one** - Error handling and debugging utilities
- **main** - Core skill maintenance and updates
- **readme-rebuild-1206** - Documentation structure and formatting
- **renovate/actions-checkout-7.x** - Automated dependency updates

To explore the unslop-anything repository, visit: https://github.com/erkamyaman/unslop-anything.git
# Circle Euclid Design System (EDS) Primitives

Framework-agnostic design tokens extracted from the EDS | Styles Figma source of truth.
All token names use the canonical Figma variable paths. Values are for the **Default / Light** mode unless noted.

---

## Color Tokens

All color tokens are semantic and mode-aware. The same token name resolves to different hex values depending on the active color mode. Use token names (not raw hex) so themes switch automatically.

- **Circle platform** (Mint, Developer Portal) uses **Default Light** or **Default Dark**
- **Arc** (Arc Portal) uses **Arc Light** or **Arc Dark**

### Default Light (Circle)

The primary mode for Circle platform products.

#### Text

| Token | Hex | Usage |
|-------|-----|-------|
| `text-neutral-strong` | `#282d40` | Primary text, headings |
| `text-neutral` | `#4d4b62` | Secondary text, descriptions |
| `text-neutral-subtle` | `#6b6580` | Tertiary text, captions |
| `text-neutral-subtlest` | `#8a849c` | Placeholder text, disabled |
| `text-interactive` | `#0073c3` | Links, clickable text |
| `text-invert` | `#ffffff` | Text on bold/dark backgrounds |
| `text-success` | `#008339` | Success messages |
| `text-warning` | `#b73700` | Warning messages |
| `text-error` | `#bc0016` | Error messages |
| `text-info` | `#1061a6` | Informational messages |
| `text-severe` | `#66141d` | Severe/critical messages |
| `text-processing` | `#bb1dca` | Processing/in-progress messages |

#### Icon

| Token | Hex |
|-------|-----|
| `text-icon-neutral-strong` | `#4d4b62` |
| `text-icon-neutral` | `#6b6580` |
| `text-icon-interactive` | `#0073c3` |
| `text-icon-primary` | `#1894e8` |
| `text-icon-info` | `#1894e8` |
| `text-icon-success` | `#0b9c4a` |
| `text-icon-warning` | `#ce701a` |
| `text-icon-error` | `#d42c3d` |
| `text-icon-severe` | `#66141d` |
| `text-icon-invert` | `#ffffff` |
| `text-icon-accent-purple` | `#9f72ff` |
| `text-icon-accent-violet` | `#cc4bd9` |
| `text-icon-accent-pink` | `#f05c6b` |
| `text-icon-accent-orange` | `#e46630` |

#### Background

| Token | Hex | Usage |
|-------|-----|-------|
| `bg-surface-primary` | `#ffffff` | Page background |
| `bg-surface-cardandinput` | `#ffffff` | Cards and form inputs |
| `bg-surface-elevated` | `#ffffff` | Elevated surfaces (dark mode differentiator) |
| `bg-neutral-subtle` | `#f9f9fc` | Lightest grey background |
| `bg-neutral` | `#f5f5f8` | Subtle grey backgrounds, sections |
| `bg-neutral-strong` | `#f1f0f5` | Stronger grey background |
| `bg-interactive-subtle` | `#5fbfff00` | Interactive element default (transparent) |
| `bg-interactive-subtle-hovered` | `#5fbfff1a` | Interactive element hover |
| `bg-interactive-subtle-active` | `#5fbfff1a` | Interactive element active variant |
| `bg-interactive-active` | `#5fbfff26` | Interactive element active/pressed |
| `bg-interactive-neutral` | `#11182700` | Neutral interactive default (transparent) |
| `bg-interactive-neutral-hovered` | `#1118270a` | Neutral interactive hover |
| `bg-interactive-neutral-active` | `#1118270f` | Neutral interactive active |
| `bg-interactive-invert-hovered` | `#ffffff1a` | Invert interactive hover (on dark bg) |
| `bg-interactive-invert-active` | `#ffffff33` | Invert interactive active (on dark bg) |
| `bg-info` | `#e1f2ff` | Info banner/badge background |
| `bg-warning` | `#fef3c7` | Warning banner/badge background |
| `bg-success` | `#e2fdf2` | Success banner/badge background |
| `bg-error` | `#ffeaef` | Error banner/badge background |
| `bg-severe` | `#f3e7ee` | Severe/critical background |
| `bg-code` | `#f9f9fc` | Code block background |
| `bg-backdrop` | `#111827b2` | Modal backdrop overlay |

#### Background / Bold

Used for high-contrast surfaces that require inverted (white) text/icons.

| Token | Hex | Usage |
|-------|-----|-------|
| `bg-bold-interactive` | `#0073c3` | Primary buttons, CTAs |
| `bg-bold-interactive-bright` | `#1894e8` | Brighter interactive surfaces |
| `bg-bold-interactive-hovered` | `#1aa3ff` | Primary button hover |
| `bg-bold-neutral` | `#282d40` | Dark surfaces (tooltips, toasts) |
| `bg-bold-neutral-mid` | `#1118274d` | Semi-transparent dark overlay |
| `bg-bold-primary` | `#122d45` | Bold primary surface |
| `bg-bold-success` | `#008339` | Bold success indicator |
| `bg-bold-error` | `#bc0016` | Bold error indicator |
| `bg-bold-error-hovered` | `#d42c3d` | Bold error hover |

#### Background / Accent

Soft tinted backgrounds for categorization or decorative use.

| Token | Hex |
|-------|-----|
| `bg-accent-purple` | `#f6f2ff` |
| `bg-accent-violet` | `#fef5fe` |
| `bg-accent-pink` | `#fff6f8` |
| `bg-accent-orange` | `#fff7ea` |

#### Border

| Token | Hex | Usage |
|-------|-----|-------|
| `border-neutral` | `#1118274d` | Default borders (inputs, cards) |
| `border-neutral-strong` | `#11182780` | Emphasized borders |
| `border-neutral-subtle` | `#1118271a` | Subtle dividers |
| `border-interactive-strong` | `#0073c380` | Active/selected input borders |
| `border-focus` | `#1aa3ff` | Focus ring color |
| `border-focus-error` | `#d42c3d` | Error state focus ring |
| `border-selected-secondary` | `#393b52` | Selected state borders |

#### Gradients

**Selected border gradient** (e.g., selected toggle, nav item):
- Top-right: `#b090f5` (purple)
- Bottom-left: `#5fbfff` (blue)

**Accent secondary background** (subtle branded surface):
- Bottom-left: `#f1ebff` (light purple)
- Top-right: `#e1f2ff` (light blue)

**Bold accent primary background** (branded hero surfaces):
- Bottom-left: `#5fbfff` (blue)
- Mid: `#87a7fa`
- Top-right: `#b090f5` (purple)

#### Code Syntax

| Token | Hex | Usage |
|-------|-----|-------|
| `text-code-operator` | `#000000` | Operators (`=`, `+`, etc.) |
| `text-code-prop` | `#1061a6` | Properties, attributes |
| `text-code-string` | `#bb1dca` | String literals |
| `text-code-number` | `#008339` | Numeric literals |
| `text-code-linenum` | `#8a849c` | Line numbers |

---

### Default Dark (Circle)

Used by Circle consumer-facing products (e.g., USDC Bridge) and as the dark toggle for Circle platform.

| Token | Default Light | Default Dark |
|-------|--------------|--------------|
| `bg-surface-primary` | `#ffffff` | `#171323` |
| `bg-surface-cardandinput` | `#ffffff` | `#111827` |
| `bg-surface-elevated` | `#ffffff` | `#282d40` |
| `bg-neutral` | `#f5f5f8` | `#393b52` |
| `bg-interactive-subtle` | `#5fbfff00` | `#1894e800` |
| `bg-interactive-subtle-hovered` | `#5fbfff1a` | `#1894e833` |
| `bg-interactive-active` | `#5fbfff26` | `#1894e866` |
| `bg-interactive-neutral` | `#11182700` | `#ffffff00` |
| `bg-info` | `#e1f2ff` | `#19354d` |
| `bg-warning` | `#fef3c7` | `#402e26` |
| `bg-success` | `#e2fdf2` | `#1b402b` |
| `bg-error` | `#ffeaef` | `#53151d` |
| `bg-severe` | `#f3e7ee` | `#541c3d` |
| `bg-code` | `#f9f9fc` | `#282d40` |
| `bg-bold-interactive` | `#0073c3` | `#5fbfff` |
| `bg-bold-interactive-hovered` | `#1aa3ff` | `#90d2ff` |
| `bg-bold-neutral` | `#282d40` | `#ffffff` |
| `bg-bold-neutral-mid` | `#1118274d` | `#ffffff66` |
| `bg-bold-success` | `#008339` | `#1ed67d` |
| `bg-bold-error` | `#bc0016` | `#f05c6b` |
| `text-neutral-strong` | `#282d40` | `#ffffff` |
| `text-neutral` | `#4d4b62` | `#f5f5f8` |
| `text-neutral-subtle` | `#6b6580` | `#c7c5d1` |
| `text-neutral-subtlest` | `#8a849c` | `#a7a3b5` |
| `text-interactive` | `#0073c3` | `#90d2ff` |
| `text-invert` | `#ffffff` | `#000000` |
| `text-success` | `#008339` | `#b0f7d3` |
| `text-warning` | `#b73700` | `#ffe27c` |
| `text-error` | `#bc0016` | `#ff9caa` |
| `text-info` | `#1061a6` | `#90d2ff` |
| `text-severe` | `#66141d` | `#f3e7ee` |
| `text-icon-neutral` | `#6b6580` | `#e5e4ed` |
| `text-icon-interactive` | `#0073c3` | `#90d2ff` |
| `text-icon-info` | `#1894e8` | `#5fbfff` |
| `text-icon-success` | `#0b9c4a` | `#62e2a4` |
| `text-icon-warning` | `#ce701a` | `#f8c23a` |
| `text-icon-error` | `#d42c3d` | `#ff9caa` |
| `text-icon-invert` | `#ffffff` | `#000000` |
| `text-icon-accent-purple` | `#9f72ff` | `#9f72ff` |
| `text-icon-accent-violet` | `#cc4bd9` | `#f3acfa` |
| `text-icon-accent-pink` | `#f05c6b` | `#ff6678` |
| `text-icon-accent-orange` | `#e46630` | `#ffa876` |
| `bg-accent-purple` | `#f6f2ff` | `#393b52` |
| `bg-accent-violet` | `#fef5fe` | `#393b52` |
| `bg-accent-pink` | `#fff6f8` | `#393b52` |
| `bg-accent-orange` | `#fff7ea` | `#393b52` |
| `border-neutral` | `#1118274d` | `#ffffff66` |
| `border-neutral-strong` | `#11182780` | `#ffffff80` |
| `border-neutral-subtle` | `#1118271a` | `#ffffff26` |
| `border-interactive-strong` | `#0073c380` | `#5fbfffb2` |
| `border-selected-gradient-top` | `#b090f5` | `#9f72ff` |
| `border-selected-gradient-bottom` | `#5fbfff` | `#1aa3ff` |
| `text-code-operator` | `#000000` | `#ffffff` |
| `text-code-prop` | `#1061a6` | `#90d2ff` |
| `text-code-string` | `#bb1dca` | `#f6c1fb` |
| `text-code-number` | `#008339` | `#b0f7d3` |
| `text-code-linenum` | `#8a849c` | `#c7c5d1` |
| `shadow-subtle` | `#0000000f` | `#00000033` |
| `shadow-mid` | `#0000001a` | `#00000066` |
| `shadow-strong` | `#00000026` | `#00000099` |

---

### Arc Light

Arc Portal light mode. Uses muted blue-grey tones and warm neutrals distinct from Circle's palette.

| Token | Default Light | Arc Light |
|-------|--------------|-----------|
| `bg-surface-primary` | `#ffffff` | `#ffffff` |
| `bg-surface-cardandinput` | `#ffffff` | `#ffffff80` (semi-transparent) |
| `bg-neutral` | `#f5f5f8` | `#f5f5f8` |
| `bg-interactive-subtle` | `#5fbfff00` | `#85b1ed00` |
| `bg-interactive-subtle-hovered` | `#5fbfff1a` | `#85b1ed1a` |
| `bg-interactive-active` | `#5fbfff26` | `#85b1ed33` |
| `bg-info` | `#e1f2ff` | `#e3ecf9` |
| `bg-warning` | `#fef3c7` | `#f4ebc8` |
| `bg-success` | `#e2fdf2` | `#eaf6f1` |
| `bg-error` | `#ffeaef` | `#faf0f1` |
| `bg-code` | `#f9f9fc` | `#e3ecf9` |
| `bg-accent-orange` | `#fff7ea` | `#fbf1e3` |
| `bg-bold-interactive` | `#0073c3` | `#122d45` |
| `bg-bold-interactive-hovered` | `#1aa3ff` | `#1061a6` |
| `bg-bold-success` | `#008339` | `#1a8047` |
| `bg-bold-error` | `#bc0016` | `#ba2b4c` |
| `text-interactive` | `#0073c3` | `#36609a` |
| `text-info` | `#1061a6` | `#284f84` |
| `text-error` | `#bc0016` | `#9b0013` |
| `text-warning` | `#b73700` | `#753418` |
| `text-success` | `#008339` | `#00642b` |
| `text-severe` | `#66141d` | `#9b0013` |
| `text-icon-interactive` | `#0073c3` | `#36609a` |
| `text-icon-info` | `#1894e8` | `#0073c3` |
| `text-icon-success` | `#0b9c4a` | `#269456` |
| `text-code-number` | `#008339` | `#b0f7d3` |
| `border-interactive-strong` | `#0073c380` | `#19354d80` |
| `border-selected-gradient-top` | `#b090f5` | `#8298b7` |
| `border-selected-gradient-bottom` | `#5fbfff` | `#124e81` |

**Arc-specific gradients:**

Arc primary surface gradient (warm neutral background):
- Top: `#f9f9fc`
- Mid: `#fffcf7`
- Bottom: `#fbf7f2`

Arc accent secondary gradient:
- Bottom-left: `#e0e9f0`
- Top-right: `#f9faf3`

Arc bold accent primary gradient:
- Bottom-left: `#253f56`
- Mid: `#4a7bbd`
- Top-right: `#b6b6bd`

---

### Arc Dark

Arc Portal dark mode. Deep navy base with desaturated blue-tinted tokens.

| Token | Default Dark | Arc Dark |
|-------|-------------|----------|
| `bg-surface-primary` | `#171323` | `#0d1b2f` |
| `bg-surface-cardandinput` | `#111827` | `#ffffff0d` (near-transparent) |
| `bg-surface-elevated` | `#282d40` | `#1f2f44` |
| `bg-neutral` | `#393b52` | `#ffffff26` |
| `bg-interactive-subtle` | `#1894e800` | `#85b1ed00` |
| `bg-interactive-subtle-hovered` | `#1894e833` | `#acc6e954` |
| `bg-interactive-active` | `#1894e866` | `#acc6e980` |
| `bg-info` | `#19354d` | `#19354d` |
| `bg-warning` | `#402e26` | `#402e26` |
| `bg-success` | `#1b402b` | `#62e2a433` (semi-transparent) |
| `bg-error` | `#53151d` | `#d42c3d4d` (semi-transparent) |
| `bg-severe` | `#541c3d` | `#c384a933` (semi-transparent) |
| `bg-code` | `#282d40` | `#1f2f44` |
| `bg-bold-interactive` | `#5fbfff` | `#acc6e9` |
| `bg-bold-interactive-hovered` | `#90d2ff` | `#acc6e9` |
| `bg-bold-neutral` | `#ffffff` | `#ffffff` |
| `bg-bold-success` | `#1ed67d` | `#8dd89f` |
| `bg-bold-error` | `#f05c6b` | `#e86d7a` |
| `text-interactive` | `#90d2ff` | `#acc6e9` |
| `text-info` | `#90d2ff` | `#acc6e9` |

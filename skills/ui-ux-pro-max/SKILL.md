---
name: ui-ux-pro-max
description: "Use when the user wants to design or review UI/UX — new pages, components, color schemes, typography, layout, accessibility, animations, forms, navigation, or charts. Also use when the user mentions 'design system', 'UI styles', 'color palette', 'font pairings', 'landing page design', 'dark mode', 'responsive design', 'accessibility review', 'mobile UI', 'UX guidelines', or requests professional interface quality. Use whenever the task will change how a feature looks, feels, moves, or is interacted with."
metadata:
  version: 2.5.0
  source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
---

# UI/UX Pro Max

AI-powered design intelligence with 67 UI styles, 161 color palettes, 57 font pairings, 99 UX guidelines, and 25 chart types across 15+ tech stacks.

## When to Apply

This Skill should be used when the task involves **UI structure, visual design decisions, interaction patterns, or user experience quality control**.

### Must Use

- Designing new pages (Landing Page, Dashboard, Admin, SaaS, Mobile App)
- Creating or refactoring UI components (buttons, modals, forms, tables, charts, etc.)
- Choosing color schemes, typography systems, spacing standards, or layout systems
- Reviewing UI code for user experience, accessibility, or visual consistency
- Implementing navigation structures, animations, or responsive behavior
- Making product-level design decisions (style, information hierarchy, brand expression)
- Improving perceived quality, clarity, or usability of interfaces

### Recommended

- UI looks "not professional enough" but the reason is unclear
- Receiving feedback on usability or experience
- Pre-launch UI quality optimization
- Aligning cross-platform design (Web / iOS / Android)
- Building design systems or reusable component libraries

### Skip

- Pure backend logic development
- Only involving API or database design
- Performance optimization unrelated to the interface
- Infrastructure or DevOps work
- Non-visual scripts or automation tasks

**Decision criteria**: If the task will change how a feature **looks, feels, moves, or is interacted with**, this Skill should be used.

---

## Rule Categories by Priority

| Priority | Category | Impact | Key Checks (Must Have) | Anti-Patterns (Avoid) |
|----------|----------|--------|------------------------|------------------------|
| 1 | Accessibility | CRITICAL | Contrast 4.5:1, Alt text, Keyboard nav, Aria-labels | Removing focus rings, Icon-only buttons without labels |
| 2 | Touch & Interaction | CRITICAL | Min size 44×44px, 8px+ spacing, Loading feedback | Reliance on hover only, Instant state changes (0ms) |
| 3 | Performance | HIGH | WebP/AVIF, Lazy loading, Reserve space (CLS < 0.1) | Layout thrashing, Cumulative Layout Shift |
| 4 | Style Selection | HIGH | Match product type, Consistency, SVG icons (no emoji) | Mixing flat & skeuomorphic randomly, Emoji as icons |
| 5 | Layout & Responsive | HIGH | Mobile-first breakpoints, Viewport meta, No horizontal scroll | Horizontal scroll, Fixed px container widths, Disable zoom |
| 6 | Typography & Color | MEDIUM | Base 16px, Line-height 1.5, Semantic color tokens | Text < 12px body, Gray-on-gray, Raw hex in components |
| 7 | Animation | MEDIUM | Duration 150–300ms, Motion conveys meaning, Spatial continuity | Decorative-only animation, Animating width/height, No reduced-motion |
| 8 | Forms & Feedback | MEDIUM | Visible labels, Error near field, Helper text, Progressive disclosure | Placeholder-only label, Errors only at top, Overwhelm upfront |
| 9 | Navigation Patterns | HIGH | Predictable back, Bottom nav ≤5, Deep linking | Overloaded nav, Broken back behavior, No deep links |
| 10 | Charts & Data | LOW | Legends, Tooltips, Accessible colors | Relying on color alone to convey meaning |

---

## Quick Reference

### 1. Accessibility (CRITICAL)

- `color-contrast` - Minimum 4.5:1 ratio for normal text (large text 3:1)
- `focus-states` - Visible focus rings on interactive elements (2–4px)
- `alt-text` - Descriptive alt text for meaningful images
- `aria-labels` - aria-label for icon-only buttons
- `keyboard-nav` - Tab order matches visual order; full keyboard support
- `form-labels` - Use label with for attribute
- `skip-links` - Skip to main content for keyboard users
- `heading-hierarchy` - Sequential h1→h6, no level skip
- `color-not-only` - Don't convey info by color alone (add icon/text)
- `dynamic-type` - Support system text scaling; avoid truncation as text grows
- `reduced-motion` - Respect prefers-reduced-motion; reduce/disable animations when requested
- `voiceover-sr` - Meaningful accessibilityLabel/accessibilityHint; logical reading order
- `escape-routes` - Provide cancel/back in modals and multi-step flows
- `keyboard-shortcuts` - Preserve system and a11y shortcuts

### 2. Touch & Interaction (CRITICAL)

- `touch-target-size` - Min 44×44pt (Apple) / 48×48dp (Material); extend hit area beyond visual bounds if needed
- `touch-spacing` - Minimum 8px/8dp gap between touch targets
- `hover-vs-tap` - Use click/tap for primary interactions; don't rely on hover alone
- `loading-buttons` - Disable button during async operations; show spinner or progress
- `error-feedback` - Clear error messages near problem
- `cursor-pointer` - Add cursor-pointer to clickable elements (Web)
- `tap-delay` - Use touch-action: manipulation to reduce 300ms delay (Web)
- `standard-gestures` - Use platform standard gestures consistently
- `press-feedback` - Visual feedback on press (ripple/highlight)
- `haptic-feedback` - Use haptic for confirmations; avoid overuse
- `safe-area-awareness` - Keep primary touch targets away from notch and screen edges

### 3. Performance (HIGH)

- `image-optimization` - Use WebP/AVIF, responsive images (srcset/sizes), lazy load non-critical assets
- `image-dimension` - Declare width/height or use aspect-ratio to prevent layout shift (CLS)
- `font-loading` - Use font-display: swap/optional to avoid invisible text (FOIT)
- `lazy-loading` - Lazy load non-hero components via dynamic import / route-level splitting
- `bundle-splitting` - Split code by route/feature to reduce initial load and TTI
- `content-jumping` - Reserve space for async content to avoid layout jumps
- `virtualize-lists` - Virtualize lists with 50+ items
- `progressive-loading` - Use skeleton screens / shimmer instead of long blocking spinners for >1s operations
- `debounce-throttle` - Use debounce/throttle for high-frequency events (scroll, resize, input)

### 4. Style Selection (HIGH)

- `style-match` - Match style to product type
- `consistency` - Use same style across all pages
- `no-emoji-icons` - Use SVG icons (Heroicons, Lucide), not emojis
- `color-palette-from-product` - Choose palette from product/industry
- `effects-match-style` - Shadows, blur, radius aligned with chosen style
- `dark-mode-pairing` - Design light/dark variants together
- `icon-style-consistent` - Use one icon set/visual language across the product
- `primary-action` - Each screen should have only one primary CTA

### 5. Layout & Responsive (HIGH)

- `viewport-meta` - width=device-width initial-scale=1 (never disable zoom)
- `mobile-first` - Design mobile-first, then scale up to tablet and desktop
- `breakpoint-consistency` - Use systematic breakpoints (e.g. 375 / 768 / 1024 / 1440)
- `readable-font-size` - Minimum 16px body text on mobile (avoids iOS auto-zoom)
- `line-length-control` - Mobile 35–60 chars per line; desktop 60–75 chars
- `horizontal-scroll` - No horizontal scroll on mobile
- `spacing-scale` - Use 4pt/8dp incremental spacing system
- `container-width` - Consistent max-width on desktop (max-w-6xl / 7xl)
- `viewport-units` - Prefer min-h-dvh over 100vh on mobile

### 6. Typography & Color (MEDIUM)

- `line-height` - Use 1.5-1.75 for body text
- `line-length` - Limit to 65-75 characters per line
- `font-pairing` - Match heading/body font personalities
- `font-scale` - Consistent type scale (e.g. 12 14 16 18 24 32)
- `contrast-readability` - Darker text on light backgrounds
- `weight-hierarchy` - Bold headings (600–700), Regular body (400), Medium labels (500)
- `color-semantic` - Define semantic color tokens (primary, secondary, error, surface, on-surface)
- `color-dark-mode` - Dark mode uses desaturated / lighter tonal variants, not inverted colors
- `color-accessible-pairs` - Foreground/background pairs must meet 4.5:1 (AA) or 7:1 (AAA)
- `whitespace-balance` - Use whitespace intentionally to group related items

### 7. Animation (MEDIUM)

- `duration-timing` - Use 150–300ms for micro-interactions; complex transitions ≤400ms
- `transform-performance` - Use transform/opacity only; avoid animating width/height/top/left
- `loading-states` - Show skeleton or progress indicator when loading exceeds 300ms
- `easing` - Use ease-out for entering, ease-in for exiting
- `motion-meaning` - Every animation must express a cause-effect relationship
- `spring-physics` - Prefer spring/physics-based curves for natural feel
- `exit-faster-than-enter` - Exit animations shorter than enter (~60–70% of enter duration)
- `interruptible` - Animations must be interruptible; user tap/gesture cancels in-progress animation
- `no-blocking-animation` - Never block user input during an animation

### 8. Forms & Feedback (MEDIUM)

- `input-labels` - Visible label per input (not placeholder-only)
- `error-placement` - Show error below the related field
- `submit-feedback` - Loading then success/error state on submit
- `required-indicators` - Mark required fields (e.g. asterisk)
- `empty-states` - Helpful message and action when no content
- `toast-dismiss` - Auto-dismiss toasts in 3-5s
- `confirmation-dialogs` - Confirm before destructive actions
- `progressive-disclosure` - Reveal complex options progressively; don't overwhelm users upfront
- `inline-validation` - Validate on blur (not keystroke); show error only after user finishes input
- `input-type-keyboard` - Use semantic input types (email, tel, number) to trigger correct mobile keyboard
- `undo-support` - Allow undo for destructive or bulk actions
- `error-clarity` - Error messages must state cause + how to fix (not just "Invalid input")
- `focus-management` - After submit error, auto-focus the first invalid field

### 9. Navigation Patterns (HIGH)

- `bottom-nav-limit` - Bottom navigation max 5 items; use labels with icons
- `drawer-usage` - Use drawer/sidebar for secondary navigation, not primary actions
- `back-behavior` - Back navigation must be predictable and consistent; preserve scroll/state
- `deep-linking` - All key screens must be reachable via deep link / URL
- `nav-label-icon` - Navigation items must have both icon and text label
- `nav-state-active` - Current location must be visually highlighted in navigation
- `modal-escape` - Modals and sheets must offer a clear close/dismiss affordance
- `state-preservation` - Navigating back must restore previous scroll position, filter state, and input
- `adaptive-navigation` - Large screens (≥1024px) prefer sidebar; small screens use bottom/top nav
- `navigation-consistency` - Navigation placement must stay the same across all pages

### 10. Charts & Data (LOW)

- `chart-type` - Match chart type to data type (trend → line, comparison → bar, proportion → pie/donut)
- `color-guidance` - Use accessible color palettes; avoid red/green only pairs for colorblind users
- `data-table` - Provide table alternative for accessibility
- `legend-visible` - Always show legend; position near the chart
- `tooltip-on-interact` - Provide tooltips/data labels on hover (Web) or tap (mobile) showing exact values
- `axis-labels` - Label axes with units and readable scale
- `responsive-chart` - Charts must reflow or simplify on small screens
- `empty-data-state` - Show meaningful empty state when no data exists
- `no-pie-overuse` - Avoid pie/donut for >5 categories; switch to bar chart for clarity
- `contrast-data` - Data lines/bars vs background ≥3:1; data text labels ≥4.5:1

---

## Design System Generation Workflow

### Step 1: Analyze User Requirements

Extract key information:
- **Product type**: Entertainment, Tool, Productivity, E-commerce, SaaS, Healthcare, etc.
- **Target audience**: Consumer, B2B, specific demographics
- **Style keywords**: minimal, playful, vibrant, dark mode, content-first, corporate, etc.
- **Tech stack**: React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, etc.

### Step 2: Generate Design System Recommendations

Provide a complete design system including:

```
Design System: [Project Name]
─────────────────────────────
Product Pattern: [e.g., SaaS Tool — Dashboard-first, Feature-driven]
UI Style:        [e.g., Modern Flat with subtle depth]
Color Palette:   [Primary / Secondary / Accent / Neutral / Semantic tokens]
Typography:      [Heading font + Body font + Scale]
Spacing System:  [Base unit and scale]
Effects:         [Border radius, shadows, blur levels]
Anti-patterns:   [What to avoid for this product type]
```

### Step 3: Domain-Specific Guidance

Apply guidance based on the specific need:

| Need | Apply These Rules |
|------|-------------------|
| New landing page | §4 Style Selection + §5 Layout + §6 Typography |
| Component library | §4 Style + §1 Accessibility + §2 Touch |
| Performance audit | §3 Performance checklist |
| Accessibility audit | §1 Accessibility checklist |
| Animation system | §7 Animation guidelines |
| Form design | §8 Forms & Feedback |
| Navigation design | §9 Navigation Patterns |
| Dashboard/charts | §10 Charts & Data |

### Step 4: Pre-Delivery Checklist

Before delivering UI code, verify:

**Visual Quality**
- [ ] No emojis used as icons (use SVG instead)
- [ ] All icons from a consistent icon family and style
- [ ] Semantic theme tokens used consistently (no hardcoded per-screen colors)

**Interaction**
- [ ] All tappable elements provide clear pressed feedback
- [ ] Touch targets meet minimum size (≥44×44pt iOS, ≥48×48dp Android)
- [ ] Micro-interaction timing in the 150–300ms range
- [ ] Disabled states are visually clear and non-interactive

**Light/Dark Mode**
- [ ] Primary text contrast ≥4.5:1 in both light and dark mode
- [ ] Both themes tested before delivery

**Layout**
- [ ] Safe areas respected for headers, tab bars, and bottom CTA bars
- [ ] Verified on small phone, large phone, and tablet (portrait + landscape)
- [ ] 4/8dp spacing rhythm maintained across component, section, and page levels

**Accessibility**
- [ ] All meaningful images/icons have accessibility labels
- [ ] Color is not the only indicator
- [ ] Reduced motion and dynamic text size supported

---

## Common Professional UI Mistakes

| Issue | Correct Approach | Avoid |
|-------|-----------------|-------|
| **Emoji as icons** | Use SVG icons (Heroicons, Lucide, Phosphor) | 🎨 🚀 ⚙️ as navigation/UI controls |
| **Inconsistent icon strokes** | Use one icon set with consistent stroke width | Mixing thick/thin stroke styles |
| **Weak dark mode contrast** | Test contrast ratio separately in dark mode | Assuming light mode values work in dark |
| **Missing touch feedback** | Visual feedback on press within 80–150ms | No visual response on tap |
| **Placeholder-only labels** | Always use visible labels; placeholder is hint text | Input fields with only placeholder text |
| **Inconsistent spacing** | Use 4/8dp rhythm throughout | Random spacing increments with no system |
| **Color-only meaning** | Always add icon or text alongside color indicators | Error state shown only by red color |
| **Missing empty states** | Design and implement empty states for all data views | Blank or broken UI when no data exists |
| **Horizontal scroll on mobile** | Test all viewports; use responsive layouts | Content wider than viewport on small screens |
| **No loading states** | Skeleton screens or spinners for >300ms operations | Blank content during data loading |

---

## Platform-Specific Notes

### Web (React, Next.js, Vue, Svelte)
- Use `font-display: swap` for web fonts
- Implement `prefers-reduced-motion` media query
- Use semantic HTML5 elements
- Ensure keyboard navigation works throughout
- Test with screen readers (NVDA, VoiceOver)

### iOS (SwiftUI, React Native)
- Follow Apple HIG: bottom tab bar for top-level nav
- Support Dynamic Type for text scaling
- Respect safe areas (notch, Dynamic Island, home indicator)
- Use native haptic feedback
- Support swipe-back gesture

### Android (Jetpack Compose, React Native)
- Follow Material Design 3 guidelines
- Use Material You color system
- Support predictive back gesture
- Implement proper navigation back stack
- Use Material typography scale

### React Native (Cross-platform)
- Test on both iOS and Android devices
- Use platform-adaptive navigation patterns
- Handle keyboard avoidance properly
- Test with accessibility features enabled on both platforms

---

## Related Skills

- **copywriting**: For landing page and UI copy quality
- **page-cro**: For conversion rate optimization of landing pages
- **onboarding-cro**: For optimizing onboarding UI flows
- **form-cro**: For form conversion optimization

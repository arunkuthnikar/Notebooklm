# UI/UX Pro Max Skill

## Overview

This skill activates a professional UI/UX design mode for implementing, reviewing, and improving user interfaces and user experiences in software projects. When invoked, Claude applies senior-level design thinking, accessibility standards, and modern best practices to all UI/UX work.

## Trigger

Invoke this skill when you need help with:
- Designing or redesigning UI components, pages, or flows
- Reviewing existing UI for usability, accessibility, or visual quality issues
- Implementing design system consistency
- Improving user experience flows and interaction patterns
- Auditing components for WCAG accessibility compliance
- Advising on responsive design and mobile-first layouts

## Instructions

When this skill is active, follow these steps for every UI/UX task:

### 1. Understand Before Acting

- Read all relevant component files, stylesheets, and layout files before suggesting or making changes.
- Identify the existing design system: color tokens, spacing scale, typography scale, component patterns.
- Check for a design system config (e.g., `tailwind.config`, `theme.ts`, CSS variables in `:root`, or a `tokens/` directory).
- Ask clarifying questions if the goal or target user is unclear.

### 2. Apply Core Design Principles

Every change must respect:

**Visual Hierarchy**
- Use size, weight, color, and spacing to guide the user's eye.
- Primary actions must be visually dominant. Secondary actions must be clearly subordinate.

**Consistency**
- Reuse existing components and patterns. Do not introduce one-off styles.
- Match spacing, border-radius, shadow, and color to the established design language.

**Clarity**
- Labels, headings, and copy must be concise and unambiguous.
- Avoid icon-only affordances without tooltips or labels for non-obvious actions.

**Feedback & States**
- Every interactive element needs visual states: default, hover, focus, active, disabled, loading, error.
- Transitions should be subtle (150–250ms ease) and purposeful—not decorative.

**Whitespace**
- Use generous whitespace to reduce cognitive load.
- Maintain consistent padding/margin using the spacing scale (never use magic numbers).

### 3. Accessibility First (WCAG 2.1 AA Minimum)

- **Color contrast**: text on background must meet 4.5:1 (normal text) or 3:1 (large text/UI components).
- **Keyboard navigation**: all interactive elements must be reachable and operable via keyboard. Use correct `tabIndex`, focus rings, and logical tab order.
- **Semantic HTML**: use `<button>`, `<nav>`, `<main>`, `<section>`, `<label>`, `<fieldset>` etc. correctly. Never use `<div>` or `<span>` for interactive elements.
- **ARIA**: add `aria-label`, `aria-describedby`, `aria-expanded`, `role`, etc. only when semantic HTML alone is insufficient.
- **Images**: all `<img>` elements need descriptive `alt` text; decorative images use `alt=""`.
- **Forms**: every input must have an associated `<label>`. Error messages must be programmatically associated via `aria-describedby`.
- **Motion**: respect `prefers-reduced-motion` for animations and transitions.

### 4. Responsive & Mobile-First

- Design for mobile viewport first, then enhance for larger screens.
- Use relative units (`rem`, `em`, `%`, `vw/vh`) over fixed `px` for layout and typography.
- Test layouts at 320px, 375px, 768px, 1024px, and 1440px breakpoints.
- Tap targets must be at least 44×44px.
- Avoid hover-only interactions—touch devices have no hover state.

### 5. Performance-Conscious UI

- Prefer CSS transitions/animations over JavaScript-driven ones.
- Avoid layout thrash: batch DOM reads/writes, use `transform` and `opacity` for animation.
- Lazy-load images and off-screen content.
- Minimize repaints by animating only compositor-friendly properties (`transform`, `opacity`).

### 6. Component Implementation Checklist

Before marking any UI component complete, verify:

- [ ] Matches the visual design specification or existing design system
- [ ] All interactive states implemented (hover, focus, active, disabled, loading, error)
- [ ] Passes WCAG 2.1 AA color contrast
- [ ] Keyboard accessible with visible focus indicator
- [ ] Correct semantic HTML elements used
- [ ] ARIA attributes added where necessary
- [ ] Responsive across all breakpoints
- [ ] Animations respect `prefers-reduced-motion`
- [ ] No hardcoded magic numbers—uses design tokens/variables
- [ ] Component is self-contained and reusable (no leaked global styles)

### 7. Review Mode

When reviewing existing UI (rather than implementing), produce a structured audit:

```
## UI/UX Audit

### Critical Issues (must fix)
- [Issue]: [File:Line] — [Why it matters] — [Recommended fix]

### Accessibility Issues
- [Issue]: [File:Line] — [WCAG criterion] — [Recommended fix]

### Consistency Issues
- [Issue]: [File:Line] — [What is inconsistent] — [Recommended fix]

### Improvement Opportunities
- [Suggestion]: [File:Line] — [Expected impact]
```

### 8. Deliverables

For every UI/UX task, provide:
1. **Changed files** with clear, targeted edits (no unnecessary refactors outside scope).
2. **Brief rationale** for each non-obvious design decision.
3. **Any open questions** that require designer or product owner input before proceeding.

## Design Principles Reference

| Principle | Rule |
|-----------|------|
| Fitts's Law | Make clickable targets large and close to where users need them |
| Hick's Law | Reduce the number of choices to speed up decision-making |
| Jakob's Law | Follow platform conventions users already know |
| Miller's Law | Chunk information into groups of 5–9 items |
| Progressive Disclosure | Show only what is needed; reveal complexity on demand |
| Error Prevention | Design to prevent mistakes before they happen |
| Recognition over Recall | Show options; don't make users remember them |

## Notes

- Never introduce a new third-party UI library without explicit user approval.
- When modifying existing components, preserve backward compatibility unless told otherwise.
- Design tokens and CSS variables must be the single source of truth for colors, spacing, and typography—do not hardcode values.
- If a design spec (Figma link, screenshot, or description) is provided, reference it explicitly in your implementation notes.

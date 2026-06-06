---
name: Syntactic Velocity
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45474c'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#75777d'
  outline-variant: '#c5c6cd'
  surface-tint: '#545f73'
  primary: '#091426'
  on-primary: '#ffffff'
  primary-container: '#1e293b'
  on-primary-container: '#8590a6'
  inverse-primary: '#bcc7de'
  secondary: '#4b41e1'
  on-secondary: '#ffffff'
  secondary-container: '#645efb'
  on-secondary-container: '#fffbff'
  tertiary: '#111516'
  on-tertiary: '#ffffff'
  tertiary-container: '#26292b'
  on-tertiary-container: '#8d9092'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e3fb'
  primary-fixed-dim: '#bcc7de'
  on-primary-fixed: '#111c2d'
  on-primary-fixed-variant: '#3c475a'
  secondary-fixed: '#e2dfff'
  secondary-fixed-dim: '#c3c0ff'
  on-secondary-fixed: '#0f0069'
  on-secondary-fixed-variant: '#3323cc'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  code-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  2xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style
The design system is engineered for a high-potential Computer Science student, balancing academic rigor with modern engineering aesthetics. The personality is **Professional, Ambitious, and Tech-Savvy**, aiming to evoke a sense of precision, reliability, and forward-thinking logic.

The visual style is **Corporate / Modern** with a lean toward **Minimalism**. It prioritizes clarity through generous whitespace and a strict adherence to a grid, reflecting the structured nature of software development. Visual interest is generated through high-contrast accents and subtle geometric details rather than decorative fluff. The UI should feel like a premium IDE or a sophisticated developer tool: efficient, focused, and powerful.

## Colors
This design system utilizes a sophisticated, high-contrast palette to ensure professional readability and clear hierarchy.

*   **Primary (Deep Slate Blue - #1E293B):** Used for headlines, primary navigation, and high-emphasis text. It provides the "grounded" feel of a professional environment.
*   **Accent (Electric Indigo - #4F46E5):** Reserved for Call-to-Action (CTA) elements, links, active states, and focus indicators. This color represents the "energy" of innovation.
*   **Background (Soft Gray - #F8FAFC):** The foundational canvas for the site, reducing eye strain compared to pure white while maintaining a clean look.
*   **Surface (White - #FFFFFF):** Used for cards, containers, and input fields to create "lift" against the soft gray background.
*   **Neutral (Slate Gray - #64748B):** Used for secondary body text and metadata to create a clear typographic hierarchy.

## Typography
The system uses **Inter** for its exceptional legibility and neutral, systematic appearance. For technical details, labels, and small data points, **Geist** is introduced to provide a developer-centric, monospaced feel that reinforces the Computer Science background.

*   **Headlines:** Heavy weights (Bold/ExtraBold) with slight negative letter-spacing to create a compact, modern impact.
*   **Body:** Regular weights with ample line height to ensure long-form project descriptions remain readable.
*   **Labels/Technical:** Monospaced or near-monospaced fonts for tags (languages, frameworks) to give an "editor" vibe.

## Layout & Spacing
The layout follows a **Fluid Grid** system based on an 8px spacing rhythm. 

*   **Desktop:** 12-column grid with a 1200px max-width. Margins are set to 48px to give content room to breathe.
*   **Tablet:** 8-column grid with 24px gutters and margins.
*   **Mobile:** 4-column grid with 16px margins. 

Vertical rhythm is prioritized, using `2xl` (80px) spacing between major sections to emphasize the "clean" and "tech-forward" aesthetic. Cards and components use `lg` (24px) internal padding.

## Elevation & Depth
Depth is communicated through **Tonal Layers** and **Low-contrast outlines** rather than heavy shadows, maintaining a "flat-plus" modern look.

*   **Level 0 (Base):** Background color (#F8FAFC).
*   **Level 1 (Cards):** White surface (#FFFFFF) with a 1px solid border (#E2E8F0). No shadow.
*   **Level 2 (Hover/Interaction):** White surface with a very soft, diffused ambient shadow (0px 10px 15px -3px rgba(30, 41, 59, 0.05)) and a border color shift to the Accent color (#4F46E5).
*   **Overlay:** For modals or menus, a backdrop blur (8px) is applied to the background to maintain context without visual clutter.

## Shapes
The design system adopts a **Soft** shape language. This ensures the UI feels modern and approachable while the relatively small radius maintains a crisp, "engineered" precision.

*   **Standard Elements (Buttons, Inputs):** 0.25rem (4px) corner radius.
*   **Large Elements (Cards, Containers):** 0.5rem (8px) corner radius.
*   **Interactive Tags:** 0.75rem (12px) for a slightly softer, "pill-lite" feel.

## Components
This design system requires components that reflect a precise, logic-driven approach:

*   **Buttons:** Primary buttons use a solid Electric Indigo fill with white text. Ghost buttons use a 1px border of the Primary Slate and are used for secondary actions. State changes (hover/active) should be snappy (150ms transitions).
*   **Cards:** Project cards should feature a subtle geometric pattern overlay in the header or a high-contrast code snippet preview. Content is separated by clear 1px dividers.
*   **Chips/Tags:** Used for "Tech Stack" items. They should have a light slate background and monospaced Geist typography to resemble terminal badges.
*   **Input Fields:** Crisp 1px borders that transition to Electric Indigo on focus. Labels are always visible above the field in `label-md` style.
*   **Lists:** Activity or Experience lists use a vertical line "timeline" motif in Slate 200, with Indigo dots for active/current milestones.
*   **Code Blocks:** For a CS portfolio, custom code blocks with syntax highlighting (preferring a Slate/Indigo theme) are essential for showcasing snippets.
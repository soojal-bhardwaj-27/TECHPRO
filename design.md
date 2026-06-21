---
name: TechAssist Pro
colors:
  surface: '#fcf8fa'
  surface-dim: '#dcd9db'
  surface-bright: '#fcf8fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f5'
  surface-container: '#f0edef'
  surface-container-high: '#eae7e9'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#45464d'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#9d4300'
  on-secondary: '#ffffff'
  secondary-container: '#fd761a'
  on-secondary-container: '#5c2400'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#001a42'
  on-tertiary-container: '#3980f4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb690'
  on-secondary-fixed: '#341100'
  on-secondary-fixed-variant: '#783200'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#fcf8fa'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
typography:
  headline-xl:
    fontFamily: Poppins
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Poppins
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Poppins
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Poppins
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style
The design system embodies a premium, enterprise-grade aesthetic that balances technical authority with seamless approachability. Inspired by the precision of modern SaaS leaders, the interface prioritizes clarity, performance, and trust. 

The style is a sophisticated blend of **Modern Corporate** and **Glassmorphism**. It utilizes high-fidelity depth markers—such as subtle backdrop blurs and micro-interactions—to guide the user through complex technical workflows. The visual narrative is one of "Invisible Power": a robust, reliable infrastructure presented through a light, airy, and hyper-clean interface.

## Colors
The palette is rooted in a deep, authoritative **Dark Navy** (#0F172A) used for primary branding and high-level navigation. **Secondary Orange** (#F97316) serves as the catalyst for action, reserved for primary conversion points and critical alerts.

**Accent Blue** (#3B82F6) is used for systematic feedback, links, and secondary interactive elements, providing a technical contrast to the navy. The background architecture relies on a "White-on-Slate" approach, using **White** for elevated cards and **Light Gray** (#F8FAFC) for base canvas layers to provide subtle contrast without visual noise.

## Typography
This design system utilizes a dual-typeface strategy to differentiate brand presence from functional utility. **Poppins** is used for headings to provide a friendly yet geometric and professional character. **Inter** is the workhorse for all UI elements, body copy, and data, chosen for its exceptional legibility and systematic feel.

Tighten letter-spacing on larger headlines to maintain a "premium editorial" look. For body text, ensure line-height is generous (1.5x+) to facilitate scanning of technical documentation.

## Layout & Spacing
The layout follows a **Fluid Grid** model within a maximum container width of 1280px. A strict 8px spacing scale (8, 16, 24, 32, 48, 64, 80) governs all margins and paddings to ensure mathematical harmony.

- **Desktop:** 12-column grid with 24px gutters.
- **Tablet:** 8-column grid with 20px gutters.
- **Mobile:** 4-column grid with 16px gutters.

Use "Negative Space as a Feature"—ensure large sections of technical content are broken up by significant vertical margins (64px+) to prevent cognitive overload.

## Elevation & Depth
Depth is created through **Glassmorphism** and multi-layered shadows. 
- **Surface Level:** The base canvas is Light Gray (#F8FAFC).
- **Component Level:** Floating cards use pure White (#FFFFFF) with a very soft, large-radius shadow (0px 10px 30px rgba(15, 23, 42, 0.05)).
- **Overlay Level:** Modals and dropdowns utilize a "Frosted Glass" effect: Background Blur (20px) combined with a semi-transparent white fill (rgba(255, 255, 255, 0.8)) and a 1px solid border (rgba(255, 255, 255, 0.5)) to simulate a physical edge.

## Shapes
The shape language is defined by oversized, generous curves that soften the "technical" nature of the product. The standard radius for primary containers and cards is **24px**. Buttons and input fields use a consistent **8px** (Soft) or **12px** (Rounded) radius depending on their prominence. These rounded forms should be paired with crisp internal alignment to maintain a professional, structured feel.

## Components
- **Buttons:** Primary buttons use the Secondary Orange (#F97316) with white text. Secondary buttons use a Ghost style (Accent Blue border and text). All buttons feature a 150ms transition on hover, subtly increasing shadow depth.
- **Input Fields:** Use a subtle Light Gray fill with a 1px border. On focus, the border transitions to Accent Blue with a soft blue outer glow (3px spread).
- **Cards:** Defined by the 24px corner radius. Include a 1px border in a slightly darker gray than the background to ensure definition on white surfaces.
- **Chips/Badges:** Small, rounded (100px) elements with low-opacity background tints of their respective status colors (e.g., Success = Green tint, Pending = Blue tint).
- **Status Indicators:** Use "Glow" effects for live technical statuses (e.g., a pulsing green dot for "System Online").
- **Navigation:** The top-tier navigation should be a persistent "Glass" bar that blurs the content behind it as the user scrolls.

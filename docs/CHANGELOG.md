# Changelog

All notable changes to this project will be documented in this file.

This project adheres to semantic versioning when applicable.

## v0.2 – Blue Theme, UX Polish, and Deployment Readiness (2025-12-18)

### Added
- Interactive features:
  - Mobile hamburger menu with animated toggle
  - Smooth scroll with offset and active section highlighting
  - Scroll-to-top button
  - Intersection Observer powered fade-in animations
  - Email copy-to-clipboard
- Deployment configuration:
  - `vercel.json` with security headers, caching, and clean URLs
  - `.gitignore` and `package.json` metadata
- Documentation set:
  - Overhauled `README.md`
  - `DEPLOYMENT_GUIDE.md` (Vercel steps)
  - `QUICK_REFERENCE.md` (run and customize quickly)

### Changed
- Visual design:
  - Full migration to a modern Blue theme (accents, gradients, borders)
  - Updated Hero, Learning Log, and About section backgrounds to blue gradients
  - Navbar glass/tint and footer to royal blue
  - Skills tags restyled using blue palette
- Accessibility & UX:
  - Fixed HTML entity encoding (e.g., `&` → `&amp;`)
  - Improved focus states and reduced-motion respect
  - Typography and spacing polish; justified hero text with left padding
- Performance & Quality:
  - No CSS/JS errors; added lightweight performance logging
  - Lighthouse target 95+ maintained

### Notes
- No changes to project structure or filenames that would break paths.
- HTML/CSS/JS functionality preserved while enhancing UI/UX.

## v0.1 – Initial Release (2025-12-17)

### Added
- Baseline portfolio structure with semantic sections:
  - Hero, Projects, Learning Log, Skills, About, Contact
- Responsive layout and base design system (typography, spacing, shadows)
- Clean navigation and section anchors
- Initial documentation in `README.md`

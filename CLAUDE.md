# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Portfolio web moderno y responsivo para Facundo Álvarez, Full Stack Developer. React 18 + TypeScript + Tailwind CSS con animaciones Framer Motion.

## Development Commands

```bash
# Development
npm run dev          # Start dev server (http://localhost:3000)

# Build & Deploy
npm run build        # TypeScript compilation + Vite build
npm run preview      # Preview production build locally
npm run start        # Start production server (Railway)

# Code Quality
npm run lint         # Run ESLint (TypeScript + React rules)
```

## Architecture & Structure

### Component Organization

```
src/
├── components/
│   ├── ui/              # Base components (Button, Card, Badge, Progress)
│   ├── layout/          # Header, Footer
│   └── sections/        # Page sections (Hero, About, Experience, Projects, Skills, Contact)
├── data/                # Centralized data source (personalInfo, projects, experiences, skills)
├── hooks/               # Custom React hooks
├── types/               # TypeScript interfaces
└── utils/               # Helper functions
```

### Key Architectural Patterns

**1. Centralized Data Management**
- All portfolio content lives in `src/data/index.ts`
- Modify this file to update personal info, projects, experiences, or skills
- Data is typed with interfaces from `src/types/index.ts`

**2. Path Aliasing**
- `@/` maps to `./src` (configured in vite.config.ts)
- Always use path aliases: `import { Button } from '@/components/ui/Button'`

**3. Styling System**
- Tailwind CSS with custom theme extensions in `tailwind.config.js`
- CSS variables for theming (defined in `src/index.css`)
- `cn()` utility (`src/utils/cn.ts`) for conditional class merging using clsx + tailwind-merge
- Custom animations: `fade-in`, `slide-in`, `accordion-down`, `accordion-up`

**4. Component Patterns**
- UI components follow Radix UI patterns for accessibility
- Section components are self-contained and use Framer Motion for animations
- All components use TypeScript with strict typing

**5. Custom Hooks** (`src/hooks/index.ts`)
- `useScrollPosition()`: Track window scroll position (throttled at 60fps)
- `useActiveSection()`: Detect which section is currently visible
- `useIntersectionObserver()`: Trigger animations on scroll
- `useLocalStorage()`: Persist data to localStorage with type safety
- `useMediaQuery()`: Responsive behavior based on media queries

**6. Utility Functions** (`src/utils/helpers.ts`)
- `scrollToSection()`: Smooth scroll with header offset (80px)
- `downloadCV()`: Trigger CV download
- `copyToClipboard()`: Copy text to clipboard
- `getSkillColor()`: Map skill level (1-5) to color
- `filterProjectsByCategory()`: Filter projects by category
- `validateEmail()`: Email validation
- `debounce()` / `throttle()`: Performance optimization

## Important Technical Details

### TypeScript Configuration
- Strict mode enabled
- Path aliases configured in `tsconfig.json` and `vite.config.ts`
- All types defined in `src/types/index.ts`

### ESLint Rules
- Standard TypeScript + React configuration
- React hooks validation enabled
- Unused variables generate warnings (not errors)
- React imports not required in JSX (React 17+ transform)

### Deployment Configuration
- **Railway**: Uses `railway.toml` with `npm run preview` command
- **Vite Preview**: Configured for dynamic PORT env variable, host 0.0.0.0
- Allowed hosts configured for Railway domain in `vite.config.ts:20-24`

### Animation & Performance
- Framer Motion used for section animations
- Scroll handlers throttled to ~60fps (16ms)
- Lazy loading strategy for images and sections
- Bundle optimized with Vite's tree-shaking

## Data Modification Guidelines

To update portfolio content:

1. **Personal Information**: Edit `personalInfo` object in `src/data/index.ts`
2. **Projects**: Modify `projects` array - includes title, description, technologies, URLs, category, status
3. **Experience**: Update `experiences` array - company, position, period, achievements
4. **Skills**: Edit `skills` array - name, level (1-5), category
5. **Education**: Modify `education` array

All data structures are strictly typed. Check `src/types/index.ts` for interface definitions.

## Styling & Theme Customization

- **Colors**: CSS variables in `src/index.css` (HSL values)
- **Theme Extension**: `tailwind.config.js` extends with custom colors, animations
- **Responsive Breakpoints**: Default Tailwind + custom 2xl: 1400px
- **Dark Mode**: Configured but not currently implemented (class-based strategy ready)

## Common Development Patterns

### Adding a New Section
1. Create component in `src/components/sections/`
2. Import in `App.tsx` and add to main content
3. Add section ID for smooth scrolling
4. Update `useActiveSection` hook in Header if needed

### Adding a New UI Component
1. Create in `src/components/ui/`
2. Use `cn()` utility for class merging
3. Follow existing patterns (forwardRef, className prop)
4. Export with named export

### Modifying Animations
- Framer Motion variants defined inline in section components
- Tailwind keyframes in `tailwind.config.js:60-76`
- Animation classes in `tailwind.config.js:78-83`

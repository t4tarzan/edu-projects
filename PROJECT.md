# Educational Web Apps Project

## Overview
A collection of interactive, chapter-based educational web applications covering various STEM subjects. Each application is self-contained, deployable, and focuses on visualizing complex concepts through interactive SVG animations and JavaScript.

## Project Structure

### Repository Organization
- One GitHub organization (`YourName-Edu`)
- Separate repositories for each subject area (e.g., `physics-demos`, `math-visualizations`)
- Shared component library (`edu-components`)

### Individual Project Structure
```
subject-demo/
├── public/            # Static assets (images, SVGs, etc.)
├── src/
│   ├── components/    # Reusable React components
│   ├── chapters/      # Individual chapter components
│   ├── animations/    # SVG/Canvas animations
│   ├── hooks/         # Custom React hooks
│   ├── lib/           # Utility functions
│   ├── styles/        # Module-specific styles
│   └── pages/         # Next.js pages
├── .github/           # GitHub Actions workflows
├── public/            # Public assets
├── tests/             # Test files
├── .eslintrc.json     # ESLint config
├── .gitignore
├── next.config.js
├── package.json
└── README.md
```

## Tech Stack

### Core Technologies
- **Framework**: Next.js 13+ (App Router)
- **Styling**: TailwindCSS + CSS Modules
- **Animations**: Framer Motion + SVG.js
- **State Management**: React Context + useReducer
- **Testing**: Jest + React Testing Library
- **Linting/Formatting**: ESLint + Prettier

### Development Tools
- **Version Control**: GitHub
- **CI/CD**: GitHub Actions
- **Package Manager**: pnpm (faster, disk-efficient)
- **Deployment**: Vercel (for automatic previews)

## Development Workflow

### Getting Started
1. Create a new repository from the template
2. Clone the repository
3. Install dependencies: `pnpm install`
4. Run development server: `pnpm dev`
5. Open [http://localhost:3000](http://localhost:3000)

### Branch Strategy
- `main`: Production-ready code
- `develop`: Integration branch
- `feature/*`: New features
- `fix/*`: Bug fixes
- `chore/*`: Maintenance tasks

### Commit Message Convention
```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

## Deployment

### Staging
- Automatic preview deployments on each PR
- Accessible via Vercel preview URLs

### Production
- Automatic deployment on push to `main`
- Accessible via `[subject].yourdomain.com`

## Documentation

### Required Documentation
1. **Project Setup**: Installation and configuration
2. **Development Guide**: How to add new chapters/components
3. **Animation Guide**: Creating and using animations
4. **Deployment Guide**: CI/CD pipeline details
5. **Contributing**: Guidelines for contributors

## Quality Standards

### Code Quality
- ESLint for static analysis
- Prettier for code formatting
- TypeScript strict mode enabled
- 80%+ test coverage required

### Performance
- Lighthouse score > 90
- Optimized assets
- Code splitting
- Lazy loading

## Maintenance

### Versioning
- Semantic Versioning 2.0.0
- Changelog maintained in CHANGELOG.md

### Dependencies
- Weekly dependency updates using Dependabot
- Security vulnerability monitoring

## License
MIT License - See LICENSE file for details

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static portfolio showcase website for the Advocacy AI Enablement Workshop, displaying 11 AI-enabled projects built by workshop participants. It's a pure frontend application using vanilla HTML, CSS, and JavaScript with no build system or dependencies.

## Architecture

### Core Structure
- **index.html**: Single-page application containing all project cards with semantic HTML structure
- **styles.css**: Modern CSS with glassmorphism effects, responsive grid layout, and smooth animations
- **script.js**: Vanilla JavaScript handling filtering, search, animations, and interactive features

### Key Features
- Portfolio filtering by category (Observability, Monitoring, Research, Experimental)
- Real-time search across project titles, developers, and descriptions
- Smooth animations using CSS transforms and Intersection Observer API
- Responsive design with mobile-first approach
- Accessibility features including keyboard navigation (Escape key resets filters)

### Data Structure
Projects are hardcoded in the HTML with data attributes:
- `data-category`: Used for filtering (observability, monitoring, research, experimental)
- Each project card contains: title, developer, description, tech tags, and demo link

## Development Commands

This project has no build system or package manager. Development is done by:
- Opening `index.html` directly in a browser
- Using a local server: `python -m http.server 8000` or `npx serve .`
- For deployment: Push to GitHub and enable GitHub Pages

## File Editing Guidelines

### Adding New Projects
1. Add a new `.portfolio-item` div in `index.html` following the existing card structure
2. Include proper `data-category` attribute for filtering
3. Update filter buttons if adding new categories

### Styling Changes
- Modern CSS Grid and Flexbox layout in `styles.css`
- Uses CSS custom properties for consistent spacing and colors
- Glassmorphism effects with `backdrop-filter: blur()`
- Responsive breakpoints: mobile (320px+), tablet (768px+), desktop (1200px+)

### JavaScript Features
- Filter system uses DOM manipulation with smooth animations
- Search functionality dynamically created and injected into filter section
- Intersection Observer for scroll-triggered animations
- Event delegation pattern for performance

## Deployment

Configured for GitHub Pages deployment:
- No build step required
- Static files served directly from repository root
- External dependencies loaded from CDN (Google Fonts, Font Awesome)
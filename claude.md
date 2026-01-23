# Sun Earth Moon - Development Guide

This document captures the technical choices, design system, and patterns used in this educational astronomy website for kids.

## Tech Stack

- **3D Rendering**: Three.js (r152+) via CDN
- **Camera Controls**: OrbitControls from Three.js examples
- **Styling**: Vanilla CSS with CSS Custom Properties
- **Fonts**: Google Fonts (Fredoka + Outfit)
- **No build tools** - Pure HTML/CSS/JS for simplicity

## Design System

### Color Palette

```css
:root {
    /* Space & Background */
    --space-deep: #0a0a1a;        /* Deep space background */
    --space-purple: #1a1a3e;      /* Slightly lighter space */

    /* Sun Colors */
    --sun-core: #fff7e6;          /* Bright sun center */
    --sun-glow: #ffb347;          /* Sun glow/corona */
    --sun-corona: #ff6b35;        /* Outer sun effect */

    /* Earth Colors */
    --earth-blue: #4a90d9;        /* Ocean blue */
    --earth-green: #4a7c59;       /* Land green */
    --earth-land: #8fbc8f;        /* Light land areas */

    /* Moon Colors */
    --moon-silver: #c9d1d9;       /* Moon surface */
    --moon-dark: #4a5568;         /* Moon shadow side */

    /* Sky Colors */
    --day-sky: #87ceeb;           /* Daytime sky */
    --night-dark: #1a1a3e;        /* Nighttime */

    /* UI Colors */
    --accent-mint: #00d2d3;       /* Primary accent (buttons, highlights) */
    --text-light: #f0f0f0;        /* Primary text */
    --text-muted: #a0a0c0;        /* Secondary text */
    --panel-bg: rgba(20, 20, 50, 0.85);  /* Glass panel background */
    --panel-border: rgba(255, 255, 255, 0.1);  /* Panel borders */
}
```

### Typography

```css
/* Display/Headings */
font-family: 'Fredoka', sans-serif;
/* Weights: 400, 500, 600, 700 */

/* Body Text */
font-family: 'Outfit', sans-serif;
/* Weights: 300, 400, 500, 600 */
```

**Font Usage:**
- `Fredoka` - Headings, titles, badges, feature titles (friendly, rounded)
- `Outfit` - Body text, descriptions, UI labels (clean, readable)

### Common UI Patterns

#### Glass Panel
```css
.panel {
    background: var(--panel-bg);
    border: 1px solid var(--panel-border);
    border-radius: 20px;
    backdrop-filter: blur(10px);
    padding: 25px;
}
```

#### Accent Button
```css
.button {
    background: var(--accent-mint);
    color: var(--space-deep);
    border: none;
    padding: 12px 24px;
    border-radius: 25px;
    font-family: 'Fredoka', sans-serif;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
}

.button:hover {
    transform: scale(1.05);
    box-shadow: 0 0 20px rgba(0, 210, 211, 0.4);
}
```

#### Badge/Tag
```css
.badge {
    display: inline-block;
    background: rgba(0, 210, 211, 0.2);
    border: 1px solid var(--accent-mint);
    color: var(--accent-mint);
    padding: 8px 20px;
    border-radius: 30px;
    font-family: 'Fredoka', sans-serif;
    font-size: 0.9rem;
    font-weight: 500;
}
```

#### Back Link
```css
.back-link {
    position: fixed;
    top: 30px;
    left: 30px;
    z-index: 100;
    display: flex;
    align-items: center;
    gap: 8px;
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.9rem;
    transition: color 0.3s ease;
}

.back-link:hover {
    color: var(--accent-mint);
}
```

### Stars Background

Used on all pages for visual continuity:

```javascript
function generateStars() {
    const starsContainer = document.getElementById('stars');
    const starCount = 150;

    for (let i = 0; i < starCount; i++) {
        const star = document.createElement('div');
        star.className = 'star';
        star.style.left = Math.random() * 100 + '%';
        star.style.top = Math.random() * 100 + '%';
        star.style.width = star.style.height = (Math.random() * 2 + 1) + 'px';
        star.style.animationDelay = Math.random() * 3 + 's';
        star.style.animationDuration = (Math.random() * 2 + 2) + 's';
        starsContainer.appendChild(star);
    }
}
```

```css
.stars {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 0;
}

.star {
    position: absolute;
    background: white;
    border-radius: 50%;
    animation: twinkle 3s ease-in-out infinite;
}

@keyframes twinkle {
    0%, 100% { opacity: 0.3; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.2); }
}
```

## Three.js Patterns

### Scene Setup
```javascript
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
```

### Earth with Axial Tilt (23.5°)

Important hierarchy for proper orbital mechanics:

```javascript
const EARTH_TILT = 23.5 * Math.PI / 180;

// Group for orbital position (moves around sun)
const earthGroup = new THREE.Group();
scene.add(earthGroup);

// Group for axial tilt (child of orbital group)
const earthTiltGroup = new THREE.Group();
earthTiltGroup.rotation.z = EARTH_TILT;
earthGroup.add(earthTiltGroup);

// Earth mesh (child of tilt group)
const earth = new THREE.Mesh(earthGeometry, earthMaterial);
earthTiltGroup.add(earth);

// In animation loop - orbital position
earthGroup.position.x = Math.cos(orbitAngle) * ORBIT_RADIUS;
earthGroup.position.z = Math.sin(orbitAngle) * ORBIT_RADIUS;

// Earth rotation (365 per orbit)
earth.rotation.y += rotationSpeed * 365;
```

### Sun with Glow Effect

```javascript
// Core sun
const sunGeometry = new THREE.SphereGeometry(SUN_RADIUS, 64, 64);
const sunMaterial = new THREE.MeshBasicMaterial({
    color: 0xffff00,
    emissive: 0xffff00,
});
const sun = new THREE.Mesh(sunGeometry, sunMaterial);

// Glow layers
const glowMaterial = new THREE.MeshBasicMaterial({
    color: 0xffaa00,
    transparent: true,
    opacity: 0.3,
    side: THREE.BackSide,
});
const glow = new THREE.Mesh(
    new THREE.SphereGeometry(SUN_RADIUS * 1.2, 32, 32),
    glowMaterial
);
sun.add(glow);

// Point light for illumination
const sunLight = new THREE.PointLight(0xffffff, 2, 500);
sun.add(sunLight);
```

### Equator Line on Earth

```javascript
const equatorGeometry = new THREE.TorusGeometry(EARTH_RADIUS + 0.02, 0.03, 8, 64);
const equatorMaterial = new THREE.MeshBasicMaterial({
    color: 0xffdd44,
    transparent: true,
    opacity: 0.8,
});
const equator = new THREE.Mesh(equatorGeometry, equatorMaterial);
equator.rotation.x = Math.PI / 2;
earth.add(equator);
```

## Page Structure

```
index.html      - Landing page with 3 module cards
seasons.html    - Seasons & Revolution (Three.js interactive)
daynight.html   - Day & Night (coming soon)
moon.html       - Moon & Tides (coming soon)
.claude/        - Claude Code project configuration
```

## Claude Code Configuration

The `.claude/` directory contains project-level Claude Code settings, including the `frontend-design` skill that enforces the design guidelines for this project. This ensures consistent aesthetics when generating new UI components or pages.

Key skill: `.claude/skills/frontend-design` - Guides creation of distinctive, production-grade frontend interfaces following this project's space/astronomy theme.

## Educational Content Guidelines

- Target audience: Kids (elementary to middle school)
- Use simple, clear language
- Emphasize "why" not just "what"
- Key misconception to address: Seasons are caused by axial tilt, NOT distance from sun
- Visual demonstrations are more effective than text explanations

## Key Scientific Values

```javascript
const EARTH_TILT = 23.5;           // degrees
const EARTH_ROTATIONS_PER_YEAR = 365;
const MOON_ORBITAL_PERIOD = 27.3;  // days (sidereal)
const LUNAR_CYCLE = 29.5;          // days (synodic)
```

## Future Modules

### Day & Night (daynight.html)
- Earth rotation visualization
- Shadow/terminator line
- Time zones concept
- Day length variation with latitude

### Moon & Tides (moon.html)
- Moon phases (illumination from sun)
- Tidal bulges (gravitational pull)
- Tidal locking explanation
- Eclipse geometry

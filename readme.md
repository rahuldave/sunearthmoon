# Sun Earth Moon

An interactive educational website teaching kids about Earth's relationship with the Sun and Moon through engaging 3D visualizations.

## Live Demo

Visit: [https://rahuldave.github.io/sunearthmoon](https://rahuldave.github.io/sunearthmoon)

## Modules

### Seasons & Revolution
Explore why we have seasons! This interactive Three.js visualization shows:
- Earth orbiting the Sun with its 23.5° axial tilt
- How the tilt (not distance) causes seasons
- The "flashlight effect" - why angled sunlight spreads over a larger area
- Day counter showing Earth's 365 rotations per orbit

### Day & Night (Coming Soon)
Understand Earth's rotation and the cycle of day and night:
- Sunrise and sunset mechanics
- Time zones around the world
- Why day length changes with seasons

### Moon & Tides (Coming Soon)
Discover the Moon's influence on Earth:
- Lunar phases explained
- How gravity creates ocean tides
- Why we always see the same face of the Moon

## Tech Stack

- **Three.js** - 3D WebGL rendering
- **Vanilla CSS** - Custom properties for theming
- **Google Fonts** - Fredoka (headings) + Outfit (body)
- No build tools required - pure HTML/CSS/JS

## Local Development

Simply open `index.html` in a browser, or serve with any static server:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve
```

## Project Structure

```
sunearthmoon/
├── index.html      # Landing page
├── seasons.html    # Seasons module (Three.js)
├── daynight.html   # Day/Night module (coming soon)
├── moon.html       # Moon/Tides module (coming soon)
├── claude.md       # Development guide & design system
└── readme.md       # This file
```

## Design Philosophy

- **Kid-friendly**: Engaging visuals, simple explanations
- **Scientifically accurate**: Real orbital mechanics, correct axial tilt
- **Interactive**: Hands-on learning through exploration
- **Accessible**: Works on modern browsers, no installation needed

## Credits

Built with assistance from Claude (Anthropic).

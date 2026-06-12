# 🪐 CSS 3D Solar System

My first project after learning HTML and CSS — a fully animated 3D solar system built with pure HTML, CSS, and a small amount of vanilla JavaScript. No libraries, no frameworks, no shortcuts.

---

## 🌟 What It Does

An interactive, animated model of the solar system rendered entirely in the browser:

- The Sun glows and pulses at the center
- 6 planets (Mercury, Venus, Earth, Mars, Jupiter, Saturn) orbit at different speeds
- Each planet spins on its own axis
- Saturn has a CSS-rendered ring
- Jupiter has visible cloud bands
- An asteroid belt sits between Mars and Jupiter
- 200 twinkling stars fill the background
- Moving your mouse tilts the entire orbital plane in 3D

---

## 📁 File Structure

```
solar-system-3d/
├── index.html    → Page structure and layout (HTML)
├── style.css     → All visual styling and animations (CSS)
└── README.md     → This file
```

---

## 🚀 How to Run

No setup needed. Just:

1. Download or clone the folder
2. Open `index.html` in any browser (Chrome, Firefox, Edge)
3. That's it — it runs locally with no internet required (except for Google Fonts)

---

## 🧠 Concepts Used

This project was a hands-on way to practice what I learned:

**HTML**
- Semantic structure with `div` and class-based organisation
- Linking an external CSS file via `<link>`
- Embedding JavaScript at the bottom of `<body>`

**CSS**
- CSS custom properties (`--variables`) for a consistent color system
- `@keyframes` animations for orbits, planet spin, sun pulse, and star twinkle
- `transform-style: preserve-3d` and `perspective` for the 3D orbital plane effect
- `radial-gradient` and `box-shadow` to simulate planet surfaces and glows
- `repeating-linear-gradient` for Jupiter's cloud bands
- `rotateX` for Saturn's ring tilt
- Hover effects with `opacity` transitions for planet labels
- `@media (prefers-reduced-motion)` for accessibility

**JavaScript (vanilla, minimal)**
- `for` loops to dynamically generate 200 stars and 55 asteroid particles
- `Math.random()` for natural variation in size, speed, and position
- `mousemove` event listener for the parallax tilt effect

---

## 🎨 Design Decisions

| Element | Technique |
|---|---|
| Deep space background | CSS `background` color + nebula radial gradients |
| Planet shading | `radial-gradient` with offset highlight to fake 3D lighting |
| Orbital paths | Rotating `div` containers with the planet anchored at the top |
| Saturn's ring | Absolutely positioned element with `rotateX(70deg)` |
| Mouse parallax | `mousemove` adjusting `rotateX` and `rotateZ` on the scene |
| Star twinkle | CSS `@keyframes` with random `animation-delay` per star |

---

## 💡 What I Learned Building This

- How CSS `transform-style: preserve-3d` creates a real 3D context
- That rotating a *container* (not the planet itself) is the trick to orbital motion
- How layered `box-shadow` builds up a convincing glow effect
- How `radial-gradient` with an off-center focal point fakes a light source
- That small JS loops can create organic, varied visuals without any library

---

## 🔮 Ideas for Future Improvement

- [ ] Add tooltips with real planet facts on click
- [ ] Add Uranus and Neptune
- [ ] Add a pause/play button for the animations
- [ ] Make orbit speeds toggleable (realistic vs. fast mode)
- [ ] Add a moon orbiting Earth

---

## 👨‍💻 Author

**Karan Raj**
B.Tech Computer Science — Ajay Kumar Garg Engineering College
First HTML/CSS project · Built from scratch

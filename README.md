# tripzing

✈ Tripzing — Luxury Travel Itinerary Website
---

## 📖 Introduction

Travel is an important medium for learning, exploration, and personal development for people of all age groups and backgrounds. Well-planned travel experiences can provide valuable knowledge about geographical locations, historical structures, cultural practices, and social environments. Proper planning is essential to ensure that travel is meaningful, well-organized, and efficient in terms of time and resources.

Tripzing is a comprehensive travel itinerary repository designed for a broad audience, offering informative and educational travel experiences that enhance the understanding of destinations, structures, and cultural contexts. By integrating logistical planning with weather forecasting and a rich visual interface, Tripzing supports safe, informed, and enriching travel experiences for everyone.

---

## ❗ Problem Statement

Existing travel planning platforms and itinerary management systems primarily focus on booking services such as transportation, accommodation, and basic scheduling. Many platforms provide fragmented information, requiring travelers to rely on multiple sources for destination knowledge, weather updates, safety considerations, and language support. Limited integration of educational insights, accessibility, and risk management remains a major challenge in the current landscape.

There is a clear need for a unified travel itinerary solution that combines logistical planning, destination insights, weather awareness, and budgeting considerations in a single, accessible platform.

---

## 💡 Solution

Tripzing addresses these gaps by providing a centralized, frontend-based travel itinerary repository. The platform brings together curated destination pages, an interactive itinerary planner, and a real-time weather forecast experience — all within a premium, visually cohesive interface. It is designed to promote informed decision-making and meaningful travel experiences without requiring any login, backend, or installation.

---

## 🌟 Main Features

- **Animated Intro Screen** — Cinematic logo reveal with word-by-word tagline animation on page load
- **Destination Pages** — Dedicated, individually themed pages for 10 handpicked destinations
- **Itinerary Planner** — Interactive day-by-day trip planning interface
- **Live Weather Page** — City weather search with animated particle backgrounds (rain, snow, lightning), temperature unit toggle (°C / °F), and a 3D interactive globe via Three.js
- **Weather Charts** — 7-day forecast and "feels like" visualisation powered by Chart.js
- **Glassmorphism UI** — Frosted-glass cards, gradient orbs, and blur backdrops throughout
- **Scroll-triggered Animations** — Sections animate in via IntersectionObserver as the user scrolls
- **Quick City Search** — One-click weather lookup for popular global cities
- **Responsive Navigation** — Sticky navbar with animated underline hover states
- **Contact Page** — Clean inquiry/contact interface

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, glassmorphism, keyframe animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Charts | [Chart.js v4.4](https://www.chartjs.org/) |
| 3D Globe | [Three.js r158](https://threejs.org/) |
| Icons | [Font Awesome 6.5](https://fontawesome.com/) |
| Fonts | Google Fonts — Playfair Display, Poppins, DM Sans, Space Grotesk |

> ⚠️ This is a **frontend-only** project. There is no backend, database, or authentication layer.

---

## 📁 Project Structure

```
tripzing/
├── index.html          # Homepage / Landing page
├── itinerary.html      # Itinerary planner page
├── weather.html        # Live weather forecast page
├── contact.html        # Contact / inquiry page
│
├── bali.html           # Destination — Bali
├── dubai.html          # Destination — Dubai
├── gangtok.html        # Destination — Gangtok
├── italy.html          # Destination — Italy
├── jaipur.html         # Destination — Jaipur
├── japan.html          # Destination — Japan
├── lakshadweep.html    # Destination — Lakshadweep
├── leh.html            # Destination — Leh
├── netherlands.html    # Destination — Netherlands
├── ooty.html           # Destination — Ooty
│
├── style.css           # Global shared stylesheet
└── script.js           # Global shared JavaScript
```

---

## 📄 Pages Overview

### `index.html` — Homepage
The main landing page features a full-screen animated intro where the logo scales in and the tagline reveals word-by-word before blurring out into the main content. It includes a hero section with a stacked destination card preview, a trending destinations strip with pricing, a features grid (Smart Itineraries, Group Travel, Safe Trips), a stats bar, and a CTA banner. The premium colour palette — warm creams, deep browns, and gold accents — paired with a dual typeface system (Playfair Display for headings, Poppins for body text) gives the page an editorial luxury feel. Scroll-reveal sections are driven by IntersectionObserver for staggered entrance animations.

### `weather.html` — Weather Forecast
A dedicated weather experience page where users can search any city for current conditions. A canvas-based animated particle system dynamically simulates the actual weather — rain streaks, drifting snowflakes, cloud layers, and lightning flashes. A 3D interactive globe modal is rendered via Three.js, and Chart.js powers 7-day temperature and "feels like" forecast charts. The page uses consistent glassmorphism — frosted-glass cards with `backdrop-filter: blur()` — alongside a fluid, responsive layout that scales gracefully across all screen sizes.

### `itinerary.html` — Itinerary Planner
An interactive trip planning interface for building structured, day-by-day travel itineraries. Designed for a clean and focused planning experience, consistent with the global design system.

### `contact.html` — Contact
A clean contact page for user inquiries, styled consistently with the global design language and fully responsive across devices.

### Destination Pages
Each of the 10 destination pages — **Bali, Dubai, Gangtok, Italy, Jaipur, Japan, Lakshadweep, Leh, Netherlands, and Ooty** — is individually themed and presents curated travel highlights, itinerary suggestions, and destination-specific visual storytelling. Overlapping card stacks with hover transitions and staggered entrance animations contribute to an immersive, premium browsing experience throughout.

---

## 🔮 Future Scope

-  Add a functional itinerary builder with localStorage persistence
-  Expand destination library with more Indian and international locations
-  Introduce a dark/light mode toggle
-  Implement a mobile hamburger menu for small viewports
-  Add a trip cost estimator widget to destination pages
-  Improve accessibility (ARIA labels, keyboard navigation, focus states)
-  Add multilingual support to overcome language barriers for international travelers

---

## 👤 About the Authors

**Tripzing** — designed and developed as a frontend academic project.

**Made by — Garvita Sharma, Mukul Verma, and Mukund Devang**

- Built with 💛 using pure HTML, CSS, and JavaScript
- No frameworks. No backends. Just clean, intentional frontend craft.

---

*© 2025 Tripzing. All rights reserved.*

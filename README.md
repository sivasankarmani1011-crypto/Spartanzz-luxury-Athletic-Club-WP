# Spartanzz — Luxury Gym Membership & Workout Management Platform

**Created by:** Sivasankar M  
**Format:** Single-file HTML5 / CSS3 / Vanilla JavaScript (`crimson_iron_gym.html`)  
**Target Performance:** 60fps hardware-accelerated animations across desktop and mobile viewports

---

## Visual Identity & Typography

- **Primary Backgrounds:** Crisp Pure White (`#FFFFFF`) and Soft Alabaster (`#FAFAFA`)
- **Primary Accents:** Deep Wine Red (`#720E24`), Rich Burgundy (`#520818`), and Crimson Highlight (`#9E1B34`)
- **Typography (Google Fonts):**
  - **Brand Wordmark:** `Cinzel` (700–900)
  - **Headings & UI Labels:** `Outfit` (600–900)
  - **Body Copy:** `Plus Jakarta Sans` (400–700)

---

## Key Features & Architecture

1. **Pre-Loader / Splash Screen ("Enter Website")**
   - Full-viewport (`100vw × 100vh`) entry screen with pull-up athlete photography, wine-red vignette, kinetic pulse ring, and **"Created by Sivasankar M"** attribution.
   - Clicking **"Enter Website"** triggers a hardware-accelerated HTML5 `<canvas>` radial glass-shatter transition that fractures the splash screen into falling shards and cleans up memory upon completion.

2. **Interactive Red Muscle & Veins SVG Logo**
   - Custom multi-layered circular emblem (`78px` in the sticky navbar, `122px` in the Sign-In portal).
   - Features an anatomical striated red muscle & veined arm gripping a metallic cast-iron dumbbell.
   - Hovering (desktop) or tapping (mobile) rotates the forearm-and-dumbbell group upward around the elbow joint (`transform-origin: 56px 70px`) with synchronized bicep contraction.

3. **Glass-Breaking Cursor Hover Micro-Interaction**
   - Navigation links, CTA buttons, filter pills, and interactive cards feature SVG fracture overlays and cursor-tracking glass shard bursts (`mouseenter`, `mousemove`, `touchstart`) paired with a Wine Red / Burgundy color shift.

4. **Equipment Showcase (30 Stations) & Workout Planner**
   - **30 Commercial Stations** filterable across **Free Weights**, **Cable Machines**, **Cardio**, and **Calisthenics Rigs**, each with a modal form & execution guide.
   - **Workout & Exercise Pattern Planner** with goal filters (**Hypertrophy**, **Strength**, **Fat Loss**, **Core/6-Pack**), an interactive **60s / 90s Rest Timer**, and one-click workout logging.

5. **Membership Plans (Indian Market Pricing) & Auth Portal**
   - Four INR tiers: **Monthly Starter (₹1,499/mo)**, **Quarterly Transformation (₹3,999/3 mo)**, **Annual Pro Elite (₹11,999/yr)**, and **VIP Black Coaching (₹24,999/yr)** with an interactive UPI / Card / NetBanking enrollment modal.
   - Sign In / Create Account portal and Member Profile dashboard persisted via `localStorage` (`spartanzz_state_v1`).

---

## How to Run

1. Download or save the HTML file to your computer.
2. Double-click the `.html` file to open it in any modern browser (Chrome, Edge, Safari, or Firefox)—no build step or server required.

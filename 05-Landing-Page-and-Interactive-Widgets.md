# 05. Landing Page & Interactive Calculators

The public entry point (`frontend/src/pages/LandingPage.tsx`) introduces UrjaNex with clear product storytelling, interactive 3D visualizations, live telemetry previews, and working action paths into every workspace.

---

## Hero & Primary Navigation Actions

- **Headline:** *"Intelligence for Every Watt."*
- **Subheading:** *"Predict your electricity bills, understand your consumption and unlock smarter energy decisions with AI."*
- **Four Primary CTAs (all functional):**
  1. **Get Started** → Routes to `/auth` (Create account / Sign in)
  2. **Explore Live Demo** → Launches instant demo session into Consumer Dashboard (`/dashboard`)
  3. **Consumer Dashboard** → Authenticates/opens the Consumer workspace
  4. **DISCOM Dashboard** → Authenticates/opens the DISCOM Operations workspace (`/discom`)

---

## Interactive 3D & Animated Visuals

| Component | File | Purpose |
|---|---|---|
| **3D Smart Electricity Grid** | `frontend/src/components/three/SmartGridScene.tsx` | Real-time Three.js / React Three Fiber substation, transmission lines, and animated energy flow pulses |
| **3D Smart Meter Model** | `frontend/src/components/three/SmartMeter3D.tsx` | Interactive 3D smart meter unit showcasing AMI telemetry capture and health indicators |
| **Live Demonstration Stats** | `GET /api/public/live-stats` | Streams real platform telemetry metrics (monitored meters, WAPE accuracy, simulated savings) cleanly labeled |

---

## Interactive Previews & Lead Capture

- **AI Bill Prediction Preview & Energy-Saving Calculator:** Allows visitors to adjust monthly consumption (`kWh`), state DISCOM tariff (`MSEDCL`, `BSES-DEL`, `BESCOM`, `TANGEDCO`, `UGVCL`), and peak-shift percentage to preview estimated INR savings and annual carbon reduction (`kg CO2`) before creating an account.
- **Product Sections:** Dedicated Consumer vs. DISCOM comparison, End-to-End Architecture overview, Security & Privacy commitments, interactive FAQ accordion, and Contact/Inquiry form backed by `POST /api/public/contact`.

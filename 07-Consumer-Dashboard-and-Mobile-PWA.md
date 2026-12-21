# 07. Consumer Dashboard & Mobile PWA

The Consumer workspace (`frontend/src/pages/ConsumerDashboard.tsx`) delivers real-time meter observability, historical trends, bill predictions, anomaly timelines, and AI insights across desktop (`1440px` / `1920px`) and mobile (`360px`–`430px`) viewports.

---

## Primary Overview KPIs (`GET /api/dashboard/consumer/{meter_id}`)

- **Current Load (`kW`) & Voltage/Frequency:** Live/simulated smart meter draw updated via `/ws/telemetry`.
- **Today's & Monthly Consumption (`kWh`):** Tracked against previous-month comparison (`%` delta) and remaining monthly kWh/INR budget.
- **Predicted Monthly Bill (`₹`):** Projected cycle cost with `90%` prediction interval (`[lower, upper]`).
- **Peak Usage Hours & Carbon Footprint (`kg CO2`):** Calculated using configurable India CEA emission factors (`0.716 kg CO2/kWh`) alongside an Efficiency Score.
- **Meter Health & Data Label:** Shows meter connectivity (`Online`/`Offline`) and distinguishes **Demo Data** from verified/imported meter telemetry.

---

## Interactive Charts (`EChartBox.tsx`)

Built on Apache ECharts with hover tooltips, `dataZoom` brush/slider controls, custom date-range filtering, and CSV/PDF export:
1. **Granularity Switcher:** Hourly, Daily, Weekly, Monthly, and Annual consumption series.
2. **Actual vs. Predicted Consumption:** Compares metered kWh against AI baseline/ensemble forecast curves.
3. **Electricity Cost Breakdown:** Visualizes slab energy charges, fixed demand charges, wheeling/ToD fees, electricity duty, and subsidies.
4. **Live Energy Flow Topology:** Real-time animated link from `DISCOM Grid (230V AC)` → `AMI Smart Meter` → `Active Loads`.

---

## Mobile-First PWA (`manifest.webmanifest` & `sw.js`)

- **Bottom Navigation Bar:** `Home`, `Analytics`, `AI Assistant`, `Alerts`, `Profile` with safe-area padding (`env(safe-area-inset-bottom)`).
- **Zero Horizontal Overflow:** Cards stack cleanly at `360px` width, tables scroll within constrained containers, and touch targets meet mobile ergonomics.
- **Offline Support:** Service worker caches application shell assets and displays an explicit offline status badge when network connectivity drops.

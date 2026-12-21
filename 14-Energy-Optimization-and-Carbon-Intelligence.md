# 14. Energy Optimization & Carbon Intelligence

UrjaNex's optimization engine (`backend/app/ml/optimizer.py`) converts consumption patterns into personalized savings targets, peak-shifting guidance, solar ROI projections, and carbon accounting.

---

## Personalized Recommendations (`build_optimization_insights`)

- **Monthly Budget & Usage Targets:** Tracks actual + projected kWh/INR against user-defined monthly limits in `SettingsPanel.tsx`.
- **Peak-Hour Avoidance:** Identifies high-tariff ToD or evening peak hours (`19:00–22:00` IST) and quantifies INR savings from shifting flexible loads (washing machines, water pumps, EV chargers).
- **EV Charging Schedule Advisor:** Recommends off-peak overnight charging windows (`23:00–05:00`) aligned with lower grid demand.
- **Anonymized Cohort Benchmarking & Efficiency Score (`0–100`):** Compares normalized daily consumption against anonymized peers in the same tariff category.
- **Appliance Consumption Calculator:** Interactive tool where consumers configure wattage (`W`) and daily duration (`hrs`) to estimate monthly kWh/INR cost. UrjaNex avoids claiming automated appliance disaggregation from aggregate meter data where no validated NILM model exists.

---

## Rooftop Solar Opportunity Calculator (`POST /api/optimization/solar`)

Backed by `calculate_solar_opportunity(monthly_kwh, tariff_rate, roof_area_sqft)`:
- Estimates feasible solar system size (`kWp`) constrained by both monthly demand and usable roof area (`sqft`)
- Computes expected monthly solar generation (`kWh`), estimated monthly bill reduction (`₹`), PM Surya Ghar / indicative capex payback period (`years`), and annual CO2 offset (`kg`)

---

## Carbon Intelligence (`DEFAULT_CARBON_FACTOR_KG_PER_KWH = 0.716`)

Uses configurable India Central Electricity Authority (CEA) grid emission factors (`0.716 kg CO2/kWh`) so consumers and DISCOM analysts can monitor daily, monthly, and annual carbon footprints plus equivalent trees/EV miles saved.

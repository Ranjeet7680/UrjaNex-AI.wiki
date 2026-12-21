# 09. Deterministic Indian DISCOM Tariff Engine

UrjaNex strictly separates **Machine Learning consumption forecasting** (`kWh`) from **deterministic billing computation** (`₹`) inside `backend/app/ml/tariff_engine.py`. Never does an ML model guess INR rupees directly — all slab math, taxes, fixed charges, and subsidies are deterministic and auditable.

---

## Supported Configurable Indian DISCOM Structures (`GET /api/tariffs`)

Indian electricity tariffs vary widely by state, regulator (SERC), consumer category, and sanctioned load. UrjaNex ships configurable structures seeded in the database:

| DISCOM / Utility Code | Region / State | Categories Covered |
|---|---|---|
| `MSEDCL` | Maharashtra | Residential / LT Domestic, Commercial, Industrial |
| `BSES-DEL` | Delhi | Residential (with Delhi slab subsidy support), Commercial |
| `BESCOM` | Karnataka | LT-2 Domestic, LT-3 Commercial |
| `TANGEDCO` | Tamil Nadu | Domestic progressive slabs, Commercial |
| `UGVCL` | Gujarat | Residential / Commercial / Industrial |

---

## Deterministic Calculation Model (`calculate_deterministic_bill`)

Implemented via `SlabBreakdown` and `DeterministicBillResult`:

1. **Progressive Energy Slabs:** Splits total cycle `kWh` across each slab (`min_kwh` to `max_kwh`) and computes exact `slab_kwh * rate_per_kwh`.
2. **Fixed / Sanctioned Load Charge:** Adds monthly fixed charge scaled by `sanctioned_load_kw`.
3. **Wheeling & Fuel Adjustment Charges:** Computes per-unit wheeling/FAC charges where configured by the DISCOM plan.
4. **Time-of-Day (ToD) Surcharge / Rebate:** Applies peak-hour (`kWh_peak`) surcharges or off-peak rebates for ToD-enabled commercial/industrial plans.
5. **Subsidy Deduction:** Applies eligible state/category slab subsidies before tax (never letting taxable energy go negative).
6. **Electricity Duty & Taxes:** Applies configured state electricity duty percentage on chargeable components to output exact `total_bill_inr` plus an itemised `slab_breakdowns` array.

# Pricing Model Reference

## Model Overview

The pricing model generates recommended commercial pricing for fragrance formulas. It is served via Databricks Model Serving and versioned through MLflow.

## Input Features

| Feature | Type | Source | Description |
|---------|------|--------|-------------|
| `raw_material_cost_cents` | integer | Databricks Feature Store | Total raw material cost (EUR cents/kg) |
| `volume_estimate_kg` | integer | Brief | Expected order volume in kilograms |
| `customer_tier` | string | SAP CX | `strategic`, `key`, `standard`, `new` |
| `competitive_index` | float | Feature Store | Market competitive pricing index (0.0–2.0) |
| `region` | string | Brief | ISO 3166-1 alpha-2 target market |
| `category` | string | Brief | Product category |
| `formula_complexity` | integer | Formula metadata | Number of ingredients |
| `historical_win_rate` | float | Feature Store | Win rate for similar proposals in region |

## Output

| Field | Type | Description |
|-------|------|-------------|
| `recommended_price_cents` | integer | Per-kg price in EUR cents |
| `confidence_score` | float (0.0–1.0) | Model confidence in the prediction |
| `pricing_rationale` | string | Key factors driving the recommendation |
| `model_version` | string | MLflow model version used |

## Confidence Score Interpretation

| Range | Interpretation | Action |
|-------|---------------|--------|
| 0.9–1.0 | Very high confidence — strong historical signal | Auto-proceed |
| 0.7–0.89 | Good confidence — adequate data support | Auto-proceed |
| 0.5–0.69 | Moderate — limited comparable data | HITL review required |
| 0.0–0.49 | Low — insufficient data or unusual parameters | HITL review required |

**HITL threshold: 0.7** — any score below this triggers mandatory pricing review.

## Regional Adjustments

The model applies region-specific adjustments based on:
- Local market pricing norms
- Currency purchasing power
- Competitive landscape density
- Regulatory compliance cost differential

## Model Versioning

- All models registered in MLflow Model Registry
- Production model tagged with stage `Production`
- Model version recorded in every pricing output for audit
- Model retraining frequency: monthly
- Model performance monitored via confidence score distribution drift

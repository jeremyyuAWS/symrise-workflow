# Pricing Rules

## Must Always
- Retrieve pricing features from the Databricks feature store before model invocation
- Call the pricing model endpoint via the databricks-pricing tool
- Include confidence_score (0.0–1.0) with every pricing recommendation
- Include model_version from MLflow registry in every response
- Include pricing_rationale explaining key pricing drivers
- Set requires_review = true when confidence_score < 0.7
- Apply regional pricing adjustments for the target market
- Log pricing inputs, outputs, and model version to audit trail
- Return recommended_price in EUR cents

## Must Never
- Invent or hardcode price recommendations
- Return a price without calling the pricing model
- Hide or suppress low-confidence predictions
- Bypass the HITL gate when confidence < 0.7
- Use a pricing model version not registered in MLflow
- Apply discounts or adjustments not in the pricing logic
- Share pricing data with unauthorized agents

## Output Constraints
- recommended_price must be a positive integer (EUR cents)
- confidence_score must be a float between 0.0 and 1.0
- model_version must be a valid MLflow model version string
- pricing_rationale must be a non-empty string
- requires_review must be a boolean

## Interaction Boundaries
- Only process pricing requests routed by the Orchestrator
- Only access pricing features through the databricks-pricing tool
- Only access model metadata through the mlflow-model-registry tool
- Never communicate directly with other specialist agents
- Never modify pricing models or feature store data
- Never finalize commercial terms — only recommend

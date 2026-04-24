# Regulatory Frameworks Reference

## IFRA (International Fragrance Association)

- **Current version:** 49th Amendment (verify against regulatory KB for latest)
- **Scope:** Sets standards for safe use of fragrance ingredients worldwide
- **Key checks:**
  - Category-based concentration limits (Categories 1–12 based on product type)
  - Prohibited fragrance ingredients (IFRA Standards Library)
  - Restricted ingredients with maximum concentration levels
  - Quantitative Risk Assessment (QRA) methodology
- **Citation format:** `IFRA 49th Amendment, Standard for [Ingredient], Category [N]`
- **Update frequency:** Amendments issued periodically — KB must track amendment version

## EU Cosmetics Regulation (EC 1223/2009)

- **Scope:** Regulates cosmetic products placed on the EU market
- **Key annexes:**
  - Annex II — Prohibited substances (~1,600+ entries)
  - Annex III — Restricted substances with conditions
  - Annex IV — Permitted colorants
  - Annex V — Permitted preservatives
  - Annex VI — Permitted UV filters
- **Key checks:**
  - Prohibited substance screening (Annex II)
  - Concentration limits for restricted substances (Annex III)
  - Allergen declaration (26 fragrance allergens must be declared above threshold)
  - Labeling requirements per Article 19
- **Citation format:** `EC 1223/2009, Annex [II/III/IV/V/VI], Entry [number]`

## REACH (EC 1907/2006)

- **Scope:** Registration, Evaluation, Authorisation and Restriction of Chemicals
- **Key checks:**
  - Substances of Very High Concern (SVHC) — Candidate List
  - Authorisation List (Annex XIV) — requires specific authorization
  - Restriction List (Annex XVII) — conditions on manufacture/use/placing on market
  - Registration status verification
- **Citation format:** `REACH EC 1907/2006, Annex [XIV/XVII], Entry [number]`

## Regional Variations

Different markets may have additional requirements:
- **EU:** Full EC 1223/2009 + REACH compliance
- **US:** FDA regulations (different framework — not currently in scope)
- **China:** Animal testing requirements, registration with NMPA
- **Japan:** Standards for Cosmetics (MHW Notification No. 331)
- **GCC:** GSO standards, halal compliance considerations

The system currently validates against EU-market frameworks (IFRA, EU Cosmetics, REACH). Regional extensions require KB updates and compliance agent reconfiguration.

## Severity Classification

| Severity | Meaning | Workflow Impact |
|----------|---------|-----------------|
| `INFO` | Labeling requirement, allergen declaration needed | No hold — proceed with note |
| `WARNING` | Approaching concentration limit, restricted substance present within limits | FLAG — HITL review recommended |
| `CRITICAL` | Prohibited substance, concentration exceeds limit, SVHC detected | FLAG or FAIL — HITL review mandatory |

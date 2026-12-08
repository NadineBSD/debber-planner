# AI-3 data contract — v0.1 (proposal, not yet approved)

This is a language-neutral JSON interface for the standalone prototype. The supplied `data/mock/*.json` and `examples/*.json` are illustrative fixtures. Production schemas may change after agreement with Rania, Sarah, Ines and Meyssem.

## Shared conventions
- Stable string `ingredient_id`, `recipe_id`, `offer_id` and `slot_id`; exact reference matching, not fuzzy matching in the solver. One canonical unit per ingredient (`g`, `ml`, `count`). No implicit mass/volume conversion. Quantities are nonnegative integers; recipe/offer quantities and reference servings are positive integers.
- Monetary amounts are integer centimes of DZD (100 centimes = 1 DA). Display in DA. Offer price is per complete offer quantity, not per gram. Bounds satisfy 0 ≤ low ≤ high; for initial mock offers require strictly positive prices. No missing price treated as zero. Real offers should carry date, wilaya, shop type and confidence.
- `equipment` and `meal_types` use stable tokens; all recipes must have required equipment present. Excluded ingredient IDs and explicitly excluded recipe IDs are hard filters. Production allergens/compound ingredient validation must be agreed with Rania; mock fixtures are not clinically reliable allergy data.
- `reference_servings` is the number of servings to which the ingredient quantities apply. Scale by household size and ceil per ingredient for v0; never round silently to a smaller requirement. Integer score range 0–10, default 5.

## 1. Ingredient catalogue (Rania)
`ingredients.json` object: `schema_version`, `synthetic`, `ingredients` array. Each item: `ingredient_id`, `name_fr`, `name_ar`, `unit`. Optional future aliases/allergen metadata; normalize names upstream.

## 2. Recipe catalogue (Rania)
`recipes.json` object: `schema_version`, `synthetic`, `recipes`. Each recipe: `recipe_id`, `name`, `reference_servings`, `cooking_time_minutes` (total time assumption), `equipment` list, `meal_types` list (`lunch`, `dinner`), `ingredients` list of `{ingredient_id, quantity}`. Ingredient unit comes from the catalogue. Reject duplicate ingredient IDs in one recipe or aggregate them explicitly before modelling. Optional validated leftovers and nutrition metadata deferred. Pack sizes in the offer catalogue are coordinated with Rania.

## 3. Purchase offers (Sarah + Rania)
`offers.json`: `schema_version`, `synthetic`, `offers` array. Each: `offer_id`, `ingredient_id`, `quantity` (in that ingredient's canonical unit), `price_low_centimes`, `price_high_centimes`, `shop_type`, `wilaya`, `confidence`, `observed_date` (nullable in mock data). `quantity` can be a loose purchase increment or a discrete packaged unit; `kind` is `loose` or `pack`. Offers may differ by size or shop. For v0 the user receives shopping categories; store visits/availability optimization is not assumed. Match offers to the request's wilaya before planning. Multiple packs are integer purchases, not fractional packs. Missing offer: use pantry if sufficient; if known offers cannot cover the plan, return diagnostics and do not claim actual household infeasibility from incomplete data.

## 4. Planner request (Meyssem + Ines)
Example `examples/tonight.json` and `examples/weekly.json`:
- `schema_version`, `mode` (`tonight` or `weekly`), `wilaya`, `household_size`, `budget_centimes`, `max_cooking_time_minutes` (nullable), `equipment` array.
- `excluded_ingredient_ids`, `excluded_recipe_ids`, `preference_scores` map recipe ID to integer score, `max_repeats_per_recipe` (nullable, positive if set).
- `slots`: ordered `{slot_id, day_index, meal_type}`. Tonight exactly one dinner slot; weekly 7 days × lunch/dinner, chronological, unique IDs. Validate mode and slot count/types.
- `pantry`: array `{ingredient_id, quantity}` representing confirmed raw stock at start. Omitted ingredient means zero confirmed stock, not zero market price. Reject or explicitly aggregate duplicate IDs.
- Catalogues are passed separately to the planner library; CLI reads JSON files. Solver configuration separate from request, including time limit and seed. No persistent inventory mutation as part of plan generation.

## 5. Planner response (NDN → Meyssem)
- `status`: `OPTIMAL`, `FEASIBLE`, `INFEASIBLE`, `UNKNOWN`, `MODEL_INVALID`, `INVALID_INPUT`, or `MISSING_DATA`; distinguish application status from raw `solver_status` (nullable if not run). If incomplete offers prevent a solution, distinguish catalogue-relative infeasibility from real-world feasibility. `diagnostics` array provides structured errors/warnings.
- On success: `meals` ordered list `{slot_id, recipe_id, servings, ingredient_requirements:[{ingredient_id,quantity}], source:"cook"}`. Later reuse adds explicit batch references, not fake ingredient requirements.
- `shopping_list`: one row per ingredient with `required_quantity`, `pantry_used_quantity`, `missing_quantity`, `purchased_quantity`, `excess_purchased_quantity`, `packs` array of `{offer_id, count, quantity_per_offer, shop_type, price_low_centimes, price_high_centimes}` and ingredient low/high subtotals. Use sum of selected offers for the totals; missing quantity = max(0, required - starting pantry), excess purchased = purchased - missing. Omit purchase-free rows from the display list only if inventory summary still includes them. Shopping UI groups purchases by shop, not ingredient totals repeated for each shop.
- `cost_low_centimes`, `cost_high_centimes`, `budget_centimes`, `budget_remaining_at_high_centimes` (budget minus high), `inventory_summary` (per ingredient: start, consumed, purchased, projected remaining), `objective` (preference score, purchase cost, status/bound for each optimization stage), `solve_time_seconds`, `synthetic`.
- On non-success: no fabricated meal plan/cost; `diagnostics`, `alternatives` (explicit changed constraints, verified solver status, feasible estimated cost if applicable). Do not label UNKNOWN as INFEASIBLE. Never silently apply a relaxation. Use a neutral user-readable message derived from the actual result.

## 6. Integration checklist
Rania validates IDs, units, recipe scaling, equipment/meal tags, exclusions and pack quantities. Sarah validates whether price offers can be obtained, location/date fields, pack prices and low/high policy. Ines agrees on confirmed pantry format. Meyssem agrees on request/response fields, error and alternative rendering. Agree on versioning and safe leftover metadata before implementing reuse. Any incompatible contract change must be documented and communicated before integration.

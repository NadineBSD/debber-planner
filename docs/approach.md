# Debber — AI-3 Meal & Shopping Planner
**Owner:** NDN | **Version:** 0.1 — proposal for team review

## 1. Problem and scope
Debber helps Algerian households plan affordable meals using their existing pantry and a shopping list priced in dinars. The NDN workstream in `task devision.xlsx`, row 4, requires an approach note, a working weekly and Tonight planner, shopping list with pack choices, explanation when no plan fits, and tests and speed results. `Debber.docx`, Planning, Shopping, AI-3 and Journeys A–C, specifies a weekly lunch/dinner plan, household constraints, shared ingredients, leftover reuse, pack optimization and a deterministic CP-SAT approach. The dish recommender (AI-2) and portion learning (AI-6) are deferred in the task spreadsheet.

The planner consumes a validated recipe catalogue, confirmed pantry quantities, household requirements, preference scores and purchase offers. It returns an ordered plan, aggregated shopping list, cost range, stock allocation and solver status. It does not train the vision, recommendation, price or receipt models. No mobile UI, database or live APIs are needed for the standalone prototype.

## 2. Proposed first model (no cooked leftovers yet)
Let T be ordered meal slots (one for Tonight, 14 for a full week), R recipes, I ingredients, and P_i purchase offers for ingredient i. Household size H is fixed. Recipe data provides reference servings and required quantities in canonical units. Precompute a_ir = ceil(reference_quantity_ir × H / reference_servings_r) for each ingredient. This rounding is a provisional conservative rule; validate it with Rania, particularly for counted ingredients. Filter incompatible recipes by equipment, meal type, time, explicit exclusions and ingredient identifiers. Never silently substitute ingredients.

Variables:
- x[t,r] ∈ {0,1}: recipe r is assigned to slot t.
- y[i,p] ∈ nonnegative integers: number of units of offer p to purchase (including loose items sold in fixed increments). Bound by ceil(maximum horizon demand for i / offer quantity); all input quantities and monetary coefficients are integers.
- d[i] = sum over t,r of a[i,r] × x[t,r]: total required quantity.

Constraints:
- Exactly one compatible recipe per slot: sum_r x[t,r] = 1.
- Inventory: d[i] ≤ stock[i] + sum_p pack_qty[i,p] × y[i,p]. No offer means no purchase for that ingredient. Do not assume zero price.
- Budget: sum_i,p price_high[i,p] × y[i,p] ≤ budget_centimes. The upper estimate is a proposed conservative planning policy, not a guarantee of actual shop prices.
- Optional cap max_repeats_per_recipe: sum_t x[t,r] ≤ cap when configured. Default no explicit repetition cap until team decides.
- Availability, exclusions, equipment, meal type and time remain hard requirements.

A horizon-wide inventory balance is sufficient for the first model only because all raw pantry stock and purchases are assumed available before slot 1; there is no expiry or cooked leftover accounting yet. The objective is lexicographic: first maximize total integer preference score (default neutral 5), then minimize upper purchase cost while preserving the proven best score. If phase 1 is only FEASIBLE, do not claim lexicographic optimality; report the incumbent and whether a secondary solve occurred. Use bounded solve times and return the actual solver status. No default weighted sum or arbitrary magic constants. As a later optional tie-break, minimize excess packs or waste with appropriately normalized units; do not add grams, millilitres and counts directly as if commensurable.

## 3. Implementation increments
1. Tonight: one slot, pantry/ingredient balance, fixed mock offers and hard constraints, preference then cost; report a shopping list and status.
2. Weekly: same generic solver over 14 slots, optional repetition cap, shared pantry and combined purchasing. Pack sizes must participate in the model (not a cost-only postprocessor), otherwise the returned budget can be false. Compare pack choices and stock requirements.
3. Leftovers: explicitly track cooked portions by recipe/batch, production and consumption chronology and allowed storage duration. Distinguish raw ingredient stock from cooked portions. Start with exact-dish reuse only, if team approves; cross-dish reuse needs explicit validated transformation rules. Add cooked vs reused decisions; do not count consumed leftovers as freshly cooked or allow reuse before production. Do not invent safe shelf-life values; use team-approved metadata or disable reuse for that item. Portion learning is out of scope.
4. Infeasibility: validate inputs first; separate invalid/missing data, model errors, timeout/UNKNOWN and proven infeasibility. For a proved infeasible model, test eligible relaxations (budget, time, repetition) and report only solver-validated alternatives, including exact changes needed. Never relax allergies/exclusions automatically. If a minimum budget is claimed, prove the relaxed min-cost solve optimal; otherwise call it a feasible example. No automatically changed constraints.
5. Integration and evaluation: stabilize the input/output contract, plug in actual catalogues/confirmed pantry/prices, and test and benchmark independently. Support local JSON CLI before considering an API. Meal swapping and cultural/nutrition constraints require a scope decision.

## 4. Evaluation and acceptance
Use pytest for validation, arithmetic/rounding, full/empty pantry, missing offer, hard exclusions/equipment/time, zero budget, pack selection, aggregation across slots, repetition limits, leftovers chronology and explicit solver statuses. Independently recompute totals and check all constraints from outputs; use enumeration for tiny oracle cases. Benchmark Tonight and weekly across catalogue sizes and household configurations with seeded, reproducible inputs; record wall time, solver status, objective, objective bound (when applicable), validated feasibility and purchase cost, hardware/software/config. Report actual measurements only; distinguish mock experiments from real data. Compare an optional simple greedy baseline fairly on identical inputs. No official runtime threshold or deadline is specified.

## 5. Pending team decisions
Confirm target households/students vs restaurants; first-demo scope; priority between preference, budget savings, variety and waste; hard vs soft time/repetition, price range policy, missing prices, package increments, canonical ingredient IDs and units, portion scaling, safe leftover reuse, integration ownership and API, evaluation targets and submission date. Rania provides recipes/ingredient/pack metadata; Sarah provides offers with prices, date/location and confidence; Ines provides confirmed pantry; Meyssem supplies UI request/response requirements. Mock data are synthetic and cannot be presented as authentic recipes, validated allergy data, actual prices or measured impact.

## References
- Debber.docx: Feature map, AI-3, AI-4, AI-6, Journeys A–C.
- task devision.xlsx: NDN row and collaborator rows.
- Google OR-Tools CP-SAT: https://developers.google.com/optimization/cp/cp_solver

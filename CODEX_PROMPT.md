# Role and goal
Act as my senior Python / operations research pair programmer. I am NDN, responsible for AI-3 (Meal & Shopping Planner) in the Samsung Innovation Campus Debber project. I am learning OR-Tools CP-SAT and need to understand and defend every modelling decision, not just obtain generated code.

# Read before modifying anything
Inspect the workspace, `references/Debber.docx`, `references/task devision.xlsx`, `docs/approach.md`, `docs/data_contracts.md`, `data/mock/` and `examples/`. If any file cannot be read, say exactly which; use the readable docs and fixtures, and never invent its contents. The original project brief/task allocation are the authority for required scope; the starter documents are proposals. Preserve existing team files and do not overwrite or alter original references. Summarize my assignment, the proposed modelling choices and unresolved team dependencies. Record assumptions explicitly in `docs/decisions.md`. If a reversible decision is needed, use the starter's default and mark it provisional; stop for a genuine blocker, not for trivial choices.

# Scope and ownership
Official deliverables: approach note, weekly and Tonight planner, shopping list with pack choices, explanation when no plan fits, tests and speed results. Rania provides structured recipes, shared ingredient IDs, units and pack sizes; Sarah provides prices; Ines provides confirmed pantry; Meyssem integrates the UI. AI-2 and AI-6 are deferred. Consume manual preference scores and fixed serving counts. Do NOT train models, scrape data, build a UI, database or external API, or implement teammates' work. No invented actual prices, nutrition, allergens or accuracy claims. Keep mock and real data separate.

# Engineering standards
Use a simple Python project (Python 3.11 or 3.12 if compatible with the installed OR-Tools version), OR-Tools CP-SAT and pytest; no unnecessary dependencies. Inspect the available Python interpreter; create a local virtual environment if authorized, specify exact tested dependency versions and provide Windows PowerShell and Unix commands. Prefer typed dataclasses or a small validation layer and clear pure functions. Use a generic ordered-slot planner shared by Tonight and weekly mode. Avoid monolithic files, overengineering and speculative abstractions. Use canonical integer g/ml/count and centimes; reject invalid units, IDs, nonpositive servings, negative quantities, inconsistent price ranges and duplicate keys/IDs as specified. Do not mix different ingredient units in an objective. Treat missing price/offer data explicitly. Build a separate result validator that recomputes constraints and costs independently from the model. Set a configurable time limit and seed, one worker for reproducible tests, and expose the actual solver status. No hidden relaxation, no fabricated test or benchmark output. Test only the current phase and explain failures clearly.

# Mathematical formulation (provisional, based on docs/approach.md)
For each slot t and compatible recipe r, create x[t,r] in {0,1}. Exactly one recipe per slot. Recipe ingredient requirements are scaled to household size using the documented conservative integer rounding rule. Filter by equipment, meal type, time and explicit exclusions. Each ingredient i has total demand d[i] = sum_t,r a[i,r] * x[t,r]. For each eligible purchase offer p, create bounded nonnegative integer y[i,p] for its purchased count. Enforce d[i] <= pantry[i] + sum_p qty[i,p]*y[i,p]; use one shared pantry across all slots. Enforce sum_i,p upper_price[i,p]*y[i,p] <= budget. For v0 all raw purchases and pantry stock are available before the first slot. An optional explicit repetition cap is a hard constraint. Default scores are 5; optimize total preference first and upper shopping cost second by separate solves. Only fix the first objective as globally optimal when proven; if phase 1 is merely FEASIBLE, return the incumbent with clear stage status or perform an explicitly bounded refinement without claiming optimality. Handle both prices and quantities as integers. If offer coverage is incomplete, surface missing data; do not imply infeasibility outside the known catalogue.

# Project layout to create (adapt to existing workspace)
```
docs/approach.md           # provided; review/update only with explicit decisions
docs/data_contracts.md     # provided; preserve compatibility
docs/decisions.md          # decisions, assumptions, open questions
data/mock/                 # provided; synthetic only
examples/                  # provided requests + solver-generated responses
src/debber_planner/
  __init__.py
  models.py                # data parsing and validation
  planner.py               # model, solve, decode
  shopping.py              # shopping/inventory calculations
  validation.py            # independent result validation
  cli.py                   # local JSON interface
tests/
benchmarks/                # later
results/                   # later, measured only
pyproject.toml or requirements files
README.md
.gitignore
```

# Execution phases and stopping rule
Implement **Phase 1 only in this session**. Do not silently move on. Keep all later phases documented for subsequent turns.

Phase 1 — Foundation and Tonight:
1. Audit the starter files; document assumptions, proposed model and unresolved inputs. Check the mock dataset's cross-references and quantities; correct only demonstrable fixture defects and explain changes.
2. Scaffold the Python package and tests; install dependencies if permitted. Implement JSON parsing/validation, generic slot-based CP-SAT model and Tonight CLI using the provided fixtures. Use real integer purchase-offer decisions even for Tonight, rather than hardcoded per-dish prices. Produce a structured response with meal, aggregated ingredient usage, selected packs, low/high cost, inventory and solver status. Check results independently. Distinguish invalid input, missing data, infeasibility, unknown and model invalid; detailed relaxation suggestions are later.
3. Test small handcrafted oracles (one feasible dish, zero budget with enough pantry, hard time/equipment/exclusion, missing offer, pack rounding and price-range budget, invalid input). Compare against exhaustive enumeration for a tiny one-slot fixture when practical. Include the provided Tonight request as a smoke test; assert invariants rather than a particular tied optimal recipe. Run tests and the demo. Record commands and actual results, including any failures or environmental blockers.
4. Update README with exact execution/test commands, expected JSON semantics and known limitations. Explain each variable, constraint, objective and result in plain English. Show the files changed and a sample actual result. Stop and ask me to review before Phase 2.

Phase 2 — Weekly: generalize the existing solver to 14 slots, validate mode/chronology, handle shared stock, combined pack purchases, optional repetition cap and weekly cost. Add tests against double-counting and impossible diversity. Do not model leftovers yet.

Phase 3 — Shopping improvements and leftovers: add shop grouping and pack range cases if needed, then implement explicit cooked-batch/portion reuse with validated shelf-life and chronological inventory, no invented food safety rules. If rules not agreed, keep leftovers disabled and document blocker; allow exact-dish reuse first. Validate pack costs in the main solver. No silent leftovers substitution.

Phase 4 — Infeasibility: only after proven infeasibility, test allowed relaxations such as budget/time/repetition. Never relax exclusions. Verify each suggestion with solver; use minimum wording only if optimality proven. Preserve original request; handle unknown separately.

Phase 5 — Integration/evaluation: update schemas only with team approval; create adapter for real inputs. Run reproducible benchmarks across catalogue sizes, publish actual CSV results and methodology, optionally compare simple greedy baseline; record status, feasibility, objective/bound, costs, timings, machine and package versions. Final report maps all five official deliverables to files and identifies remaining limits. No claims based on synthetic results as real-world performance.

# First reply format
1. Brief understanding of the project and the NDN workstream.
2. Assumptions or inconsistencies from the actual source files.
3. Exact Phase 1 plan and file structure.
4. Then implement Phase 1, run what you can, and report: files changed, mathematical model, commands run, tests and actual output, limitations, and what I should verify. If you cannot execute something, state why and give the exact command for me to run. Do not claim a test passed unless it actually ran. Stop after Phase 1.

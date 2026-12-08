# NDN implementation roadmap

Use one phase at a time. Keep the official approach note and data contract under version control. Validate the team interfaces early, then proceed with mock data while waiting for responses. Deadlines are not specified in the project files.

| Gate | Work | Evidence to verify before moving on |
|---|---|---|
| 0 | Read CP-SAT tutorial; review approach and contracts; send proposed schema to teammates | Can explain variables, constraints, objective and solver statuses; teammates have received schema |
| 1 | Paste CODEX_PROMPT.md; implement Tonight using synthetic fixtures | Demo and actual pytest results; meal fits budget/exclusions/equipment/time; pack cost reconciles with JSON; zero-budget and missing-offer cases work |
| 2 | Extend shared solver to weekly | 14 chronological slots; one pantry across week; full pack costs within budget; repetition cap tested |
| 3 | Pack/shop grouping and cooked leftover handling | Aggregation and integer packs correct; leftover batches conserved; no reuse before creation or past approved expiry; if rules absent document that reuse is disabled |
| 4 | Infeasibility explanations | Alternative feasibility verified; timeout distinct; no silent relaxation; original request unchanged |
| 5 | Real data integration, benchmarks and final handover | Input schemas validated; actual benchmark CSV, reproducible test suite, docs; all five assigned deliverables accounted for |

## Follow-up prompts (send separately only after reviewing previous gate)

**Phase 2:** Review the existing Phase 1 implementation, tests and decisions. Extend only the generic planner to 14 slots as specified in the master prompt. Preserve Tonight behavior. Use shared stock and joint purchase decisions, implement optional repetition cap, add validation and actual tests. Run weekly and Tonight demos; show independently verified costs and slot counts. Stop after Phase 2.

**Phase 3:** Review the agreed team data and Phase 2. Complete shop grouping and pack edge cases, then implement cooked-batch leftovers only with validated reuse rules and expiry. Model production/consumption chronology and conservation; don't conflate raw stock and cooked leftovers or double count ingredients. If the rules are unresolved, implement only approved behavior and report the blocker. Run regression and new tests. Stop.

**Phase 4:** Implement structured infeasibility diagnoses and solver-validated budget/time/repetition alternatives for proven INFEASIBLE only. Preserve hard exclusions, distinguish invalid/missing data and UNKNOWN, and test scenarios requiring multiple changes. Label minimum budget only when proven optimal. Run tests and demo; stop.

**Phase 5:** Audit the five deliverables. Integrate team-approved inputs without breaking the contract. Run reproducible correctness checks and benchmarks using both synthetic and approved real data if available; record actual times, statuses, objectives and bounds, validation results and environment. Produce a concise evaluation report, README and handover notes. Report limitations honestly.

## Message to collaborators (draft)
Hey Rania, Sarah, Ines and Meyssem! I'm starting the AI-3 meal/shopping planner and drafted a shared JSON data contract so I can implement it without blocking on the other components. Rania, could you check the ingredient IDs, units, recipe servings/quantities, equipment and pack sizes? Sarah, can you confirm whether prices will be per pack or per loose quantity and whether we'll have ranges or fixed prices? Ines and Meyssem, could you check the pantry and household request/response fields? For now I'm using mock data, fixed portions and manual preference scores since AI-2 and AI-6 are postponed. The draft proposes using upper estimated prices for the budget; please flag changes. I also need us to agree on the MVP scope, objective priority, leftover rules and deadline. I'll share `docs/data_contracts.md` and sample JSON files.

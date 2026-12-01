# Test Plan

## Objective
Evaluate whether SolidEdge-MCP can create, modify, inspect and verify CAD models reliably.

## Test phases
1. Environment and dependencies — complete.
2. MCP and Solid Edge connections — complete.
3. Basic document lifecycle — complete (create, save, copy, close, reopen).
4. Sketches and geometry — started; sketch read-back limited (TC-017).
5. Part features — started; extrude, cut, hole, pattern, fillet and chamfer verified by geometry queries.
6. Sheet metal — not tested.
7. Assemblies — started; component colour only (TC-010, TC-011).
8. Drafting and export — started; draft-to-3D blocked by unreadable view data (TC-027).
9. Invalid inputs, limits and recovery — started; fillet/chamfer validation and radius limit tested.
10. Overall capability assessment — pending.

Planned operations are not claims of support.

## Test outcomes
- **PASS:** Result achieved and verified in Solid Edge.
- **FAIL:** Attempted operation did not achieve the expected result.
- **BLOCKED:** A tool limitation or prerequisite prevented completion.
- **INCONCLUSIVE:** Evidence was insufficient to decide.

## Test requirements
Use test files or copies. Record versions, tool responses, actual model results and evidence. Preserve test IDs. A successful tool response alone does not prove the model is correct.

## Next steps
Continue limit tests (large values/patterns, zero-size or unclosed sketches, invalid paths), then sheet metal, assemblies beyond colour, drafting and export. Revisit TC-011 when reference RGB is available. Retest TC-027 after screenshots are supplied or SG-011 to SG-013 are implemented.

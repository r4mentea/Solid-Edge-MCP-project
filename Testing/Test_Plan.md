# Test Plan

## Objective
Test whether SolidEdge-MCP can create, modify, inspect and verify CAD models reliably.

## Test phases
1. Environment and dependencies — complete.
2. MCP and Solid Edge connections — complete.
3. Document lifecycle: complete for basic cases (create, save, copy, close, reopen).
4. Sketches and geometry: started (rectangle and circle sketches; read-back is limited, TC-017).
5. Part features: started (extrude, cut, hole, pattern, fillet, chamfer, verified by geometry queries).
6. Sheet metal.
7. Assemblies: started (component colour only, TC-010 and TC-011).
8. Drafting and export.
9. Invalid inputs, limits and recovery: started (fillet and chamfer values, fillet radius limit).
10. Overall capability assessment.

Planned operations are not claims of support.

## Test outcomes
- **PASS** — Result achieved and verified in Solid Edge.
- **FAIL** — Operation attempted but expected result not achieved.
- **BLOCKED** — A prerequisite prevented the test.
- **INCONCLUSIVE** — Evidence was insufficient to decide.

## Test requirements
Use test files or copies. Record the Solid Edge and server versions, tool responses, actual model result and relevant evidence. Preserve existing test IDs. Never treat a success response alone as proof of a correct model.

## Current next steps
Continue limit tests (very large values, large pattern counts, zero-size and unclosed sketches, invalid file paths), then sheet metal, assemblies beyond colour, drafting and export. Revisit TC-011 when the reference colour can be read or the user supplies its RGB value. Retest TC-027 after screenshots are supplied or SG-011 to SG-013 are implemented.

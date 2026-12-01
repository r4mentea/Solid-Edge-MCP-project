# Test Results

## Summary
| Outcome | Count |
|---|---:|
| PASS | 21 |
| FAIL | 2 |
| BLOCKED | 2 |
| INCONCLUSIVE | 2 |
| **Total** | **27** |

## Test register
| ID | Date | Test | Result | Error |
|---|---|---|---|---|
| TC-001 | 2026-11-25 | Python environment and pytest discovery | PASS | — |
| TC-002 | 2026-11-25 | Claude Desktop to MCP server | PASS | ERR-003 |
| TC-003 | 2026-11-25 | MCP connection to running Solid Edge | PASS | — |
| TC-004 | 2026-11-25 | diagnose_api with no document open | FAIL | ERR-001 |
| TC-005 | 2026-11-25 | Bring Solid Edge window to foreground | INCONCLUSIVE | ERR-002 |
| TC-006 | 2026-11-25 | Create blank part | PASS | — |
| TC-007 | 2026-11-25 | diagnose_api with blank part open | PASS | — |
| TC-008 | 2026-11-25 | Close blank part without saving | PASS | — |
| TC-009 | 2026-11-25 | Tools, prompts and resources visibility | INCONCLUSIVE | — |
| TC-010 | 2026-11-26 | Change assembly tube colour to yellow | PASS | — |
| TC-011 | 2026-11-26 | Match tube colour to reference component | BLOCKED | ERR-004 |
| TC-012 | 2026-11-26 | Save a new part to the test folder | PASS | — |
| TC-013 | 2026-11-26 | Overwrite protection on a repeat save | PASS | — |
| TC-014 | 2026-11-26 | Save a copy under a new name | PASS | — |
| TC-015 | 2026-11-26 | Close and reopen a saved part | PASS | — |
| TC-016 | 2026-11-26 | Sketch a 100 x 50 mm rectangle on the Top plane | PASS | — |
| TC-017 | 2026-11-26 | Read back sketch geometry | FAIL | ERR-005 |
| TC-018 | 2026-11-26 | Extrude the sketch 20 mm and verify the solid | PASS | — |
| TC-019 | 2026-11-26 | Cut with a circle partly overlapping the block | PASS | — |
| TC-020 | 2026-11-26 | Centered 20 mm hole by sketch and cut | PASS | — |
| TC-021 | 2026-11-26 | Fillet all edges, 2 mm | PASS | — |
| TC-022 | 2026-11-26 | Chamfer all edges of a plain block, 2 mm | PASS | — |
| TC-023 | 2026-11-26 | Invalid inputs: no sketch, negative, oversize and zero values | PASS | ERR-006, ERR-007 |
| TC-024 | 2026-11-26 | Create an 8 mm hole with the hole tool | PASS | — |
| TC-025 | 2026-11-26 | Rectangular pattern of a hole (10 holes) | PASS | — |
| TC-026 | 2026-11-26 | Find the fillet radius limit | PASS | ERR-006 |
| TC-027 | 2026-11-27 | 3D part from 2D draft (sbddaan_yc.dft) | BLOCKED | ERR-008 |

## Test evidence

- **TC-001:** Windows 11 setup completed; Python 3.11.9 verified; `uv sync --all-extras` and pytest collection succeeded. Tests were collected, not run.
- **TC-002–003:** Claude Desktop launched the local server after a full restart; server connected to Solid Edge 2026 build `226.00.08.04`.
- **TC-004–009:** `diagnose_api` failed without an open document but worked with a blank part. Window activation did not bring Solid Edge forward. Tool/resource visibility was only partly verified (119 tools found by search, about 44 shown in client, 4 prompts in server source).
- **TC-010–011:** `set_component_appearance` set `Tube 1.par:1` to yellow (RGB 255,255,0), visually confirmed; assembly not saved. Reference `oilsprt.asm:1` colour could not be read, so exact matching was blocked. Gold was only an unverified estimate.
- **TC-012–015:** Saved `TC010_part.par`; repeat save with overwrite disabled was safely rejected without a modal dialog; `copy_as` created `TC013_copy.par` without changing the active document; saved part closed and reopened successfully. Files stayed in the separate `SE_MCP_Tests` folder.
- **TC-016:** Created a 100 x 50 mm rectangle on the Top plane. Sketch close returned validation code -103; subsequent extrusion confirmed the profile was usable.
- **TC-017:** `get_geometry` reported four `PyIDispatch` elements but no types or coordinates; sketch read-back failed.
- **TC-018:** Extruded 20 mm. `query_body` confirmed a 100 x 50 x 20 mm block: volume 0.0001 m³, surface area 0.016 m², bounding box [0,0,0] to [0.1,0.05,0.02].
- **TC-019–020:** Through-cuts matched predicted volumes: quarter-circle corner cut left 9.8429e-5 m³; centered 20 mm hole left 9.2146e-5 m³. `point_inside` confirmed the hole centre was empty.
- **TC-021:** 2 mm all-edge fillet succeeded; faces increased from 8 to 35 and volume decreased by about 686 mm³.
- **TC-022:** 2 mm all-edge chamfer succeeded; resulting 26 faces and volume matched the corner formula. Returned edge count 24 for a 12-edge block remains unexplained.
- **TC-023:** Missing-sketch, negative/oversized fillet and zero chamfer inputs were rejected without hanging or changing the 26-face model. COM errors did not explain the invalid values; the missing-sketch message named a nonexistent `create_sketch` tool.
- **TC-024:** 8 mm diameter, 20 mm deep hole succeeded; volume reduction matched pi × (0.004 m)² × 0.02 m.
- **TC-025:** Patterned `ExtrudedCutout_1` into 10 holes. Volume reduction matched 10 holes. The guessed feature name `Hole 1` failed but returned available names; `list_features` is a resource, not a tool.
- **TC-026:** On a 100 x 50 x 20 mm block, 10 mm all-edge fillets succeeded; 10.1 mm failed and left the model unchanged. This suggests a limit of half the thinnest dimension; tested through the server only.
- **TC-027:** **BLOCKED, not a failed build.** Opened `sbddaan_yc.dft` (Draft, 6 views). `query_sheet` returned 19 dimensions as value/name only (mm, plus one angle of 2.0944 rad), zero `lines2d`, and 36 objects by name only. View shapes and dimension meaning were unreadable; no part was made and the draft was unchanged. Workaround: user supplies screenshots. See ERR-008.

## Test environment
- TC-002–009: Windows 11, Solid Edge 2026 build 226.00.08.04, server commit `49384d0`, Python 3.11.9, Claude Desktop 6.28899.6.
- TC-010–011: Same environment; Solid Edge training assembly; no assembly changes saved.
- TC-012–027: Same environment; test files kept in `SE_MCP_Tests`, separate from the upstream clone. Unsaved parts were closed without saving.
- TC-000 was an initial setup checkpoint, superseded by TC-002 and TC-003; it is not counted.

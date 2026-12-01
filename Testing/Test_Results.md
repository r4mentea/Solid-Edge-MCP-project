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
| TC-012 | 2026-11-26 | Save a new part to the test folder | PASS | None |
| TC-013 | 2026-11-26 | Overwrite protection on a repeat save | PASS | None |
| TC-014 | 2026-11-26 | Save a copy under a new name | PASS | None |
| TC-015 | 2026-11-26 | Close and reopen a saved part | PASS | None |
| TC-016 | 2026-11-26 | Sketch a 100 x 50 mm rectangle on the Top plane | PASS | None |
| TC-017 | 2026-11-26 | Read back sketch geometry | FAIL | ERR-005 |
| TC-018 | 2026-11-26 | Extrude the sketch 20 mm and verify the solid | PASS | None |
| TC-019 | 2026-11-26 | Cut with a circle that partly overlaps the block | PASS | None |
| TC-020 | 2026-11-26 | Centered 20 mm hole by sketch and cut | PASS | None |
| TC-021 | 2026-11-26 | Fillet all edges, 2 mm | PASS | None |
| TC-022 | 2026-11-26 | Chamfer all edges of a plain block, 2 mm | PASS | None |
| TC-023 | 2026-11-26 | Invalid inputs: no sketch, negative, oversize and zero values | PASS | ERR-006, ERR-007 |
| TC-024 | 2026-11-26 | Create an 8 mm hole with the hole tool | PASS | None |
| TC-025 | 2026-11-26 | Rectangular pattern of a hole (10 holes) | PASS | None |
| TC-026 | 2026-11-26 | Find the fillet radius limit | PASS | ERR-006 |
| TC-027 | 2026-11-27 | 3D part from 2D draft (sbddaan_yc.dft) | BLOCKED | ERR-008 |

## Test details

### TC-001 — Environment check
Windows 11 environment prepared. `uv sync --all-extras` completed; Python 3.11.9 verified; `uv run pytest --collect-only -q` completed. Tests were collected, not executed. Evidence: user-confirmed command results.

### TC-002 — MCP client connection
Claude Desktop launched the local `solidedge` server. It appeared as running after a full quit and restart. First restart did not show it. See ERR-003.

### TC-003 — Solid Edge connection
Connected to the running Solid Edge 2026 instance without launching another instance or changing documents. Response reported build `226.00.08.04`; user confirmed the version.

### TC-004 — diagnose_api without a document
Returned `{"error":"No active document"}`. Retested successfully with a blank part in TC-007. See ERR-001.

### TC-005 — Window activation
Tool returned `{"status":"activated"}`, but the user saw only a taskbar flash; the window did not come forward. Result remains inconclusive. See ERR-002.

### TC-006 — Create blank part
`create_document` returned Part1. User confirmed the blank part opened and no other documents were affected.

### TC-007 — diagnose_api with a document
Returned diagnostic data with a blank part open. Output included verbose Python internals and `CDispatch`.

### TC-008 — Close blank part
`close_document` returned `{"status":"closed","document":"Part1","saved":false}`. User confirmed Part1 closed.

### TC-009 — Client capability visibility
Tool search listed 119 tools; the client menu showed about 44 items; upstream source at commit `49384d0` defined 4 prompts. Resource visibility was not fully verified.

### TC-010 — Change tube colour
In `seaabtb_yc.asm`, `Tube 1.par:1` was identified at index 2. `set_component_appearance` applied RGB 255,255,0 and returned `MCP FFFF00`. Follow-up query and user visual check confirmed yellow. Assembly was not saved.

### TC-011 — Match reference colour
The reference `oilsprt.asm:1` was at index 1. Tested queries returned empty style, null face_style, zero bodies, and no colour through info/tree/sub-occurrences. Gold (255,215,0) was tried but not verified as a match. Blocked because the reference colour could not be read. See ERR-004.

### TC-012: Save a new part to the test folder
`save_document` (`method: save`, `overwrite: false`) on a new blank part returned `{"status":"saved","path":"C:\\Users\\<username>\\GitHub\\SE_MCP_Tests\\TC010_part.par","name":"TC010_part.par"}`. User confirmed the file appeared in the test folder and the document was renamed in Solid Edge.

### TC-013: Overwrite protection on a repeat save
Saving to the same path again with `overwrite: false` returned `{"error":"C:\\Users\\<username>\\GitHub\\SE_MCP_Tests\\TC010_part.par already exists. Solid Edge would raise a modal overwrite prompt, which blocks the server until somebody clicks it. Pass overwrite=true to replace the file, or choose another path.","path":"C:\\Users\\<username>\\GitHub\\SE_MCP_Tests\\TC010_part.par","exists":true}`. No pop-up appeared and the server stayed responsive. This is protective behaviour working as designed.

### TC-014: Save a copy under a new name
`save_document` (`method: copy_as`) returned `{"status":"copy_saved","path":"C:\\Users\\<username>\\GitHub\\SE_MCP_Tests\\TC013_copy.par","active_document":"TC010_part.par"}`. User confirmed the second file exists. The open document stayed `TC010_part.par`.

### TC-015: Close and reopen a saved part
`close_document` (`save: false`) returned `{"status":"closed","document":"TC010_part.par","saved":false}`. `open_document` then returned `{"status":"opened","path":"C:\\Users\\<username>\\GitHub\\SE_MCP_Tests\\TC010_part.par","name":"TC010_part.par","type":"Part"}`. User confirmed the part reopened.

### TC-016: Rectangle sketch on the Top plane
On a new part, `manage_sketch` (create, plane Top) returned `{"status":"created","plane":"Top","sketch_id":"ProfileSet_1"}`. `draw` rectangle from (0,0) to (0.1,0.05) m (units are meters) returned `{"status":"created","type":"rectangle","corner1":[0.0,0.0],"corner2":[0.1,0.05],"lines":4}`. Closing the sketch (`closed: true`) returned `validation_code: -103` with the note `"Profile.End returned -103 (0 = clean close). Often benign (e.g. auto-connected polyline endpoints), but verify the next feature actually created geometry."` Later circle sketches closed with code 0. User confirmed the 100 x 50 mm rectangle on the Top plane. The -103 proved benign in TC-018.

### TC-017: Read back sketch geometry
`manage_sketch` (`get_geometry`) returned `{"status":"ok","num_elements":4,"elements":[{"index":0,"type":"PyIDispatch"},{"index":1,"type":"PyIDispatch"},{"index":2,"type":"PyIDispatch"},{"index":3,"type":"PyIDispatch"}]}`. The count is correct (4 lines) but no element types or coordinates were returned, so the geometry could not be read back. See ERR-005.

### TC-018: Extrude and verify
`create_extrude` (Normal, finite, 0.02 m, Add) returned `{"status":"created","type":"extrude","distance":0.02,"operation":"Add","direction":"Normal"}`. `query_body` reported 1 body, bounding box min [0,0,0] and max [0.1,0.05,0.02], volume 0.0001 m³ and surface area 0.016 m², all matching a 100 x 50 x 20 mm block. Reported mass assumes a default density because no material was assigned.

### TC-019: Cut with a partly overlapping circle
A circle of radius 0.01 m centered at the origin (a corner of the block, so a quarter overlaps) was closed with `validation_code: 0`. `create_extruded_cutout` (Normal, through_all) returned `{"status":"created","type":"extruded_cutout_through_all","direction":"Normal"}`. Volume fell from 1.0e-4 to 9.8429e-5 m³, matching the predicted quarter-circle cut.

### TC-020: Centered 20 mm hole by sketch and cut
A circle of radius 0.01 m centered at (0.05, 0.025) was cut through all. Volume became 9.2146e-5 m³, matching the prediction, and `point_inside` at the hole centre returned `{"is_inside":false,"point":[0.05,0.025,0.01]}`.

### TC-021: Fillet all edges, 2 mm
On the part from TC-020, `create_round` (`all_edges`, radius 0.002) returned `{"status":"created","type":"round","radius":0.002,"edge_count":34}`. Faces rose from 8 to 35 and volume fell by about 686 mm³, consistent with a 2 mm radius on the convex edges.

### TC-022: Chamfer all edges of a plain block, 2 mm
A 100 x 50 x 20 mm block from `create_primitive` (`box_two_points`) returned `{"status":"created","type":"box","method":"by_two_points","corner1":[0.0,0.0,0.0],"corner2":[0.1,0.05,0.02]}`. `create_chamfer` (`equal`, 0.002) returned `{"status":"created","type":"chamfer","distance":0.002,"edge_count":24}`. The block then had 26 faces as predicted and its volume matched the exact corner formula. The reported `edge_count` of 24 for a 12-edge box is not explained; its meaning was not established.

### TC-023: Invalid inputs
On disposable blocks, all four were rejected and nothing hung. The block still had 26 faces afterwards (unchanged).
- Draw a circle with no sketch open: `{"error":"No active sketch. Call create_sketch() first"}` (ERR-007).
- `create_round` radius -0.002: `{"error":"COM error 0x80004005 (E_FAIL): Exception occurred.","hresult":"0x80004005"}` (ERR-006).
- `create_round` radius 5 (meters) on a 100 mm block: the same `E_FAIL` error (ERR-006).
- `create_chamfer` distance 0: `{"error":"COM error 0x80004002 (E_NOINTERFACE): Exception occurred.","hresult":"0x80004002"}` (ERR-006).
These were tested through the server only; the same values were not tried by hand in Solid Edge.

### TC-024: Create an 8 mm hole
On the chamfered block from TC-022, `create_hole` (finite, diameter 0.008, depth 0.02, plane_index 1, x 0.02, y 0.025) returned `{"status":"created","type":"hole","position":[0.02,0.025],"diameter":0.008,"depth":0.02,"hole_type":"Simple"}`. Volume fell from 9.868267e-5 to 9.7677e-5 m³, matching pi x (0.004)² x 0.02.

### TC-025: Rectangular pattern of a hole
`create_pattern` with the guessed name `Hole 1` returned `{"error":"Feature 'Hole 1' not found.","available_features":["Box_1","Chamfer_1","ExtrudedCutout_1","RefPlane_1","RefPlane_2","RefPlane_3"]}`, so the hole feature is named `ExtrudedCutout_1`. Retried with that name (`rectangular_ex`, plane_index 1, x_count 5, x_spacing 0.015, y_count 2, y_spacing 0.015): `{"status":"created","type":"pattern_rectangular_ex","feature":"ExtrudedCutout_1","x_count":5,"y_count":2,"x_spacing":0.015,"y_spacing":0.015,"plane_index":1,"name":"Pattern_1"}`. Volume became 8.86296e-5 m³, exactly 10 holes removed. Tool descriptions say "see list_features", but that exists only as an MCP resource, not as a tool (see SG-009). The error listing the available names was a useful workaround.

### TC-026: Find the fillet radius limit
On fresh plain 100 x 50 x 20 mm blocks with all 12 edges filleted: radius 0.009 returned `created` (`edge_count` 24); radius 0.01 returned `created` (`edge_count` 24) with valid geometry (10 faces: 2 planar, 4 cylindrical, 4 spherical, the 20 mm sides fully consumed); radius 0.0101 returned `{"error":"COM error 0x80004005 (E_FAIL): Exception occurred.","hresult":"0x80004005"}` and the block stayed unchanged (6 faces). The limit is 10 mm, half the thinnest dimension. This is consistent with geometry, so it is probably a Solid Edge rule, but it was tested through the server only. The failure message gives no reason (ERR-006).

### TC-027: 3D part from a 2D draft
**Result: BLOCKED** (tool limitation, not a failed build). Opened `sbddaan_yc.dft` (Draft, 6 views). `query_sheet` returned 19 dimensions as value and name only (mm, plus one angle of 2.0944 rad), 0 `lines2d`, and 36 objects by name only. Shapes and dimension meaning were unreadable, so no part was made. Draft unchanged. **Workaround:** User supplies screenshots. See ERR-008.

## Test environment
TC-002 to TC-009: Windows 11, Solid Edge 2026 build 226.00.08.04, server commit `49384d0`, Python 3.11.9, Claude Desktop 6.28899.6.  
TC-010 and TC-011 used the same environment and the Solid Edge training assembly. Neither test saved changes to the assembly file.

TC-012 to TC-026 used the same environment. Files were saved only to the separate test folder `SE_MCP_Tests` next to (not inside) the upstream clone, and unsaved test parts were closed without saving. The Windows username is shown as `<username>`.

TC-000 was an initial setup checkpoint. It was superseded by TC-002 and TC-003 and is not included in the test count.

# Error Log

## Summary
8 errors recorded: 7 Low, 1 High. No crash, data loss or model corruption was observed.

| ID | Test | Issue | Severity | Status |
|---|---|---|---|---|
| ERR-001 | TC-004 | diagnose_api requires an open document | Low | Expected limitation |
| ERR-002 | TC-005 | activate did not bring window forward | Low | Investigating |
| ERR-003 | TC-002 | Server absent after first restart | Low | Workaround found |
| ERR-004 | TC-011 | Reference component colour could not be read | Low* | Investigating |
| ERR-005 | TC-017 | Sketch get_geometry returns only a count | Low | Open |
| ERR-006 | TC-023, TC-026 | Invalid numbers return raw COM errors with no reason | Low | Open |
| ERR-007 | TC-023 | Error message names a tool that does not exist | Low | Open |
| ERR-008 | TC-027 | Draft geometry and dimension meaning not readable | High | Open |

*The error log's operational severity is Low; the related design-work impact is assessed as P1 High in [the flaws report](../FLAWS_AND_MCP_LIMITATIONS.md).

## ERR-001 — No active document
**Tool:** `diagnose_api`  
**Response:** `{"error":"No active document"}`  
**Cause:** No document was open. With a blank part open, the tool returned data (TC-007).  
**Workaround:** Open a document first.

## ERR-002 — Window activation
**Tool:** `manage_connection`, action `activate`  
**Response:** `{"status":"activated"}`  
**Observed:** Solid Edge taskbar icon flashed, but the window did not come forward (twice).  
**Workaround:** Click the taskbar icon. Windows focus rules are a possible cause, not confirmed.

## ERR-003 — Server missing after restart
**Environment:** Claude Desktop 6.28899.6, Windows 11  
**Observed:** Local MCP servers list was empty after the first restart, although the config entry was present.  
**Workaround:** Fully quit Claude Desktop from the tray and restart it. Server then appeared as running. Cause not isolated.

## ERR-004 — Cannot read component colour
**Tool:** `query_component`  
**Model:** `seaabtb_yc.asm`, reference `oilsprt.asm:1`  
**Observed:** `style` returned empty; `face_style` returned null; `bodies` returned zero bodies. Other tested query paths exposed no colour value.  
**Impact:** TC-011 could not match or verify the reference colour.  
**Workaround:** User reads RGB in Solid Edge and supplies it.  
**Cause:** Missing read capability confirmed for tested query paths; source-level cause unknown.

## ERR-005: Sketch geometry cannot be read back
**Tool:** `manage_sketch`, action `get_geometry`  
**Response:** `{"status":"ok","num_elements":4,"elements":[{"index":0,"type":"PyIDispatch"},{"index":1,"type":"PyIDispatch"},{"index":2,"type":"PyIDispatch"},{"index":3,"type":"PyIDispatch"}]}`  
**Observed:** The element count was right (a 4-line rectangle) but no element types or coordinates were returned.  
**Impact:** Sketch contents cannot be verified by read-back.  
**Workaround:** Verify the result after the feature with `query_body` (bounding box, volume, face counts), which worked well in TC-018 to TC-026.  
**Cause:** Not determined.

## ERR-006: Invalid numbers return raw COM errors
**Tools:** `create_round`, `create_chamfer`  
**Responses:** Radius -0.002 and radius 5 returned `{"error":"COM error 0x80004005 (E_FAIL): Exception occurred.","hresult":"0x80004005"}`. Radius 0.0101 on a 20 mm-thick block returned the same. Chamfer distance 0 returned `{"error":"COM error 0x80004002 (E_NOINTERFACE): Exception occurred.","hresult":"0x80004002"}`.  
**Observed:** Negative, zero and too-large values were all rejected, but with no reason. The model was left unchanged each time.  
**Impact:** A user or AI cannot tell which value was wrong.  
**Workaround:** Use positive values and keep a fillet radius at or below half the thinnest dimension (TC-026).  
**Cause:** The server appears not to validate numbers before calling Solid Edge. This is inferred from the responses and not confirmed in the source.

## ERR-007: Error message names a tool that does not exist
**Tool:** `draw`  
**Response:** `{"error":"No active sketch. Call create_sketch() first"}`  
**Observed:** There is no `create_sketch` tool; sketches are created with `manage_sketch` and `action: create`.  
**Workaround:** Use `manage_sketch` with `action: create`.  
**Cause:** Likely an outdated message after tools were merged. Not confirmed.


## ERR-008: Draft geometry and dimensions not readable
**Tool:** `query_sheet`  
**Observed:** Dimensions are returned as value and name only, without view, anchor or orientation. No lines are returned inside drawing views.  
**Cause:** Server coverage gap. Code at commit `49384d0` reads sheet-level data only; no tool covers view geometry, scale, orientation or the linked model. Whether the Solid Edge API exposes this data has not been checked.  
**Workaround:** User supplies screenshots.

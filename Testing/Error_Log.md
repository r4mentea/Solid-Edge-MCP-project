# Error Log

## Summary
8 errors: **7 Low, 1 High**. No crash, data loss or model corruption was observed.

| ID | Test | Issue | Severity | Status |
|---|---|---|---|---|
| ERR-001 | TC-004 | diagnose_api requires an open document | Low | Expected limitation |
| ERR-002 | TC-005 | activate did not bring window forward | Low | Investigating |
| ERR-003 | TC-002 | Server absent after first restart | Low | Workaround found |
| ERR-004 | TC-011 | Reference component colour could not be read | Low* | Investigating |
| ERR-005 | TC-017 | Sketch get_geometry returns no geometry details | Low | Open |
| ERR-006 | TC-023, TC-026 | Invalid numbers return raw COM errors | Low | Open |
| ERR-007 | TC-023 | Error message names a nonexistent tool | Low | Open |
| ERR-008 | TC-027 | Draft view geometry and dimension meaning unreadable | High | Open |

*ERR-004 is Low as a tool error; its design-work impact is P1 High in the [flaws report](../FLAWS_AND_MCP_LIMITATIONS.md).

## Details

- **ERR-001 — No active document:** `diagnose_api` returns `No active document` when no file is open; it works with a blank part (TC-007). Workaround: open a document.
- **ERR-002 — Window activation:** `manage_connection: activate` reports success, but the taskbar only flashes. Workaround: click the taskbar icon. Windows focus rules may be involved; unconfirmed.
- **ERR-003 — Server missing after restart:** Claude Desktop did not show the configured server after the first restart. Fully quitting from the tray and restarting restored it; cause unknown.
- **ERR-004 — Component colour unreadable:** Tested `query_component` and related paths returned empty style, null face_style, zero bodies or no colour. TC-011 could not match `oilsprt.asm:1`. Workaround: user reads and supplies RGB. Source-level cause unknown.
- **ERR-005 — Sketch geometry unreadable:** `manage_sketch: get_geometry` returned four `PyIDispatch` objects but no element types or coordinates. Verify resulting features with `query_body`; cause undetermined.
- **ERR-006 — Invalid numeric inputs:** Negative/oversized fillet values and zero chamfer distance returned COM `E_FAIL` or `E_NOINTERFACE` without explaining why. Model remained unchanged. Use positive values; TC-026 found 10 mm worked and 10.1 mm failed on a 20 mm-thick block. Missing input validation is suspected, not source-confirmed.
- **ERR-007 — Stale tool name:** `draw` says to call `create_sketch()`, which does not exist. Use `manage_sketch` with `action: create`; likely an outdated message.
- **ERR-008 — Draft view data unavailable:** `query_sheet` returns dimensions as value/name only, without owning view, anchor or orientation; no drawing-view lines are returned. At server commit `49384d0`, code reads sheet-level data only and has no tool for view geometry, scale, orientation or linked model. Solid Edge API support is unchecked. Workaround: user supplies screenshots.

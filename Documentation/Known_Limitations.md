# Known Limitations

## Upstream limitations
The [upstream SolidEdge-MCP project](https://github.com/tylerwagler/SolidEdge-MCP) documents operations it avoids because of API defects, crash risks or UI-only selection. Check its current documentation.

## Observed in this evaluation
- **Component colour:** Tested queries could not read a reference component's colour, blocking exact matching (TC-011, ERR-004). See [FLAW-001](../FLAWS_AND_MCP_LIMITATIONS.md).
- **Sketch geometry:** `get_geometry` returned an element count but no types or coordinates (TC-017, ERR-005).
- **Draft geometry:** `query_sheet` returned dimensions without view/anchor/orientation, no drawing-view lines and objects by name only. Draft-to-3D was blocked (TC-027, ERR-008).
- **Numeric validation:** Negative, zero and oversized values returned raw COM errors without explanations (TC-023, TC-026, ERR-006).
- **Fillet limit:** On a 100 x 50 x 20 mm block, 10 mm all-edge fillets worked; 10.1 mm failed. Tested through the server only (TC-026).
- **Feature discovery:** `list_features` is a resource, not a tool. A failed feature-name lookup lists available names (TC-025, SG-009).
- **Sketch close:** A rectangle returned validation code -103, but extrusion succeeded (TC-016, TC-018).
- **Overwrite protection:** Saving an existing path is refused unless `overwrite` is enabled, avoiding a blocking modal prompt (TC-013).

Assemblies beyond colour, sheet metal and export remain untested. See the [test plan](../Testing/Test_Plan.md).

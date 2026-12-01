# Known Limitations

## Upstream-documented
The upstream [SolidEdge-MCP project](https://github.com/tylerwagler/SolidEdge-MCP) identifies operations it refuses because of Solid Edge API defects, crash risks or UI-only selection requirements. Check upstream documentation for the current list.

## Observed in this evaluation
- **Component colour read-back:** Tested query paths did not return the reference component's colour. This blocked exact colour matching in TC-011. See ERR-004 and [FLAW-001](../FLAWS_AND_MCP_LIMITATIONS.md).
- **Sketch read-back:** \`get_geometry\` returned only a count of elements, with no types or coordinates (TC-017, ERR-005). Result checks used \`query_body\` instead.
- **Numeric validation:** Negative, zero and oversized values were rejected with raw COM errors and no reason (TC-023, TC-026, ERR-006).
- **Fillet radius limit:** With all edges of a 100 x 50 x 20 mm block filleted, 10 mm worked and 10.1 mm failed, which is half the thinnest dimension (TC-026). Tested through the server only.
- **Feature names:** The hole tool created a feature named \`ExtrudedCutout_1\`. Tool descriptions refer to \`list_features\`, which exists only as a resource, so a tool-only client must discover names from an error message (TC-025, SG-009).
- **Rectangle sketches:** Closing a drawn rectangle returned validation code -103, which was benign because the extrusion succeeded (TC-016, TC-018).
- **Designed protection:** Saving over an existing file is refused unless \`overwrite\` is set, which avoids a modal pop-up that would block the server (TC-013).

Some design-work areas remain untested (assemblies beyond colour, sheet metal, drafting, export). See [Test Plan](../Testing/Test_Plan.md).

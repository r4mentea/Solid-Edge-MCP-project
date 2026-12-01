# High-Priority Design-Work Flaws

Confirmed P1 (High) and P0 (Critical) issues affecting CAD design work are listed here. Setup and connection issues remain in the test records.

## Summary
- **P1 High: 2 confirmed**
- **P0 Critical: 0 confirmed**

## FLAW-001 — Cannot read a reference component's colour

**Priority:** P1 High  
**Evidence:** TC-010, TC-011; ERR-004; SG-005

The server changed the tube colour to yellow in TC-010. In TC-011, tested query options could not read the reference component `oilsprt.asm:1` colour, so the AI could not match it exactly. Gold was an unverified estimate.

**Impact:** The AI can set a colour but cannot reliably read, copy or verify a reference colour.

**Needed:** A read-only appearance query returning effective colour (for example RGB), style and assignment level, plus read-back.

**Workaround:** User reads the RGB value in Solid Edge and supplies it. Visual verification is still required.

The missing read capability is confirmed for the query paths tested. The underlying source-code cause is unknown.

## FLAW-002 — Cannot interpret 2D draft geometry to create a 3D part

**Priority:** P1 High  
**Evidence:** TC-027; ERR-008; SG-011 to SG-013

In TC-027, the server opened `sbddaan_yc.dft` (six views), but `query_sheet` returned dimensions only as values and names, no drawing-view lines, and objects by name only. The view shapes and dimension meaning could not be interpreted, so a 3D part could not be created. The draft remained unchanged.

**Impact:** The AI cannot use the tested draft data to understand the 2D design and build its corresponding 3D part. This blocks a core drawing-to-model workflow.

**Needed:** Read dimensions with their owning view, anchors and orientation; expose drawing-view lines, arcs and circles with scale/orientation; and provide sheet image capture.

**Workaround:** User supplies screenshots for visual interpretation. This does not provide structured geometry or guarantee that the model can be created accurately.

The limitation is confirmed in the tested server workflow. Whether the Solid Edge API exposes the missing data, and whether additional server implementation can retrieve it, has not been checked.

## Critical issues
None confirmed.

## Next areas to test
These are unverified investigation areas, not confirmed flaws:
- Read back feature dimensions and properties after edits.
- Edit existing features and parameters.
- Identify intended faces and edges for holes, fillets and chamfers.
- Read assembly component properties.
- Verify resulting model geometry after changes.

Add a finding only when test evidence shows a material design-work impact.

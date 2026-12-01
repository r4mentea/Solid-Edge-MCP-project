# Suggestions and Workarounds

| ID | Related test | Suggestion | Benefit | Status |
|---|---|---|---|---|
| SG-001 | TC-004 | Return connection status even when no document is open | Clearer diagnostics | Proposed |
| SG-002 | TC-007 | Remove Python internals from diagnostic output | Easier to read | Proposed |
| SG-003 | TC-009 | Add a tool to list open documents | Works for tool-only clients | Proposed |
| SG-004 | TC-005 | Report whether the window actually reached the foreground | Avoids misleading success | Proposed |
| SG-005 | TC-011 | Add a read-only component/body/face colour query | Enables colour matching and verification | Proposed |
| SG-006 | TC-010 | Add screenshot or viewport capture | Enables visual checks | Proposed |
| SG-007 | TC-017 | Return element type and coordinates from sketch get_geometry | Allows sketch read-back and verification | Proposed |
| SG-008 | TC-023, TC-026 | Validate numbers and return a clear reason (negative, zero, too large) | Faster diagnosis for users and AI | Proposed |
| SG-009 | TC-025 | Add a tool that lists feature names (today only a resource) | Lets tool-only clients find names before patterning or editing | Proposed |
| SG-010 | TC-023 | Update error messages that name removed tools | Avoids misleading guidance | Proposed |
| SG-011 | TC-027 | Return each dimension's owning view, anchor and orientation | Makes dimensions usable | Proposed |
| SG-012 | TC-027 | Read lines, arcs and circles per drawing view, including scale and orientation | Makes draft shapes readable | Proposed |
| SG-013 | TC-027 | Add sheet image capture (extends SG-006) | Removes need for pasted screenshots | Proposed |

## Workarounds
- **SG-001:** Open a document before running `diagnose_api`.
- **SG-004:** Click the Solid Edge taskbar icon.
- **SG-005:** Read the RGB value in Solid Edge and provide it to the AI.
- **SG-006:** Ask the user to confirm the visual result.
- **SG-007:** Check the result after the feature with `query_body`.
- **SG-008:** Use positive values and keep a fillet radius at or below half the thinnest dimension.
- **SG-009:** A wrong feature name returns an error that lists the available features.
- **SG-010:** Use `manage_sketch` with `action: create`.
- **SG-011 to SG-013:** User supplies screenshots.

Suggestions are proposals, not implemented fixes. Upstream code changes require separate approval.

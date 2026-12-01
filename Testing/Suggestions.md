# Suggestions and Workarounds

| ID | Test | Suggestion | Benefit | Status |
|---|---|---|---|---|
| SG-001 | TC-004 | Return connection status without an open document | Clearer diagnostics | Proposed |
| SG-002 | TC-007 | Remove Python internals from diagnostics | Easier to read | Proposed |
| SG-003 | TC-009 | Add a tool to list open documents | Supports tool-only clients | Proposed |
| SG-004 | TC-005 | Report whether the window reached the foreground | Avoids misleading success | Proposed |
| SG-005 | TC-011 | Add read-only component/body/face colour query | Enables colour matching | Proposed |
| SG-006 | TC-010 | Add screenshot or viewport capture | Enables visual checks | Proposed |
| SG-007 | TC-017 | Return sketch element types and coordinates | Enables sketch read-back | Proposed |
| SG-008 | TC-023, TC-026 | Validate numeric inputs and explain invalid values | Faster diagnosis | Proposed |
| SG-009 | TC-025 | Add a tool to list feature names | Supports feature selection | Proposed |
| SG-010 | TC-023 | Correct error messages naming removed tools | Avoids misleading guidance | Proposed |
| SG-011 | TC-027 | Return each dimension's owning view, anchor and orientation | Makes dimensions usable | Proposed |
| SG-012 | TC-027 | Read lines, arcs and circles per view, including scale and orientation | Makes draft shapes readable | Proposed |
| SG-013 | TC-027 | Add sheet image capture (extends SG-006) | Removes pasted screenshots | Proposed |

## Workarounds
- **SG-001:** Open a document before running `diagnose_api`.
- **SG-004:** Click the Solid Edge taskbar icon.
- **SG-005:** Read RGB in Solid Edge and provide it.
- **SG-006:** User confirms the visual result.
- **SG-007:** Verify the resulting feature with `query_body`.
- **SG-008:** Use positive values; keep fillet radius at or below half the thinnest dimension.
- **SG-009:** Use the available feature names returned by an error.
- **SG-010:** Create sketches with `manage_sketch`, `action: create`.
- **SG-011 to SG-013:** User supplies screenshots.

Suggestions are proposals, not implemented fixes. Upstream changes require separate approval.

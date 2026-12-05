# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **`view.to_3d`.** Builds a simple 3D model from the current DXF plan: walls
  raised to height (default 8', 6" thick, outward on a room outline), door and
  window openings cut from tick marks, notes, blocks, or explicit `openings`,
  and optional cabinet/island/appliance boxes. Writes glTF (metres, Y-up) plus
  a JSON model, and optionally OBJ and a Blender Python script. No new required
  dependencies, and Blender is not required to produce the files. `view.export`
  also accepts `format: "gltf"` or `"obj"` as a shortcut. New `model3d` module.
- **Architectural length input.** Every length field in tool inputs (coordinates,
  radii, offsets, lot/ADU/room dimensions) now also accepts feet-and-inches
  strings: `12'-6"`, `5' 6 1/2"`, `66"`, `12 ft`, `6in`, or `"5 5"` (5 ft 5 in), including `compliance.check_height`'s `ridge_y`/`grade_y`.
  Values are normalized to decimal feet; plain numbers are unchanged. Angles,
  scales and counts are not affected. See `units.parse_length`.

### Fixed
- **`view.to_3d` corner, opening, and export review fixes.** Outside corners
  of outward walls are closed with a thickness post. Kind `opening` is a
  doorless passage; a door or opening with a sill gets a wall under the sill.
  `window_head` must be greater than `window_sill`, and `door_height` must
  be less than `wall_height`. `ignore_layers` is added to the default list
  (`ignore_layers_mode: "replace"` to override). A `.glb` path writes a real
  binary GLB.
- **`view.to_3d` text matching, winding, and L-corner review fixes.** Door
  and window notes match whole words (so "OUTDOOR KITCHEN" is not a door),
  skip title-block and ignored layers, and use a 4 ft radius. A note cannot
  override a tick pair whose layer is WINDOW. Clockwise slab, cabinet, and
  island outlines are normalized by signed area so sides face out. L-shaped
  rooms place the corner post on the outside of a convex corner or the
  inside of a reflex corner, for outward, inward, and centered walls. Box
  vertices are unique per face (flat shading). A warning is raised when an
  opening is wider than its wall.
- **`view.to_3d` text-only openings and note kinds.** A default-width
  text-only opening is skipped when its span overlaps an opening already
  on that wall, so an off-center DOOR or WINDOW label just past a tick
  pair no longer widens the hole. An OPENING note is a doorless passage
  (kind `opening`), not a door with a panel. Notes that point at another
  document (SEE WINDOW SCHEDULE, DOOR SCHEDULE, PER A-401) do not cut
  openings.
- **`view.to_3d` door blocks on the OPENING layer keep a panel.** An INSERT
  on the OPENING layer with a door-like name such as D36 defaults to a
  door with a panel. Only a block name or attribute that clearly says
  opening, or PASSAGE on the OPENING layer, becomes a doorless opening.
  The block name is classified first, so a reference attribute (SEE WINDOW
  SCHEDULE) cannot cancel a WINDOW block, and blocks on a wall layer are
  still never treated as openings. A DOOR or WINDOW layer decides the kind
  before block notes (a window block on A-WINDOW with a "ROUGH OPENING"
  note stays a window), and a block named like DOOR36 on layer 0 is a door.
- **`compliance.check_setbacks` gave wrong answers on narrow and necked/flag
  lots.** The buildable envelope was built by moving each lot edge straight
  inward; on narrow lots or lots with a neck those edges cross, and the
  `buffer(0)` cleanup turned the self-intersecting result into a
  valid-looking polygon (e.g. a 6 ft wide lot with 4 ft setbacks got a fake
  2 ft strip a footprint could "pass" in). The envelope is now the lot
  polygon shrunk with a negative buffer (mitre joins, so rectangles keep
  square corners and give the same result as before). If nothing is left the
  check fails with "No buildable area"; if the setbacks split the lot into
  several pieces, the footprint must fit inside a single piece, and one
  setback outline is drawn per piece. An invalid (self-crossing) boundary now
  fails with a clear message instead of being silently repaired.
- **`compliance.check_setbacks` offset the buildable envelope outward, not
  inward.** `entity_offset`'s positive/negative distance is only "inward"
  for a counter-clockwise-wound polyline; `check_setbacks` called it with a
  *negative* distance for what it documented as an inward envelope, which is
  backwards. `create_rectangle` always produces CCW rectangles (masking the
  bug for every prior test), but nothing normalizes the winding of an
  `import_boundary`/GeoJSON boundary, so a CW-wound lot hit this directly.
  New `parcel.ring_signed_area`/`parcel.inward_distance` compute the correct
  signed offset from the boundary's actual winding instead of assuming one;
  `mezcal_export`'s setback-envelope offset (added in the previous entry)
  now uses the same helper. 6 new tests, including one that offsets the same
  square lot in both windings and asserts an identical (correctly inward)
  envelope area.

### Added
- **Mezcal bundle export** (`project` tool, `export_mezcal` operation) —
  writes one JSON file merging the site boundary, setback envelope, and
  building footprints (classified by the same layer-name convention as
  `import_boundary`/the IFC export) with the resolved zoning requirements
  and a compliance report, for the Pascal editor's Mezcal adapter plugin
  (`thebossnow/mezcal_adapter_plugin`) to import as a native scene node. New
  `mezcal_export` module; `ifc_export._Ring` gained a `handle` field so both
  exports share one classifier without disagreeing on which ring is which.
- **Minimal IFC4 export** (`view` tool, `export` operation, `format: "ifc"`) —
  emits a site boundary plus, for each building-footprint polygon (classified
  by layer name, same convention as `import_boundary`), an extruded ground
  slab and perimeter walls at a fixed default height. No doors, windows,
  roofs, or stairs are fabricated — nothing in aiblueprint's flat 2D drawings
  implies them. New optional `ifc` extra (`ifcopenshell`); new `ifc_export`
  module.

## [0.1.1] — 2026-06-16

First release published to PyPI. Adds the following on top of the 0.1.0 surface
(all additive — no breaking changes to the tool/operation contract).

### Added
- **Irregular parcel import** (`entity` tool, `import_boundary` operation) —
  build a closed boundary polyline from survey points (`points`) or GeoJSON
  (`geojson`: Polygon/Feature/FeatureCollection). Returns area/perimeter/bbox;
  the resulting handle works with the compliance engine. New `parcel` module.
- **Undo/redo** — per-document snapshot stack exposed as `drawing` operations
  `undo`/`redo`. `AIBlueprintBackend.batch()` groups a multi-op sequence (e.g.
  site-plan generation) into a single checkpoint.
- **GeoJSON export** (`view` tool, `export` operation, `format: "geojson"`) —
  serializes modelspace entities to a `FeatureCollection` in drawing coordinates.
- `view.export` input validation model (format ∈ pdf/png/svg/geojson).
- Test coverage reporting in CI (`pytest-cov`); Markdown coverage table written
  to the GitHub Actions job summary per Python version.
- Stdio end-to-end integration test suite (`tests/test_integration.py`) covering
  the full drawing workflow and the MCP dispatch layer.
- Tag-driven release workflow: publishes to PyPI via Trusted Publishing and
  creates a GitHub Release on `v*` tags.

## [0.1.0] — 2026-06-13

Initial release.

### Added
- **MCP server** exposing 8 consolidated tools (`drawing`, `entity`, `layer`,
  `block`, `annotation`, `view`, `project`, `compliance`), each dispatching an
  `operation` + `data` payload to the ezdxf backend.
- **ezdxf backend** with drawing lifecycle, multi-document sessions, entity CRUD,
  blocks with attributes, layers, dimensions/text/leaders, and hatches.
- **entity_offset** — parallel polyline offset with correct normal-vector math.
- **entity_fillet** — fillet arc between two lines with auto-trim.
- **Dimension style overrides** (dimtxt, dimasz, dimlunit, dimclrd, dimclre,
  dimclrt, dimtxsty) via the ezdxf 1.4+ dimstyle API.
- **Solid-fill and pattern hatches** (SOLID, ANSI31/ANSI37).
- **LibreCAD preview** via `dxf2png` with a matplotlib screenshot fallback.
- **Auto site-plan generator** (`project.generate_site_plan`) producing a complete
  DXF from lot dimensions + a jurisdiction profile.
- **Jurisdiction-aware compliance engine** — branching questionnaire → resolved
  rule stack (CA state → county → city → HOA) → compliance checks (area, setbacks,
  coverage, height, full report).
- **California jurisdiction data** — state, 10 counties, 15 cities as bundled JSON.
- **Pydantic input validation** on all operation paths (`extra=forbid`) with
  LLM-friendly error messages.
- **Workspace path confinement** — rejects `../` traversal and absolute-path escapes.
- **View export** to PNG/PDF/SVG.
- **CI** — GitHub Actions running ruff + pytest on Python 3.10/3.11/3.12.

[Unreleased]: https://github.com/thebossnow/aiblueprint-mcp/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/thebossnow/aiblueprint-mcp/releases/tag/v0.1.1
[0.1.0]: https://github.com/thebossnow/aiblueprint-mcp/releases/tag/v0.1.0

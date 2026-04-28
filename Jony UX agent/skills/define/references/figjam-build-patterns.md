# FigJam build patterns

Technical patterns and gotchas for building define-skill visual artifacts (Moments-in-time map, OST tree, Per-opportunity assumption maps) in FigJam via the Figma plugin API (`figma.*`).

This reference is implementation-only. Methodology lives in `SKILL.md`. Project-specific conventions (color codes, persona names) live in the project's CLAUDE.md, not here.

---

## Coordinate systems — read this first

Two coordinate systems coexist in FigJam, and a connector inside a section does not behave like other children inside a section.

**Children of a section** (text, shapes, stickies, ellipses, rectangles, etc.):
- Their `.x` and `.y` are **section-local** — measured from the section's top-left corner.
- When the section moves, children move with it (their absolute position changes; local stays the same).

**Connectors with `position`-based endpoints**:
- `connectorStart.position` and `connectorEnd.position` are **always absolute canvas coordinates**, regardless of whether the connector is parented to a section.
- Calling `section.appendChild(connector)` does **not** convert the positions to section-local. The connector visually stays where the absolute coordinates point.
- **Practical consequence:** if you want a connector to render inside Section X with positions that follow the section's layout, compute the absolute coordinates: `position = { x: section.x + localX, y: section.y + localY }`. And usually leave the connector at canvas level (don't append to the section), since appending changes ownership but not visual position behavior.

**Connectors with `endpointNodeId` endpoints**:
- The connector follows the endpoint nodes wherever they go. Section-local-friendly because the endpoint nodes themselves use local coords.
- **But** only certain node types accept connections. See the connector section below.

If you find yourself confused about why connectors are "at the wrong place" or "stacked on top of each other across all sections," it is almost always this: position-based connectors were appended to sections and the author expected the positions to be reinterpreted as local. They aren't.

---

## Sticky notes

```js
const s = figma.createSticky();
section.appendChild(s);
s.text.characters = "...";          // text (load Inter Regular first)
s.fills = [{ type: "SOLID", color: { r: 1, g: 0.78, b: 0.42 } }];  // may snap to nearest stock sticky color
s.x = localX;                       // section-local
s.y = localY;
// s.resize(w, h)  — supported but constrained; default ~244×244
```

**Color:** setting `fills` works in most cases, but FigJam may snap to its built-in sticky palette. If exact RGB matters, pick from FigJam's stock colors (light orange, light blue, light pink, etc.).

**Size:** stickies have minimum size constraints. `resize(220, 110)` may snap up to ~244. Don't depend on smaller-than-default stickies in your layout — design layouts assuming **244×244** (or the size you observe after `resize`).

**Why use real stickies and not styled rectangles:** workshop participants expect to grab and move stickies. Styled rectangles look like stickies but don't behave like them in a workshop. Always use `figma.createSticky()` for workshop artifacts.

---

## Connectors

```js
const c = figma.createConnector();
c.connectorStart = { endpointNodeId: nodeA.id, magnet: "AUTO" };   // or { position: {x, y} }
c.connectorEnd   = { endpointNodeId: nodeB.id, magnet: "AUTO" };
c.connectorStartStrokeCap = "ARROW_LINES";   // "NONE" | "ARROW_LINES" | "ARROW_EQUILATERAL" | ...
c.connectorEndStrokeCap   = "ARROW_LINES";
c.strokes = [{ type: "SOLID", color: { r: 0, g: 0, b: 0 } }];
c.strokeWeight = 2;
```

**Magnets allowed for elbowed (default) connectors:** `"AUTO"`, `"TOP"`, `"BOTTOM"`, `"LEFT"`, `"RIGHT"`. **`"CENTER"` throws** an error on elbowed connectors. Use `"AUTO"`.

**Endpoint node types that accept connections:**
- `STICKY` ✅
- `SHAPE_WITH_TEXT` ✅ (but only with non-empty fills/strokes; an invisible shape-with-text with `fills = []` and `strokes = []` will fail with "Connecting to this node type is not supported")
- `RECTANGLE` ❌ (not supported as connector endpoint)
- `ELLIPSE` ❌ (not supported)
- `TEXT` ❌

**For two-way arrows on a free-floating axis line** (no endpoint nodes nearby — e.g., the axis lines in an assumption-map matrix):
- Use position-based endpoints with absolute coordinates: `{ position: { x: section.x + localX, y: section.y + localY } }`.
- Set both stroke caps to `"ARROW_LINES"`.
- Leave the connector at canvas level — do not `section.appendChild()` it.
- Trade-off: the connector won't follow if the section is dragged. Acceptable for starting workshop layouts.

---

## Sections

```js
const sec = figma.createSection();
sec.name = "Section 3 — ...";
sec.x = absX;
sec.y = absY;
sec.resizeWithoutConstraints(width, height);
sec.fills = [{ type: "SOLID", color: { r: 1, g: 1, b: 1 } }];
```

**Adding children:** call `section.appendChild(node)` after creating the child. Then set `child.x` and `child.y` in **section-local** coordinates. (Exception: connectors with `position` — see above.)

**Don't double-name across sessions:** if the user has manually created sections in the file (commonly named "Section 2"), avoid re-using the same names. Use a clear naming convention like `"Map 1 of 14 — [opportunity title]"` or `"Section 3 — Opportunity-Level Assumption Map"` so sections are unambiguous and findable via `findAll`.

---

## Common API quirks

- **Font loading:** call `await figma.loadFontAsync({ family: "Inter", style: "Regular" })` (and any other styles you'll use — `"Bold"`, `"Medium"`, `"Semi Bold"`) before setting any text characters. The font name is `"Semi Bold"` (with a space), not `"SemiBold"`.

- **Transactional rollback on error:** if a `use_figma` script throws partway through, Figma rolls back the whole script. Nothing in the script's batch is applied. This is your friend — write the whole build in one call and let errors abort cleanly.

- **`figma.getNodeByIdAsync(id)`** can throw if the id doesn't exist. Wrap it in `try/catch` (a `safeGet` helper) when iterating ids that may have changed between sessions.

- **Sticky `text.characters`** may need a non-empty value to render visibly. For "blank" stickies, set `" "` (a single space) rather than `""`.

- **Connectors and stickies have stable IDs across sessions.** Sections and other shapes you build in scripts get fresh IDs each run. Don't hard-code IDs from a previous run; always `findAll` by name pattern or content.

---

## Layout templates

### Moments-in-time emotional journey map

- **Section size:** ~1916 wide × 795 tall (varies; size to fit content)
- **Moment cards:** SQUARE, **224×128**, fill = same color as OST tree's moment row (project convention)
- **Moments y:** card row at top of section
- **Duration text:** below each card, font 11, gray
- **Y-axis labels** (Very Satisfied → Very Frustrated): left margin, ~80px between rows, font 16
- **Horizontal axis at Neutral:** connector with `endpointStrokeCap = "ARROW_LINES"` on right end, "NONE" on left
- **Vertical phase boundaries:** dashed lines (`line.dashPattern = [8, 8]`), 1.5 stroke
- **Emojis:** TEXT nodes at fontSize 40, positioned at quadrant cell center
- **Persona-split moments:** two emojis stacked vertically with a two-way connector (`startStrokeCap = endStrokeCap = "ARROW_LINES"`) between them
- **Pain-peak moment:** stack 2–3 emojis, "PAIN PEAK" label below, citation label below that

### OST tree (CC style)

- **Outcome card:** SQUARE 224×128 at top center
- **Moment cards:** SQUARE 224×128, pink fill `{ r: 0.96, g: 0.71, b: 0.82 }`, customer voice ("When I'm…")
- **Green broad-opportunity cards:** SQUARE 224×128, green fill `{ r: 0.72, g: 0.91, b: 0.72 }`, customer-need voice
- **Yellow specific-solution cards:** SQUARE 224×128, yellow fill `{ r: 1.00, g: 0.92, b: 0.50 }`, feature-name voice
- **Needs validation badge:** ROUNDED_RECTANGLE 160×36 below card, amber fill `{ r: 0.99, g: 0.78, b: 0.30 }`, text "Needs validation"
- **Connectors:** node-based (`endpointNodeId`), arrow on end pointing to child
- **Vertical row spacing:** outcome y, moment y = outcome_y + 256, green y = moment_y + 288, yellow y = green_y + 332 (or similar)
- **No card strokes, no key on canvas** — fill color and badge convey all the meaning

### Per-opportunity assumption map (workshop format)

- **Section size:** **2200 × 2800** per map (this size accommodates real Figma stickies at ~244×244 with breathing room)
- **Workflow row:** 5 cyan stickies, 30px gap horizontally, total row ~1340 wide
- **Assumption block:** 5 blank orange stickies in same pattern, vertically clear of the workflow row and the matrix
- **Matrix:** ~2080 wide × 1970 tall, light gray background (no stroke), positioned with comfortable margin below the assumption block
- **Center cross:** vertical at matrix-x-mid, horizontal at matrix-y-mid; two-way arrows on both axes
- **Axis labels:** **single line, positioned above the horizontal axis** (or above the line, not below — the axis line will cut through two-line text). Font 18–20, medium weight.
- **Leap of faith ellipse:** in upper-right quadrant, red 2.5–3 stroke, no fill, "Leap of faith" label above the ellipse.
- **Plotted assumption stickies:** in 2-col grid inside each quadrant, ~30 horizontal gap, ~40 vertical gap, sized 244×244 (default sticky size).

---

## Anti-patterns harvested from prior sessions

1. **Don't use shape-with-text styled as stickies.** Use `figma.createSticky()`. Workshop participants expect real stickies they can move.

2. **Don't use `magnet: "CENTER"` on elbowed connectors.** It throws. Use `"AUTO"`.

3. **Don't use RECTANGLE or empty-fill SHAPE_WITH_TEXT as connector anchors.** They fail with "Connecting to this node type is not supported." Use STICKY or filled SHAPE_WITH_TEXT, or use position-based endpoints.

4. **Don't expect `section.appendChild(connector)` to convert position-based endpoints to section-local.** It doesn't. Position endpoints are always absolute. Compute `position = { x: section.x + localX, y: section.y + localY }` and leave the connector at canvas level.

5. **Don't put two-line axis labels next to or below an axis line.** The line cuts through the text. Use single-line labels positioned **above** the axis.

6. **Don't auto-scale assumption count to a fixed number.** Per-opportunity workshop maps should have as many assumptions as the opportunity actually surfaces — 1, 6, 20. Padding to a fixed count is noise.

7. **Don't keep researcher words from prior drafts.** When iterating assumption-map text, re-read each card and replace researcher-imposed vocabulary ("struggle," "leverage," "delight") with customer-grounded words wherever the customer evidence supports specific words.

8. **Don't leak interview-source attribution into card text.** "Trey said terrifying" is provenance and belongs in the citation; the card itself should read in customer voice without naming the source.

---

## Build order

For a multi-section build (moments map + OST tree + 14 assumption maps):

1. **Build OST tree first** — it defines the canonical opportunity titles that the assumption maps' green parents derive from. Number sections explicitly (avoid colliding with sections the user manually created).
2. **Build moments map second** — its moment labels should match the OST tree's moment labels exactly (so they read as a unit).
3. **Build assumption maps last** — title each one from its OST green opportunity. Pre-plot assumptions where evidence is strong; leave the assumption block empty for the team's workshop additions.

Each artifact should be one `use_figma` call so the transactional rollback works cleanly on error.

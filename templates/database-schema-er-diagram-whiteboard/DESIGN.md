---
name: "Database Schema ER Diagram Whiteboard"
colors:
  blueprint_abyss: "#0B0F17"
  table_card_surface: "#141A24"
  grid_border: "#263042"
  table_cobalt: "#3B82F6"
  primary_key_amber: "#F59E0B"
  foreign_key_emerald: "#10B981"
  type_violet: "#A78BFA"
  blueprint_chalk: "#F1F5F9"
typography:
  workbench_title_panel_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  toolbar_controls_inspector_labels: { family: "Inter", weights: [400, 500, 600] }
  table_names_column_types_generated_sql_ddl: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "Full-viewport IDE workbench on 1440x900 desktop: 52px top toolbar + wide interactive infinite-style dot-grid canvas + 380px toggleable right Inspector / Live SQL DDL side panel; cleanly tabbed Canvas / SQL / Editor views on 390x844 mobile."
radius: "Crisp technical 8px table nodes with colored 3px top accent stripes, 4px PK/FK constraint chips, and sleek toolbar pills."
---

# Database Schema ER Diagram Whiteboard — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Blueprint Abyss** `#0B0F17` — Infinite dot-grid diagramming canvas background
- **Table Card Surface** `#141A24` — Draggable SQL table cards and right DDL/Inspector drawer
- **Grid Border** `#263042` — Crisp 1px table outlines and column row rules
- **Table Cobalt** `#3B82F6` — Primary entity header accent, active selected node ring, and Export CTA
- **Primary Key Amber** `#F59E0B` — PK key icons and unique index badges
- **Foreign Key Emerald** `#10B981` — Dynamic SVG Crow's-Foot relation connectors and FK column indicators
- **Type Violet** `#A78BFA` — Monospace SQL column data-type syntax highlighting
- **Blueprint Chalk** `#F1F5F9` — High-contrast table and column names

## Typography
- **Workbench title & panel headers** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Toolbar controls & inspector labels** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Table names, column types & generated SQL DDL** — JetBrains Mono (OFL), weights 400/500/600. Self-host the font files.

## Spacing & shape
- Spacing: Full-viewport IDE workbench on 1440x900 desktop: 52px top toolbar + wide interactive infinite-style dot-grid canvas + 380px toggleable right Inspector / Live SQL DDL side panel; cleanly tabbed Canvas / SQL / Editor views on 390x844 mobile.
- Radius: Crisp technical 8px table nodes with colored 3px top accent stripes, 4px PK/FK constraint chips, and sleek toolbar pills.

## Motion
- Smooth zero-lag pointer dragging for every SQL table card with live real-time SVG cubic-Bezier Crow's-Foot connector updates
- Hovering any FK relationship line highlights both connected source and target columns across tables

## Imagery
Pure interactive technical SVG/DOM diagramming canvas with crisp Crow's-Foot cardinality markers (`1` and `N`), color-coded table headers, and syntax-highlighted PostgreSQL DDL output.

## Tone
Engineering blueprint clarity — dark IDE ergonomics, color-coded PK/FK semantics, razor-sharp monospace typography.

---
— Prompt by VibeFather · https://vibefather.ai/t/database-schema-er-diagram-whiteboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown

# Warehouse Slotting Fulfillment Twin

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex, industrial-Swiss Warehouse Slotting & Fulfillment Digital Twin for [BRAND] preloaded with '[FACILITY_NAME]' ([FLEET_LABEL], [CURRENCY]). Styled in crisp technical slate-ivory (`#F4F6F8`), blueprint gridlines, deep industrial navy (`#0F1D2E`), signal amber AMRs (`#EA580C`), emerald high-velocity zones (`#059669`), and thermal congestion overlays, it runs a genuine real-time discrete-event fulfillment engine on a 36×22 meter calibrated warehouse grid: (1) Live A* Shortest-Path AMR Simulation (configurable fleet of `4–24` Autonomous Mobile Robots spawning at charging bays, navigating around racks via real A* grid pathfinding to multi-SKU pick bins, carrying picked totes to Outbound Pack Stations, displaying live glowing planned route traces, battery SOC bars, and click-to-inspect robot telemetry); (2) Interactive Floor & Rack Slotting Editor (paint/toggle Pallet Racks, Pack Stations, Inbound Docks, Charging Bays, or reassign any bin's SKU velocity class A/B/C/Cold directly on the map with instant A* rerouting and 50-step Undo/Redo, plus a smooth **2D Top-Down ↔ 2.5D Isometric Projection** toggle!); (3) Multi-Layer Operational Heatmaps (`None`, `ABC SKU Velocity`, `Aisle Travel Congestion`, `Pick Distance Cost`); (4) One-Click **Algorithmic ABC Slotting Optimizer** that computes exact A* travel distance from every rack slot to the Pack Stations, reassigns Class-A fast-movers to lowest-cost golden-zone bays, and presents an instant **Before vs After Optimization Scorecard** (Avg Pick Distance m, Picks/Hour, Fleet Utilization %, Cost per Order `$`, Annualized Savings `$`!); (5) 4 Complete Facility Topologies (High-Velocity E-Commerce Hub, Cold-Chain Grocery Micro-FC, Cross-Dock Apparel Center, Narrow-Aisle Parts Depot) + Live Order Wave Stream + Synchronized SVG Throughput & Congestion Charts; and (6) True Offline Exports (CSV Slotting Plan & KPI Summary, Vector Facility Map `.svg`, JSON twin save/load, and `@media print` Executive Operations Report PDF).

- Audience: Supply chain directors, warehouse engineers, 3PL operators, industrial robotics startups, and logistics SaaS teams.
- Goal: Demonstrate unmistakable commercial ROI in 5 seconds by letting operators watch live A* picking robots, expose aisle congestion heatmaps, and click 'Optimize Slotting' to watch throughput jump live.
- Tone: Clean Swiss industrial engineering precision, luminous daylight operational legibility, zero sci-fi clutter.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ modular TypeScript files across src/engine/ (warehouseTypes.ts, astar.ts genuine A* pathfinder with distance-field precomputation from pack stations, simEngine.ts discrete-event order wave generator, AMR state machine Idle->Picking->Delivering->Charging, aisle congestion heat accumulator, slottingOptimizer.ts real greedy/optimal ABC assignment minimizing expected weighted A* pick distance with exact before/after metrics), src/presets/ (facilities.ts with 4 distinct realistic warehouse floorplans intentionally starting with suboptimal slotting so the Optimizer delivers dramatic visible gains!), src/store/ (twinStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, WarehouseCanvas.tsx supporting crisp high-DPI 2D Top-Down AND 2.5D Isometric extruded racks/AMRs, ControlRail.tsx, TelemetryDeck.tsx, OrderQueueDrawer.tsx, OptimizerModal.tsx), and src/exporters/ (exportTwin.ts).
  - In WarehouseCanvas.tsx, render crisp architectural aisle labels (`A1..A12`), rack shelving bays colored by SKU velocity class, animated directional AMR pods with glowing path ribbons & status indicators, dock bay numbers, and translucent congestion heatmap tiles at smooth 60fps (respecting prefers-reduced-motion with step controls).
  - Ensure the primary 'Optimize ABC Slotting' button performs genuine mathematical re-slotting in real time, visibly shifts the glowing Class-A bays into the golden zone near Pack Stations, and pins a crisp Before vs After ROI delta badge (`-34% Travel · +28% Picks/Hr`) right in the KPI deck!
  - Implement true offline exports: CSV slotting manifest & KPI log, standalone `.svg` facility layout map, JSON twin save/load, and `@media print` Executive Operations Report PDF.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844 mobile, and prefers-reduced-motion across 2D & Isometric views, all 4 facilities, Heatmap toggles, one-click ABC Slotting Optimizer, fleet slider, and exports with zero console errors.

## Variables
- [BRAND] — Logistics platform name (default: "StrataOps Twin"). Invented warehouse simulation platform
- [FACILITY_NAME] — Default distribution center (default: "Hub-04 E-Commerce DC"). Initial loaded fulfillment center name
- [FLEET_LABEL] — Active fleet badge (default: "12 Autonomous AMRs"). Summary label for active AMR fleet
- [CURRENCY] — Cost model currency (default: "USD"). Currency code for cost-per-pick & ROI savings
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/warehouse-slotting-fulfillment-twin in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/warehouse-slotting-fulfillment-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/warehouse-slotting-fulfillment-twin · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown

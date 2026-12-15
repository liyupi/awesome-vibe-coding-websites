# 3D Robotic Arm Kinematics Workbench

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
Build an ultra-complex, precision German/Swiss industrial robotics engineering workbench for [BRAND] showcasing the '[ROBOT_MODEL]' inside '[WORKCELL_NAME]' ([PAYLOAD_UNIT]). Styled in anodized carbon slate, brushed steel accents, caution amber, and cyan TCP trajectory lines, it unites a real 6-DOF Denavit-Hartenberg Forward Kinematics & Damped-Least-Squares/CCD Inverse Kinematics math engine with an interactive Three.js 3D workcell. Users seamlessly toggle between IK Cartesian Control (dragging X/Y/Z/Roll/Pitch/Yaw sliders or clicking 3D workcell target points), FK Direct Joint Jog (J1–J6 with hard limit gauges), Waypoint Program Sequencer (add, edit, reorder, interpolate Joint vs Linear paths, control gripper open/close, adjust payload 0–12 kg & cycle speed across 5 industrial presets: PCB Pick & Place, Curved Arc Welding, 3×3 Palletizing, Optical Orbit Inspection, Bin Sorting), Live Telemetry Oscilloscope (multi-channel J1–J6 angle/velocity/torque Nm & Jacobian manipulability curves), and DH Matrix & Code Export View (live 4×4 TCP matrix, URScript-style motion code, G-code, JSON program, and 2x PNG snapshot).

- Audience: Robotics engineers, industrial automation teams, hardware startups, mechatronics labs, and university engineering educators.
- Goal: Showcase real-time mathematical kinematics, articulated 3D robotics visualization, and deep multi-channel engineering telemetry in one unforgettable browser workbench.
- Tone: Precision aerospace/industrial instrumentation, calm dark-room optical contrast, mathematically authentic, zero toy gimmicks.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: three (MIT), lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Configure vite.config.ts with base: './' and build: { sourcemap: false }.
  - Bundle pure-Latin @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500) locally in src/main.tsx.
  - Architect 14+ TypeScript modules across src/engine/ (dhKinematics.ts with 4x4 matrix math & FK, ikSolver.ts with damped least squares Jacobian + joint limits + manipulability index, dynamics.ts computing per-joint gravity & inertial torque Nm, trajectory.ts cubic spline + linear Cartesian planner, workcell3d.ts), src/presets/ (programs.ts with 5 full industrial tasks), src/store/ (robotStore.ts with 50-step undo/redo), src/components/ (TopBar.tsx, WaypointRail.tsx, Viewport3D.tsx, ControlInspector.tsx, TelemetryDeck.tsx, MatrixCodeView.tsx), and src/exporters/ (exportTrajectory.ts).
  - In src/engine/workcell3d.ts, build a detailed multi-part Three.js 6-axis industrial robot arm (bolted floor pedestal, chamfered servo motor housings, anodized aluminum arm links with safety amber accent bands, coiled cable dress accents, 3-axis wrist gimbal, actuated parallel-jaw gripper with real jaw travel) inside a grid-calibrated workcell with optical conveyor table, pick/place pallets, actual movable workpieces that attach to the gripper when closed near them, glowing 3D TCP trajectory ribbon, toggleable translucent spherical reach-envelope shell, XYZ coordinate triad frames at each joint, and soft directional studio shadows.
  - In src/components/TelemetryDeck.tsx, render crisp real-time synchronized SVG/Canvas telemetry charts plotting J1–J6 joint angles (deg), joint torque utilization (% of rated Nm), TCP linear speed (mm/s), and Jacobian manipulability index with red singularity warning bands.
  - In src/components/MatrixCodeView.tsx, render the live updating 4×4 homogeneous TCP transform matrix, interactive Denavit-Hartenberg parameter table, and live generated motion script (structured RobotScript + G-code).
  - Implement full offline exports in src/exporters/exportTrajectory.ts: RobotScript (.txt), CNC/Motion G-code (.gcode), JSON workcell program save/load, telemetry CSV, and 2x studio PNG render.
  - Verify thoroughly in Playwright at 1440x900, 1920x1080, 390x844, and prefers-reduced-motion across IK target updates, FK jogs, program playback, workspace shell toggle, telemetry view, and exports with zero console errors.

## Variables
- [BRAND] — Robotics platform name (default: "KineAxis"). Invented industrial robotics brand
- [ROBOT_MODEL] — Robot model identifier (default: "K-600 6-DOF"). Articulated arm model code
- [WORKCELL_NAME] — Active workcell title (default: "PCB Pick & Place Cell"). Default loaded industrial task
- [PAYLOAD_UNIT] — Force/mass unit label (default: "kg / Nm"). Engineering telemetry unit display
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

---
**This is the public part of a VibeFather Pro prompt.** The page sections, layout, motion and asset instructions that make the live demo look the way it does are for Pro members: https://vibefather.ai/templates/3d-robotic-arm-kinematics-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt
— Prompt by VibeFather · https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown

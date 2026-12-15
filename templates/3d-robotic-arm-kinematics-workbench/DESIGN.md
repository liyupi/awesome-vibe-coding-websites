---
name: "3D Robotic Arm Kinematics Workbench"
colors:
  machined_carbon: "#0E1116"
  anodized_slate: "#161B23"
  steel_hairline: "#2A3342"
  instrument_ink: "#EDF2F7"
  safety_amber: "#F59E0B"
  trajectory_cyan: "#22D3EE"
typography:
  brand_wordmark_engineering_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  control_labels_waypoint_lists_inspector_tabs: { family: "Inter", weights: [400, 500, 600] }
  joint_angles_4x4_matrices_torque_nm_cycle_time_g_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "Full-bleed 1440x900 engineering console: 48px top command bar, 260px left Program & Waypoint Sequencer, central Three.js 3D Workcell Viewport above a docked 180px collapsible live Telemetry Oscilloscope strip, 300px right IK/FK & Joint Torque Inspector. Mobile 390x844 stacks a crisp 46vh 3D workcell viewport with playback strip above tabbed IK/FK, Waypoints, and Telemetry panels."
radius: "Industrial precision: 2px oscilloscope grids, 4px numeric readouts, 6px toolbar buttons."
---

# 3D Robotic Arm Kinematics Workbench — Design System

Apply this design system to an existing project. It describes the look and feel only; for the full site, use prompt.md.

## Colors
- **Machined Carbon** `#0E1116` — Primary 3D workcell and dark engineering canvas
- **Anodized Slate** `#161B23` — Side panels, waypoint cards, and telemetry chassis
- **Steel Hairline** `#2A3342` — 1px precision panel dividers and instrument bezels
- **Instrument Ink** `#EDF2F7` — Primary headings, joint labels, and crisp numeric readouts
- **Safety Amber** `#F59E0B` — Robot joint accents, active playback head, and primary actions
- **Trajectory Cyan** `#22D3EE` — 3D TCP path ribbon, IK target vector, and active frame overlays

## Typography
- **Brand wordmark & engineering section headings** — Space Grotesk (OFL), weights 500/600/700. Self-host the font files.
- **Control labels, waypoint lists & inspector tabs** — Inter (OFL), weights 400/500/600. Self-host the font files.
- **Joint angles, 4x4 matrices, torque Nm, cycle time & G-code** — JetBrains Mono (OFL), weights 400/500. Self-host the font files.

## Spacing & shape
- Spacing: Full-bleed 1440x900 engineering console: 48px top command bar, 260px left Program & Waypoint Sequencer, central Three.js 3D Workcell Viewport above a docked 180px collapsible live Telemetry Oscilloscope strip, 300px right IK/FK & Joint Torque Inspector. Mobile 390x844 stacks a crisp 46vh 3D workcell viewport with playback strip above tabbed IK/FK, Waypoints, and Telemetry panels.
- Radius: Industrial precision: 2px oscilloscope grids, 4px numeric readouts, 6px toolbar buttons.

## Motion
- Smooth 60fps interpolated 6-DOF articulated arm motion through cubic-spline waypoints with physical workpiece grasping.
- Live glowing TCP path trail and synchronized real-time oscilloscope playhead scrub.
- Instant spring-damped IK convergence as users adjust Cartesian target coordinates.

## Imagery
100% procedural Three.js industrial robot & workcell geometry, coordinate triads, and crisp vector engineering telemetry charts.

## Tone
Precision aerospace/industrial instrumentation, calm dark-room optical contrast, mathematically authentic, zero toy gimmicks.

---
— Prompt by VibeFather · https://vibefather.ai/t/3d-robotic-arm-kinematics-workbench · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown

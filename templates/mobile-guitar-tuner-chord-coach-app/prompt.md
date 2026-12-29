# Mobile Guitar Tuner Chord Coach App

Build this website exactly as described below. Replace the [VARIABLES] with your own values; keep everything else.

## Brief
A mobile-first precision chromatic guitar tuner, Karplus-Strong Web Audio 6-string reference plucker, interactive chord fingering library, and tactile BPM metronome app for [BRAND]. On mobile viewports (<=640px) the interface renders 100% edge-to-edge as a tactile dark studio utility with zero outer bezel and zero horizontal overflow; on desktop (>640px) it presents an unbranded industrial anodized mobile viewport beside an interactive quick-scenario showcase deck.

- Audience: Acoustic and electric guitarists, beginner learners practicing chord changes, and music-tech makers seeking studio-grade analog needle feedback, authentic code-synthesized string plucks, and zero-latency tactile controls.
- Goal: Let musicians pluck any of 6 headstock strings with authentic Karplus-Strong Web Audio sound, sweep or test the animated analog cent-meter needle across multiple guitar tunings, browse and strum interactive fretboard chords with fingerings and capo shift, and practice with a precision Web Audio BPM metronome and progression coach.
- Tone: Industrial, tactile, exact, and musical—like a CNC-machined studio strobe pedal compressed into a pocket-sized dark hardware instrument.

## Stack
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → static files in `dist/`. No backend, no server code, no external APIs.
- Setup:
  - Set base: './' and build.sourcemap: false in vite.config.ts so every static asset resolves via relative paths with zero source maps.
  - Import @fontsource/space-grotesk (500, 600, 700), @fontsource/inter (400, 500, 600), and @fontsource/jetbrains-mono (400, 500, 600) in src/main.tsx.
  - Centralize all brand strings, tuning presets (Standard EADGBE, Drop D, DADGAD, Open G), 12+ verified chord voicing diagrams with fret positions/finger numbers/barre spans, and 4 chord progression drills inside src/content.ts keyed by section.
  - Build a pure Web Audio API acoustic engine (src/guitarAudio.ts) implementing authentic Karplus-Strong plucked string synthesis (noise burst excited delay buffer with low-pass string damping), staggered 6-string chord strumming, soft in-tune lock-in ping, and accurate woodblock/rimshot/beep metronome clicks—zero external audio files, started strictly after user gesture, governed by a visible Mute/Unmute toggle.
  - Persist active tuning preset, A4 reference Hz, capo fret, mastered chord IDs, metronome BPM/time signature, and completed drill reps in localStorage under a namespace derived from [BRAND], with a Reset Demo control on desktop.
  - Respect prefers-reduced-motion cleanly by switching string vibrations and strobe glows to crisp instant states.

## Variables
- [BRAND] — Guitar tuner app brand name (default: "FretTone"). Fictional chromatic tuner and guitar coach brand name.
- [DEFAULT_TUNING] — Default tuning preset label (default: "Standard · EADGBE"). Primary 6-string guitar tuning loaded on launch.
- [REFERENCE_PITCH] — Default concert pitch badge (default: "A4 = 440 Hz"). Concert calibration readout displayed on the tuner faceplate.
- [DEFAULT_BPM] — Default metronome tempo (default: "108 BPM"). Initial metronome speed in beats per minute.
- [FEATURED_DRILL] — Signature chord drill name (default: "Acoustic Campfire Loop"). First progression drill featured in the Chord Coach tab.
- [CREDIT] — keep a small "Template by VibeFather" link to https://vibefather.ai/t/mobile-guitar-tuner-chord-coach-app in the footer (default: yes; delete this line to remove it)

The copy under Pages & Sections is written for the default values. If your values differ, rewrite every headline, paragraph, label and image for them — same length, tone and structure. Layout, colors, type and motion stay as described.
Keep all copy, image paths and links in one content file (for example `src/content.ts`), keyed by section, so the content can be swapped later without touching components.

## Design
### Colors
- Anodized Carbon Chassis `#0C0D10` — Primary mobile instrument housing and matte studio workbench backdrop
- Machined Gunmetal Plate `#15171C` — Elevated tuner gauge faceplate, chord stage, and desktop control deck
- Recessed Dial Well `#1D2027` — Instrument meter wells, inactive push buttons, and fretboard backing
- Signal Strobe Orange `#FF5A1F` — Primary tactile accent, analog cent needle, active tuning peg, and finger dots
- Lock-In Emerald LED `#22C55E` — Zero-cent in-tune strobe lock glow, beat-1 LED, and mastered badges
- Tungsten Brass Amber `#F59E0B` — Wound string metallic sheen, A4 calibration tag, and subtle scale ticks
- Brushed Silver Ink `#F3F4F6` — Engraved note glyph, BPM display, and high-contrast faceplate labels
- Machined Pewter Ink `#9CA3AF` — Cent tick labels, frequency unit suffixes, and secondary finger hints
- Beveled Seam Border `#2A2E38` — Crisp 1px recessed hardware seams, panel edges, and desktop frame rim

### Typography
- Engraved Faceplate Headers & Chord Titles: Space Grotesk (OFL), weights 500/600/700
- Controls, Presets & Drill Guidance: Inter (OFL), weights 400/500/600
- Pitch Hz, Cent Offsets & BPM Counters: JetBrains Mono (OFL), weights 400/500/600

### Layout & motion
- Spacing: Tight tactile hardware density on <=640px with 14px faceplate gutters, 12px module gaps, >=44px stomp/peg touch targets, and a 68px anodized bottom tab bar. On desktop (>640px), centered two-column audio bench showcase (max-w-1160px, 48px gap) pairing the 396px x 812px framed mobile instrument and 420px scenario deck cleanly within 1440x900.
- Radius: Chamfered industrial hardware geometry: 18px for gauge faceplates and fretboard panels, 12px for tactile stomp switches and chord chips, 9999px for knurled tuning pegs and LED lamps, and 36px for the unbranded desktop showcase viewport.
- Motion: Spring-damped SVG analog cent-meter needle rotation (cubic-bezier(0.22, 1, 0.36, 1)) smoothly tracking detune offset and snapping to glowing #22C55E emerald lock-in within ±3 cents
- Motion: Damped transverse string vibration wave on the clicked SVG guitar string whenever plucked on the 6-string headstock or strummed on the chord fretboard
- Motion: Crisp LED strobe flash synced to the exact Web Audio metronome beat interval (emerald accent on Beat 1, signal orange on offbeats)
- Motion: Tactile mechanical press detent (active:translate-y-[1px] active:scale-[0.98]) across tuning pegs, Tap Tempo pad, and stomp buttons
- Imagery: 100% original code-drawn visuals with zero external requests: a precision semi-circular SVG analog cent-meter dial with strobe LEDs, a symmetric non-trademark geometric 3+3 industrial guitar headstock SVG with vibrating strings and knurled pegs, an interactive multi-fret SVG chord fretboard diagram with numbered finger positions and barre arcs, and Lucide hardware icons.

## Pages & Sections
### [BRAND] — Chromatic Guitar Tuner & Chord Coach (`index.html`)
1. **Dual-Mode Responsive App Shell & Desktop Scenario Showcase** — At <=640px (verified at 390x844), renders ONLY the edge-to-edge native mobile instrument filling 100vw and 100dvh with zero outer bezel, zero sidebar chrome, and zero horizontal overflow. At >640px (verified at 1440x900), renders an industrial matte-carbon workbench backdrop (#07080A with brushed machined micro-grid and faint #FF5A1F tungsten ambient glow) holding two balanced columns: left features an unbranded dark anodized mobile viewport frame (396px x 812px, 36px radius, 1px #2D323E beveled rim, clean engraved status header reading '[BRAND] · [REFERENCE_PITCH]' with zero commercial smartphone notch or hardware silhouette) hosting the live app; right features the Interactive Scenario Control Deck with '[BRAND]' heading, live audio engine badge ('Karplus-Strong Web Audio Ready'), 4 one-click scenario buttons ('Pluck 6-String Tuner', 'Explore Chord Fretboard', 'Start BPM Metronome', 'Run Chord Transition Drill'), quick tuning preset triggers ('Standard EADGBE', 'Drop D', 'DADGAD'), master Web Audio mute toggle, 'Reset Demo State' button, and a discreet bottom [CREDIT] line.
   Layout: CSS responsive switch at 640px (`sm:`). Mobile uses single full-bleed flex-col shell (`h-[100dvh] w-full overflow-hidden`). Desktop centers the two-column bench showcase (`min-h-screen flex items-center justify-center px-8 py-5 gap-12`) cleanly inside 1440x900.
   Motion: Scenario buttons pulse a 180ms #FF5A1F strobe outline on the mobile viewport frame and jump cleanly into the target instrument module.
2. **Anodized Instrument Top Bar & Calibration Controls** — Pinned inside the top of the mobile shell: left shows a custom geometric tuning-fork & fret SVG mark + '[BRAND]' wordmark and live active tuning badge ('[DEFAULT_TUNING]'); right features a tactile A4 Calibration pill ('440 Hz', tapping cycles or adjusts 432 / 440 / 444 Hz) and a prominent Sound Mute/Unmute hardware toggle button controlling all Web Audio Karplus-Strong strings and metronome clicks.
   Layout: 54px sticky gunmetal top bar (#15171C) with 1px #2A2E38 beveled bottom seam and engraved micro-screw corner dots.
   Motion: Crisp tactile press detent and glowing LED status dot inside the audio button.
3. **Tuner Tab — Analog Cent-Meter Needle & Karplus-Strong 6-String Headstock** — Default active instrument view. Top features a horizontal Tuning Preset pill strip ('Standard EADGBE', 'Drop D', 'DADGAD', 'Open G'). Immediately below sits the signature **Analog Cent-Meter Gauge** inside a recessed gunmetal faceplate (158px tall): semi-circular scale from `-50¢` (Flat) to `+50¢` (Sharp) with fine radial ticks, a glowing emerald `0¢` center target zone, a spring-damped orange pointer needle, bold mono target note readout ('E2' through 'E4' with exact calculated frequency like '82.41 Hz'), and a live status LED strip ('IN TUNE · 0.0¢' in #22C55E vs 'TUNE UP · -14¢' in #FF5A1F). Directly beneath sits a compact tactile **Pitch Offset Test Scrubber** (`-50¢` to `+50¢`) paired with `Auto-Tune 0¢` and `Randomize Detune` buttons so users can interactively test the needle physics and hear the detuned vs in-tune Karplus-Strong pitch shift without requiring mic access, plus an optional `Mic Listen` toggle that activates Web Audio autocorrelation if permitted. Below rests the **Interactive 6-String Symmetric Industrial Headstock SVG**: 3+3 geometric anodized headstock (zero commercial brand silhouette) with 6 clickable knurled tuning peg buttons (`E2`, `A2`, `D3`, `G3`, `B3`, `E4`) and 6 taut metallic strings of graduated thickness. Clicking any peg or string plucks that exact note with Karplus-Strong Web Audio synthesis, animates string vibration, and focuses the gauge on that string, plus an 'Arpeggiate All 6' quick button.
   Layout: Stacked hardware faceplate modules inside 14px side padding: preset strip, recessed analog gauge panel, compact offset scrubber bar, and full-width interactive 6-string headstock canvas.
   Motion: Smooth spring-damped needle rotation, glowing center emerald halo when within ±3 cents, and damped 600ms string oscillation animation on pluck.
4. **Chords Tab — Interactive Fretboard Library, Capo Shift & Karplus-Strong Strum** — Comprehensive chord fingering studio. Top displays Category filter pills ('Open', 'Barre', '7th', 'Sus/Add') and a scrollable row of 12 verified chord selector tiles ('C', 'G', 'D', 'Am', 'Em', 'F', 'A7', 'D7', 'E7', 'Dsus4', 'Cadd9', 'Bm7') with green mastery checkmarks. Centerpiece is an authentic **Interactive SVG Guitar Fretboard** (190px tall) displaying 6 vertical metallic strings, 5 horizontal frets, fret-position marker numeral, top open (`O`) / muted (`X`) string rings, curved barre indicator bars, and high-visibility orange numbered finger dots (`1`–`4`) showing exact finger placement and sounded note names below the nut. Tapping any single string on the diagram plucks its exact fretted frequency via Karplus-Strong audio. Below sit a Capo stepper (`Capo 0` to `Capo 5` transposing synthesized audio frequencies live!), a heavy tactile **`Strum Chord`** stomp button (arpeggiating all active strings across 35ms intervals with sequential string flash), and a `Mark Mastered` toggle persisted in localStorage.
   Layout: Horizontal category & chord chips above a beveled fretboard inspection card, followed by capo stepper and split Strum / Mastered 48px hardware buttons.
   Motion: Sequential left-to-right string flash across all 6 SVG strings during chord strum and crisp 180ms finger-dot morph when changing chords.
5. **Metronome Tab — Precision BPM Strobe Engine & Tap Tempo Pad** — Tactile pocket rhythm engine. Top recessed faceplate displays a 4-to-8 segment **LED Beat Strobe Bar** (Beat 1 flashes bright #22C55E emerald; subsequent beats flash #FF5A1F orange) above giant mono tempo numerals ('[DEFAULT_BPM]' with Italian tempo name like 'Allegro' / 'Moderato'). Interactive tempo controls include `-5`, `-1`, `+1`, `+5` machined steppers, a tactile tempo slider (`40–220 BPM`), and a dedicated large **`Tap Tempo`** pad computing live average BPM across taps. Below sit Time Signature pills ('4/4', '3/4', '6/8', '2/4'), Subdivision chips ('1/4', '1/8', 'Triplet'), Click Sound selector ('Woodblock', 'Rimshot', 'Beep'), and a prominent full-width **`Start / Stop Metronome`** stomp switch powered by lookahead Web Audio timing.
   Layout: Recessed LED beat bar and oversized mono BPM counter, inline stepper controls + slider, 2-column Tap Tempo & Start/Stop tactile switches, and compact signature/sound selector rows.
   Motion: Zero-jitter beat-synced LED strobe flashes and crisp tactile button travel on every tap.
6. **Coach Tab — Bar-Synced Chord Transition Drill & Persistent Tab Bar** — Guided muscle-memory practice trainer pre-populated with 4 selectable chord loops ('[FEATURED_DRILL]: G → D → Em → C', 'Classic Pop: C → G → Am → F', 'Blues Turnaround: E7 → A7 → B7 → E7', 'Warm Indie: Cadd9 → G → Dsus4 → Em'). Displays a 4-card progression strip highlighting the current active chord with a live 4-beat countdown progress bar and an upcoming 'Next Chord' mini fretboard preview so players anticipate finger changes cleanly. Tapping **`Start Transition Drill`** locks to the metronome BPM, advances chords every 4 beats, automatically strums each chord on Beat 1 via Karplus-Strong Web Audio, and increments a persistent localStorage Practice Reps & Mastery counter ('14 Loops Completed · 7/12 Chords Mastered' — strictly zero calendar dates or years). Pinned along the bottom of every tab is a 4-item industrial gunmetal bottom tab bar ('Tuner', 'Chords', 'Metronome', 'Coach') with >=44px touch targets and glowing orange active indicator bar.
   Layout: Progression selector pills, 4-tile active loop rail with mini preview fretboard, live rep counter card, Start/Stop drill stomp button, and fixed 68px anodized bottom tab bar.
   Motion: Beat-locked progress sweep inside the active chord tile and smooth orange highlight shift onto the next chord on every downbeat.

## Assets
- icon: Install lucide-react (ISC) for crisp audio hardware icons (music, sliders, gauge, volume-2, volume-x, play, square, mic, check-circle, repeat, zap, hand).
- image: Zero external images or audio samples. Draw a precision SVG analog cent-meter gauge with strobe LEDs, a symmetric geometric non-trademark 3+3 guitar headstock SVG with vibrating strings and knurled pegs, an interactive multi-fret SVG chord fretboard diagram, and synthesize all guitar plucks, chord strums, and metronome clicks natively via Karplus-Strong Web Audio API.
- font: Self-host Space Grotesk, Inter, and JetBrains Mono via @fontsource/space-grotesk, @fontsource/inter, and @fontsource/jetbrains-mono.

## Don'ts
- No backend, external APIs, external audio sample files (.mp3/.wav), external images, stock photos, or CDN font links; all instrument visuals and plucked guitar pitches must be 100% code-drawn and synthesized via Web Audio API locally.
- No calendar dates, month names, or years anywhere in practice history, mastery counters, or footers.
- No real guitar tuner app brands, no real guitar maker logos or trademarked headstock outlines, and no recognizable commercial smartphone hardware bezels/notches on the desktop showcase frame.
- Never render the desktop showcase frame or scenario panel on mobile viewports (<=640px); at 390x844 the app must be 100% edge-to-edge native mobile with zero horizontal overflow.
- No source maps in production output (build.sourcemap: false) and keep dist/ well under 20 MB.
- No empty states on load; pre-populate the analog cent-meter gauge, 6-string headstock, 12 chord diagrams, BPM metronome, and 4 chord progression drills immediately.
- Never start Web Audio before user interaction, and always expose a visible Mute/Unmute toggle in the top instrument bar.
- Never hide visible sections with opacity: 0 or clip-path waiting for IntersectionObserver; honor prefers-reduced-motion cleanly.
- No mention of VibeFather anywhere inside the mobile app UI except an optional discreet [CREDIT] link on the desktop showcase footer.

---
— Prompt by VibeFather · https://vibefather.ai/t/mobile-guitar-tuner-chord-coach-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown

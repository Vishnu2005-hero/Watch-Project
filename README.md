# Anthar-Jala Watch

A community borewell monitor — a crowdsourced map of the water table beneath
a village. Built for the **MindMatrix VTU Internship Programme — Project 76
(Android App Development using GenAI)**.

When farmers or homeowners log the depth and yield of their borewell, the
app aggregates everyone's readings into a colour-coded zone heatmap of
village-wide groundwater health. The community can then decide *together*
when to stop digging more bores and start recharge work.

## What it does

- **Home** shows the average depth of the water table as a vertical "depth
  scale" — making the invisible groundwater visible at a glance — plus the
  health of your zone and any active alerts.
- **Map** is a 9-zone heatmap of the village. Tiles turn green / amber / red
  based on the average yield in that zone. Tap any tile to see details and
  set it as your home zone.
- **Log** is the borewell entry form: depth (m), year dug, current yield
  (in/min), and the zone you live in. Your readings are listed below the
  form and can be removed.
- **Recharge** is a four-step DIY guide for borewell recharge structures,
  with inline diagrams drawn directly on Compose `Canvas` (no PNG assets, so
  the APK stays small).

## Stack

- **Kotlin + Jetpack Compose** with Material 3
- **Room** for borewell logs (persists across launches)
- **DataStore** for the user's home zone preference
- **Navigation Compose** for the four bottom-tab destinations
- No backend, no Maps API key — the demo is fully runnable as-is.

## Privacy

The brief calls out *"hide exact house numbers"* as a success criterion.
We honour that by:

1. Never storing latitude / longitude — only a 9-zone bucket id (~500 m
   per cell).
2. Letting the user pick their zone from a fixed list of named landmarks
   (Tank end, Temple road, Market, …) instead of auto-locating them.
3. Making the privacy contract visible — the Map screen shows a banner
   spelling out exactly what is and isn't stored.

## Run it

```bash
# Open the project in Android Studio (Hedgehog or newer).
# minSdk 26, compileSdk 34
./gradlew :app:installDebug
```

First launch seeds 12 mock readings across the village so the heatmap reads
as a real community on day one. Your own readings are added on top and
re-aggregated live — that's the "Heat intensity changes with user inputs"
success criterion.

## Verifying the success criteria

| # | Criterion | How to check |
|---|-----------|--------------|
| 1 | Map updates "heat" on user input | Add a Critical reading (depth > 60 m, yield < 1 in/min) in any zone — that tile flips to red on the next composition. The Home alert list updates too. |
| 2 | Recharge guide has diagrams | Open the **Recharge** tab — every step has an inline diagram drawn on Compose `Canvas`. |
| 3 | Data accuracy and privacy in the UI | Map screen shows the privacy banner. The Log form has no address field. Readings on Home only show zone + depth + yield, never an address. |
| 4 | Average depth per GPS cluster | `WaterStress.zoneStats` averages depth and yield per zone id. Surfaced on Home (your zone) and on the Map zone-detail sheet. |
| 5 | Vertical depth scale visual | Home tab — the `DepthScale` composable. Tick marks every 10 m, an animated gradient fill, the white indicator line, and a numeric readout in metres + feet. |

## Layout

```
app/src/main/java/com/antharjala/watch/
├── MainActivity.kt         — single-activity host, NavHost + bottom nav
├── WatchApp.kt             — Application entry
├── data/                   — Room entity, DAO, AppDatabase, DataStore prefs,
│                             zone definitions, mock seed data
├── domain/WaterStress.kt   — pure logic: classify levels, aggregate per zone,
│                             generate alerts
├── ui/theme/               — Material 3 colour scheme, typography, the
│                             `colorsFor(StressLevel)` mapping that guarantees
│                             text/background contrast
├── ui/components/          — DepthScale, HeatGrid, AlertBanner, StatusPill,
│                             StepCard (recharge diagrams)
├── ui/screens/             — Home, Map, Log, Guide
└── viewmodel/              — single WatchViewModel exposing one HomeUiState
```

# Lanterne Product Philosophy Context


---


This document contains the philosophical and product framework for Lanterne.

Sources included:

• philosophy
• rider archetypes
• UX principles
• visual language
• iconography
• product guardrails


---

## Source File: docs/01-philosophy/phi-001-lanterne_manifesto.md

# The Lanterne Manifesto

## The Road Is Not Neutral

Cyclists are told that a line on a map is a route.

It is not.

A line on a map hides everything that actually matters.

It hides traffic.
It hides isolation.
It hides dangerous descents.
It hides roads that feel safe and roads that feel wrong.

Two routes may look identical on a map and yet be completely different experiences on the ground.

One is quiet and beautiful.

The other is terrifying.

Cyclists deserve to know the difference.

------

## The Problem With Modern Cycling Software

Most cycling software was built to answer performance questions.

How fast did you ride?
How far did you go?
Who was faster?

Those are interesting questions.

But they are not the questions riders ask when they are alone on a dark road hundreds of miles from home.

Long-distance riders ask different questions.

Is this road safe?
Is there anywhere to stop ahead?
How remote am I right now?
What happens if something goes wrong here?

Existing tools rarely answer these questions.

Lanterne exists to change that.

------

## Intelligence, Not Just Navigation

Lanterne is not simply another route planner.

It is a system designed to reveal the hidden character of roads.

It studies a route and exposes the things a cyclist cannot see on a map:

• traffic exposure
• infrastructure support
• remoteness
• environmental conditions
• fatigue accumulation
• descent risk

The goal is not to overwhelm riders with data.

The goal is to help them make better decisions.

------

## Built for the Riders Who Go Far

Lanterne is designed for cyclists who travel far from home.

Riders who:

• ride through the night
• cross unfamiliar landscapes
• ride alone for hours or days
• commit to roads they have never seen

These riders depend on good judgment.

Lanterne exists to support that judgment.

------

## Calm Technology

Cyclists already face enough noise.

Traffic.
Weather.
Fatigue.
Darkness.

Technology should not add to that noise.

Lanterne is designed to feel calm and quiet.

Complex analysis happens behind the scenes.

The rider sees only what matters.

------

## Respect for the Road

Cycling is not a video game.

It is not a leaderboard.

It is a human being moving through a real landscape under real conditions.

The road deserves respect.

And so do the riders who travel it.

Lanterne was built for them.

------

## A Different Kind of Cycling Tool

Lanterne is not trying to replace existing cycling platforms.

Performance tracking, social networks, and route libraries all have their place.

But something has always been missing.

A system that helps riders understand the road itself.

That is what Lanterne is meant to be.

A lantern on the road ahead.

---

## Source File: docs/01-philosophy/phi-003-analysis_model.md

# Lanterne Analysis Model

## Purpose

This document defines the conceptual analysis model behind Lanterne.

It is intentionally written in product-aware language rather than pure math notation so it can stay useful to both technical and product decisions.

---

## 1. Core Principle

Lanterne analyzes routes in layers:

1. **Route geometry**
2. **Small internal analysis slices**
3. **Index calculations**
4. **Route rollups**
5. **Mode-aware presentation**

Lanterne does not treat a route as one giant average. It evaluates many small parts of a route, then rolls them up into a rider-facing picture.

---

## 2. Atomic Analysis Unit

**Decision:** Indices are computed on **small internal slices** of the route rather than on large visible segments.

**Why:** Large segments smooth away important truth — remoteness dips near a town, traffic variation, lighting changes, weather changes, surface transitions.

**Implication:** The thing Lanterne *calculates on* does not have to be the same thing it *shows in the UI*. Display segments may aggregate many slices for readability.

Typical slice length: 200–500 meters, capped at 750–1,000 meters. See DS-007.

---

## 3. Safety Definition

**Route Safety Score** is defined narrowly as:

> Likelihood of a rider being struck by a motor vehicle, and severity of the likely outcome.

### Included in Safety
- road exposure
- crossing exposure
- traffic, speed, bike operating space, shoulder, curvature, and crossing inputs only as they shape those two exposure domains

### Not included in Safety

These may matter greatly for the ride but are not part of the narrow safety definition. They are modeled separately and must never contaminate the Route Safety Score:

- Remoteness
- Fatigue
- Temperature
- Wind
- Precipitation
- Moonlight
- UV
- Surface quality
- Descent risk

---

## 4. Index Families

### A. Safety
Contribute to the top-line Route Safety Score or its rider-facing projection.

| Index | Rider question |
|-------|---------------|
| Route Safety Score | How much raw motor-vehicle risk does this route accumulate, per mile, and per scored crossing event? |
| Route Family Rank | How does this route compare within the selected route family or network? |
| Traffic Index | How dangerous is the motor vehicle environment? |
| Bike Support Index | How well does this road support cyclists? |

### B. Route Reality
Describe the physical and logistical character of the route.

| Index | Rider question |
|-------|---------------|
| Remoteness Index | How far am I from help, services, and bailout options? |
| Surface Quality Index | How rideable is the surface? |
| Fatigue Index | How much cumulative burden does this section contribute? |
| Descent Risk Index | How risky is this downhill if something goes wrong? |

### C. Conditions
Describe ride-time environmental conditions. Depend on start time and forecast data.

| Signal | Rider question |
|--------|---------------|
| Wind | How much will wind affect this part of the ride? |
| Temperature | Will temperature be a problem here? |
| Precipitation | How much do wet conditions worsen this section? |
| Light | What is the light state when I arrive here? |

### D. Light / Sky Signals
Condition signals rather than major route scores.

- Sun glare warning
- UV halo
- Moon phase
- Cloud overlay

---

## 5. Index Definitions

### 5.1 Traffic Index

**Rider question:** How stressful or dangerous is the motor vehicle environment?

**Typical inputs:** road classification, speed environment, lane count, shoulder absence, connector/highway proximity, intersection density, traffic proxy features, AADT where available.

**Output type:** Stable baseline route analysis.

---

### 5.2 Bike Support Index

**Rider question:** How well does this road support a person riding a bike?

**Typical inputs:** bike lane presence, protected facility presence, paved shoulder width/quality, path/greenway/trail support, continuity of bike-supportive infrastructure.

**Output type:** Stable baseline route analysis.

---

### 5.3 Remoteness Index

**Rider question:** How far am I from help, services, food, water, and bailout options?

**Typical inputs:** settlement proximity, service density, resupply access, bailout opportunities, route isolation, road network sparsity, time-to-help proxy.

**Output type:** Stable-ish route analysis.

**Important:** Remoteness should not be over-smoothed. A route passing through one access point should show a local dip, not flatten the whole region. Longest unbroken remote stretch matters as much as the average.

---

### 5.4 Surface Quality Index

**Rider question:** How rideable is the surface on this part of the route?

**Typical inputs:** paved vs unpaved, surface type, roughness/smoothness proxies, degraded pavement proxy, gravel/dirt/trail character.

**Output type:** Stable-ish route analysis. Especially important for gravel and bikepacking contexts.

---

### 5.5 Fatigue Index

**Rider question:** How much cumulative rider burden does this part of the route contribute?

**Typical inputs:** grade, cumulative climbing, accumulated route distance, repeated rollers, stop/start burden, traffic stress contribution, surface drag contribution. Future: weather burden, personal fatigue arc.

**Output type:** Stable baseline with room for future contextual adjustments.

**Important:** Fatigue is not just climbing. A flat but exposed, windy, rough, stressful, long route can still be highly fatiguing.

---

### 5.6 Descent Risk Index

**Rider question:** How risky is this downhill section if something goes wrong?

**Typical inputs:** negative grade, descent length, curvature, road width, shoulder availability, surface quality. Future: weather interaction, darkness interaction.

**Output type:** Stable baseline with future contextual modifiers.

---

### 5.7 Wind

**Rider question:** How much will wind punish or affect this part of the ride right now?

**Typical inputs:** forecast wind speed, gusts, direction, route bearing, timing estimate, terrain exposure proxy.

**Output type:** Contextual ride-time condition.

---

### 5.8 Temperature

**Rider question:** Will temperature be a problem on this part of the ride?

**Typical inputs:** air temperature, apparent temperature, humidity, timing estimate, exposure duration, extreme threshold flags.

**Output type:** Contextual ride-time condition.

---

### 5.9 Precipitation

**Rider question:** How much do rain, snow, or wet conditions worsen this part of the ride?

**Typical inputs:** precipitation probability, intensity, type, timing estimate, interaction with surface, interaction with descent.

**Output type:** Contextual ride-time condition.

---

## 6. Light and Sky Model

Lanterne models light conditions separately from route safety.

### Light State
Computed from solar altitude: Daylight / Twilight / Night.

### Sun System
Visualized using sun icon, UV halo, optional cloud context, tooltips.

**Sun glare (ADR-010):** Glare warning occurs when sun elevation is between 0–6° above the horizon AND rider bearing is within ±30° of the sun azimuth. This is a condition warning, not a safety score input.

### Moon System
Visualized using moon phase icon and cloud overlay. Communicates whether night conditions feel moonlit or dark — important for randonneurs riding overnight.

---

## 7. Rollups

Indices exist at two main levels:

- **Slice level** — most truthful, most granular
- **Route rollup level** — rider-facing summary across the whole route

**Rollup strategies:**

| Metric | Strategy |
|--------|---------|
| Traffic Index | Weighted mean + 95th percentile emphasis |
| Bike Support Index | Weighted mean |
| Remoteness Index | Longest unbroken stretch + peak isolation |
| Surface Quality | Weighted mean + worst-surface emphasis |
| Fatigue Index | Cumulative burden |
| Descent Risk | Concentrated-risk emphasis |

Rollups must preserve route character — a short dangerous section must not be washed out by many easy miles.

**Windowed rollups (ultra-distance routes):** For routes using the expedition model (ADR-034), rollups are computed per analysis window and assembled into a full-route summary. The active window receives detailed treatment; the full route may be shown in simplified overview form. This is the intended operating model for ultra routes, not a degraded fallback.

---

## 8. Mode and Context Profiles

Indices keep the same meaning across modes. What changes by mode is prominence, weighting, explanation, and UI ordering.

| Profile | Emphasis |
|---------|---------|
| Road | Route Safety Score, Route Family Rank, Traffic Index, Bike Support Index, Fatigue |
| Bikepacking / Gravel | Surface Quality, Remoteness, Fatigue, Temperature, Precipitation |

---

## 9. Route Safety Score Structure

Route Safety Score remains narrow: **road exposure + crossing exposure**.

The detail-level truth keeps road exposure and crossing exposure independently visible: road risk per mile, crossing risk per mile, crossing risk per event, and their underlying totals. The combined Route Safety Score is a product-calibrated summary, not a pure empirical claim that road and crossing exposure have one universal exchange rate. Route Family Rank may simplify the combined result for riders.

Everything else remains visible but separate.

A dangerous segment on a road with no bike infrastructure should score the same whether or not it has a headwind. Weather is a different question with a different answer.

---

## 10. Storage Principles

- Use real columns for core index values
- Use JSON for component breakdowns and confidence signals
- Avoid overgeneralized metric mush — do not reduce core route intelligence to one generic key/value score table
- Stable analysis and ride-time conditions live in separate tables (ADR-023)

---

## 11. Future Expansions

- Rider-specific fatigue modeling
- Light-aware descent warnings
- Stronger route-direction sensitivity
- Mode-specific route profiles
- Confidence / uncertainty scoring
- Service access detail under remoteness
- Traffic behavior dimensions (pass frequency, intensity, driver accommodation) — see ADR-032

---

## 12. Working Principle

Lanterne should not try to collapse the whole ride into one giant abstract number.

It should provide:
- One disciplined Route Safety Score
- A clear set of route reality indices
- A rich but elegant conditions layer

That is how the system stays both useful and trustworthy.


---

## Source File: docs/01-philosophy/phl-002-product_principles.md

# Lanterne Product Principles

## 1. Built for riders who go long

Lanterne focuses on the realities of long-distance riding:

- randonneuring
- bikepacking
- remote endurance riding

Not short urban rides or fitness tracking.

---

## 2. Route intelligence over route recording

Most cycling apps track rides.

Lanterne analyzes routes before riders leave home.

Goal: help riders understand the road ahead.

---

## 3. Safety is defined narrowly

Safety refers specifically to:

> risk of collision with motor vehicles and injury severity.

Other challenges — fatigue, weather, remoteness — are modeled separately and never contaminate the Route Safety Score.

---

## 4. Real-world conditions matter

The system accounts for environmental realities including:

- wind
- temperature
- precipitation
- sunlight and sun glare
- moonlight and cloud cover

These factors shape the riding experience and are surfaced as a distinct conditions layer, not mixed into safety.

---

## 5. Simplicity beats data overload

Complex models exist behind the scenes.

The interface surfaces insights through:

- simple icons
- short explanations
- visual cues

Lanterne should never feel like a data cockpit.

---

## 6. Respect the experience of riders

Features should reflect how riders actually experience the road:

- night riding under moonlight
- sun glare in the eyes at dawn
- remote stretches without services or bailout
- the difference between a safe shoulder and none at all

---

## 7. Built for curiosity

Lanterne should encourage riders to explore and understand routes more deeply before they leave home.

---

## 8. Built for the long haul

For multi-day routes and expeditions, continuity matters as much as analysis quality.

A rider who stops for sleep, powers down their phone, or opens the app twelve hours later should return to exactly where they left off in the larger journey — not lose context or have to start over.

Expedition state is durable. Live session state is transient. These are different things and must not be conflated.

---

## 9. Keep map context when opening information

When a lower information window occupies up to half the map, keep the route in view above it. If it covers the visible route and an upward translation reveals more of that route, gently pan the map at the rider's current zoom. Coordinate the movement with a short entrance of the information window. Opening or expanding a window is the trigger. Closing it and subsequent panning or zooming belong to the rider. The positioning of active navigation, map edits, map search, and explicit camera requests remains authoritative.

Expanded explanatory details should offer an explicit Listen action for riders who prefer to hear the information.


---

## Source File: docs/05-product/heatmap-color-reference.md

# Heatmap Color Pipeline — Viewport Speed Overlay Reference

_Generated from codebase audit, April 2026. Faithful to the implemented viewport overlay logic._

---

## 0. Current Paint Contract

Lanterne has two different paint contracts:

- **Route Risk Paint** applies to the selected analyzed route. Its default paint is canonical risk because route evidence, direction, continuity, crossings, confidence, and score trace are available.
- **Viewport Heatmap / Road-Stress Overlay** applies to roads visible around the route. Its default paint is currently speed band because it is fast, stable, and the closest defensible proxy when full route-specific risk context is unavailable.

This document describes the current **viewport speed overlay** pipeline. It must not be cited as the route-risk paint contract.

Future paint modes may let riders switch either surface among speed, traffic, risk, elevation gain, remoteness, or other layers. Until then, default selected-route paint is risk and default viewport paint is speed.

---

## 1. The Current Viewport Pipeline (End-to-End)

```
OSM Road Data
  → speed classification (classifySpeed)
  → truth-run materialization (per-matched-road segments)
  → display speed-band assignment: blue | green | orange | red | unknown
  → heatmap builder (merge/consolidate for display)
  → gradient renderer (display band → numeric risk → HSL color)
  → Leaflet polyline chunks on the map
```

### Step 1: Speed Classification

**File:** `src/lib/speed-utils.ts` → `classifySpeed()`

| Condition | speedClass |
|-----------|-----------|
| `isSafePath === true` (cycleway, path, etc.) | `low` (analysis-side canonical class) |
| Speed ≤ 25 mph | `low` |
| Speed 26–35 mph | `medium` |
| Speed > 35 mph | `high` |
| Speed unknown | `unknown` |

**Important:** this is not the final rider-facing paint split.
The route line is painted from the display-speed controller, which uses the rider-visible bands:
- blue: `<= 15 mph`
- green: `16-30 mph`
- orange: `31-45 mph`
- red: `> 45 mph`
- unknown: no reliable speed value

**Safe path detection** (`isSafePathType`): qualifying cycleways and other separated/shared-use facilities per the tightened rules in `speed-utils.ts`.

### Step 2: Display Band → Numeric Risk Value

**Files:** `src/lib/presentation/speed-presentation-controller.ts`, `src/lib/heatmap/gradient-renderer.ts`

| Display Band | Risk Value (0–1) |
|-----------|-----------------|
| `blue` | 0.10 |
| `green` | 0.35 |
| `unknown` | 0.50 |
| `orange` | 0.70 |
| `red` | 1.00 |

### Step 3: Risk Value → HSL Color

**File:** `src/lib/heatmap/gradient-renderer.ts` — `COLOR_STOPS` with linear HSL interpolation

| Risk Range | Color | HSL |
|-----------|-------|-----|
| 0.00–0.10 | **Blue** | `hsl(215, 75%, 60%)` |
| 0.10–0.20 | Blue → Green transition | interpolated |
| 0.20–0.35 | **Green** | `hsl(145, 65%, 50%)` |
| 0.35–0.50 | Green → Grey transition | interpolated |
| 0.50 | **Neutral Grey** | `hsl(220, 10%, 55%)` |
| 0.50–0.70 | Grey → Orange transition | interpolated |
| 0.70 | **Orange** | `hsl(30, 85%, 52%)` |
| 0.70–1.00 | Orange → Red transition | interpolated |
| 1.00 | **Red** | `hsl(0, 72%, 50%)` |

### Step 4: Boundary Blending

At segment transitions, a 50m (30–80m clamped) backward-only cosine-ease blend smooths the color change. This is purely visual — scoring boundaries are unchanged.

### Step 5: Uncertainty Treatment

Segments where ALL of these are true get reduced saturation (×0.8) and lower opacity:
- Speed is estimated (no OSM `maxspeed` tag)
- No real AADT traffic data
- Display band renders as orange or red
- Not a safe path

This makes "we're guessing this is dangerous" visually distinct from "we know this is dangerous."

---

## 2. Hard Rules (Exact Thresholds)

These are real implemented cutoffs, not heuristics.

### A. Speed Display Band → Color (hard boundaries)

| Speed | Display band | Color tendency |
|-------|--------------|---------------|
| ≤ 15 mph | `blue` | **Blue** |
| 16–30 mph | `green` | **Green** |
| 31–45 mph | `orange` | **Orange** |
| > 45 mph | `red` | **Red** |
| No data | `unknown` | **Grey** |

### B. Blue (hard rule)

A segment renders blue if its resolved display speed is **15 mph or lower**.

In practice, many true bike paths and separated facilities land here because their effective speeds resolve into that band, but blue is not restricted to a special `safepath` flag in the current display pipeline.

### C. Very Low Speed Rule

Any segment with effective speed ≤ 15 mph is forced into the blue bucket. This captures the slowest route segments, including many path-like facilities and posted 15 mph segments.

### D. Uncertainty Visual (hard rule)

Desaturation is applied if and only if: `source === 'estimated'` AND `trafficBucket === 'none'` AND `risk ≥ 0.7` AND `!isSafePath`.

---

## 3. Explanatory Heuristics ("Usually This Means...")

These describe composite behavior that cannot be reduced to a single threshold.

### A. Bike Infrastructure Does NOT Directly Change the Heatmap Color

**This is the most important thing to understand.**

The viewport heatmap color is driven by the resolved **display speed band**, which is determined **only by the segment's resolved speed value**. Bike infrastructure (protected lane, painted lane, shoulder) affects selected-route risk scoring but does NOT directly change the off-route viewport speed overlay color.

A 45 mph road with a protected bike lane is still **red** on the heatmap.

A 25 mph residential street with no bike lane is still **green** on the heatmap.

_Why:_ The viewport overlay answers "what kind of road environment is around me?" Speed class is the current visual signal. The composite route-risk calculation, including infrastructure, traffic, shoulders, crossings, direction, and confidence, feeds selected-route risk paint and route receipts.

### B. Traffic Volume Does NOT Directly Change the Heatmap Color

Same as infrastructure: AADT / traffic tier affects route-level scoring but not the per-segment heatmap color. A high-traffic 30 mph road and a low-traffic 30 mph road are both orange.

### C. "Unknown" Grey Usually Means Missing Data

Grey segments typically mean:
- No `maxspeed` tag in OSM
- No safe-path classification
- Speed defaulted from highway class but classified as `unknown`

In practice, grey is rare because the engine falls back to highway-class default speeds, which usually resolve to low/medium/high.

### D. Orange Is the Most Common "Caution" Color

Most suburban arterials and collectors (30–35 mph) land in the medium/orange band. This is the densest part of the color scale and covers a wide range of actual risk levels that differ significantly in the scoring engine but look similar on the map.

---

## 4. Color-by-Condition Table

| Road Condition | Likely Color | Primary Driver | Notes |
|---------------|-------------|---------------|-------|
| Separated bike path / cycleway | **Blue** | Effective speed ≤ 15 mph | Most such facilities resolve into blue |
| Residential street (15 mph), any infra | **Blue** | Speed ≤ 15 mph | Posted 15 mph now stays blue |
| Residential street (20–25 mph), any infra | **Green** | Speed 16–30 mph | Infra doesn't change color |
| Residential street (25 mph) + protected lane | **Green** | Speed = 25 mph | Same green regardless of lane |
| Collector road (30 mph) + shoulder | **Green** | Speed = 30 mph | Shoulder helps score, not color |
| Collector road (35–45 mph) + protected lane | **Orange** | Speed 31–45 mph | Protected lane helps score, not color |
| Arterial (50 mph) + no infrastructure | **Red** | Speed > 45 mph | Worst visual + worst score |
| Arterial (45 mph) + protected bike lane | **Orange** | Speed = 45 mph | Color still speed-led; score is better |
| Highway shoulder (55 mph) | **Red** | Speed > 45 mph | Deep red end of scale |
| Unknown road, no speed data | **Grey** | display band `unknown` | Rare in practice |
| 45 mph road, estimated speed, no traffic data | **Orange** (desaturated) | Uncertainty treatment | Reduced saturation flags low confidence |

---

## 5. Top Color Drivers

### What most often causes RED:
- **Speed > 45 mph.** That's it. Any road where the effective speed exceeds 45 mph becomes red regardless of bike infrastructure, shoulders, traffic, or anything else.

### What most often causes ORANGE:
- **Speed 31–45 mph.** The moderate-to-fast road band. This still covers a wide range of actual risk because traffic and infrastructure vary widely within this speed band — but the heatmap doesn't show that variation.

### What most often causes GREEN:
- **Speed 16–30 mph.** Residential streets, low-speed commercial areas, neighborhood roads.

### What most often causes BLUE:
- **Speed ≤ 15 mph.** Dedicated paths often land here, but so do any other route segments whose resolved display speed is 15 mph or lower.

---

## 6. The Honest Assessment

### What the heatmap actually communicates well:
- "You are on a fast road" (red) vs "you are on a slower road" (green) vs "you are on a very low-speed segment" (blue)
- Speed environment risk at a glance
- Where data confidence is low (grey / desaturated)

### What the heatmap currently does NOT communicate:
- Traffic volume differences within the same speed band
- Infrastructure protection (a protected bike lane on a 40 mph road is still red)
- Shoulder presence
- Railroad crossing risk
- Left-turn conflict density
- The composite risk that actually determines selected-route risk paint

### The core tension:
The selected route uses canonical risk paint from hydrated route evidence and score trace.

The viewport heatmap color uses only rider-facing display-speed bands with cutpoints at 15 / 30 / 45 mph.

This means the off-route viewport can show many orange roads without making a canonical risk claim about every visible road. The viewport overlay gives the speed story; selected-route paint gives the route risk story once evidence is hydrated.

---

## 7. Recommendations

### A. Maintainable Product Artifact

**Recommended:** Keep this as `docs/05-product/heatmap-color-reference.md` in the repo. It should be updated whenever `classifySpeed()`, `COLOR_STOPS`, or `RISK_VALUE` are modified. Add a code comment in `gradient-renderer.ts` pointing to this doc.

### B. Rider-Facing Tooltip Content

For the map legend / segment click card:
- **Blue:** Very low-speed segment (≤ 15 mph)
- **Green:** Low-speed road (16–30 mph)
- **Orange:** Moderate-speed road (31–45 mph)
- **Red:** High-speed road (> 45 mph)
- **Grey:** Limited road data available
- **Desaturated color:** Speed is estimated, not posted

### C. Admin/Dev Panel Explainer

Add a "Color Pipeline" info card to the dev panel showing: `display band → risk value → color` with the live segment's values when inspecting.

### D. Future Paint Modes

If you want the viewport overlay to communicate more than just speed, consider a named mode abstraction:

```typescript
type PaintMode = 'risk' | 'speed' | 'traffic' | 'elevation' | 'remoteness';
```

Route paint and viewport paint may both become mode-switchable. Risk mode requires route-specific evidence or canonical precomputed artifacts; speed mode can remain the budget-safe default for the general viewport.

The current speed-only viewport model has the advantage of being simple, predictable, and cheap to render. It is not a claim that speed is the complete safety model.

---

## Appendix: Legacy Scoring Constants Reference

These constants came from the audited legacy implementation. They are retained here only to explain why the viewport speed overlay did not change when old aggregate scoring constants changed. DS-015 controls current route-risk scoring.

| Constant | Value | Used In |
|----------|-------|---------|
| W_SPEED | 0.60 | Legacy route score only |
| W_TRAFFIC | 0.30 | Legacy route score only |
| W_RAIL | 0.10 | Legacy route score only |
| W_LEFT_TURN | 0.21 | Legacy route score only |
| Protected track multiplier | 0.25× | Legacy route score only |
| Painted lane multiplier | 0.70× | Legacy route score only |
| Shoulder factor (wide) | 0.72× | Legacy route score only |
| High-speed infra floor | 0.50× (if ≥ 40 mph) | Legacy route score only |
| Speed risk: 25 mph | 1.0 | Legacy route score only |
| Speed risk: 35 mph | 3.0 | Legacy route score only |
| Speed risk: 45 mph | 5.0 | Legacy route score only |
| Speed risk: 55 mph | 7.0 (cap) | Legacy route score only |
| Safety score formula | `100 / (1 + e^(1.4 × (RPM - 2.5)))` | Legacy route score only |

**None of these affect viewport speed-overlay color.** Route Risk Paint is separate and must come from the selected route's canonical score trace.


---

## Source File: docs/05-product/list-leader-interaction-contract.md

# List-leader interaction contract

Status: durable design spec. Introduced by issue #420 (Library).

## What it is

For a map-linked list, the row at the **top of the actually visible list** supplies passive scroll
focus by default. It gets a shared visual treatment, and the map emphasizes that item's exact place.
As the rider scrolls and a different row becomes the visible leader, the focus follows it.

An explicit choice by tapping a row or a map item takes visual focus immediately, regardless of its
rank in the list. Layout, resize, rerender, and observer callbacks may update the measured leader,
but they must not steal focus from that explicit choice. A later genuine user scroll that changes
the visible leader returns focus to scroll-following. Choosing the same item again is still a new
explicit focus action, even when its ID did not change. A surface may instead let a second tap on the
chosen row release it (the shared `clear`); then nothing is focused until the rider scrolls the list to
a new leader or chooses again. The Field Notes Library does this, keeping its earlier behaviour.

The shared *focus* is presentation state. It is not:

- explicit row selection;
- opening, expanding or navigating into a row;
- loading a route, starting an analysis or changing what is "active";
- choosing a truth, scoring or evidence result.

Focus is distinct from item identity, result-window membership, camera framing, and open/detail state.
Explicit selection may take focus, but it does not silently add map-preview membership, change camera
ownership, open a row, load a route, or enter details. A focused item without exact displayed map
geometry stays focused in the list and produces no map paint; the map must not fall back to a different
row or fabricate an approximation. Opening a row never changes focus unless that interaction also
explicitly selects it.

## Rules every consumer must keep

1. **Actually visible rows only.** The passive leader comes from measured, clipped row rectangles inside every
   scrolling/clipping ancestor and below sticky occluders. Mounted overscan, spacers and off-screen
   recycled nodes are never evidence. A row that still has any visible pixels at the top is still the
   leader (partial clipping). If no row is visible, there is no leader.
2. **Exact domain identity.** Each row carries the exact identity of its domain record
   (`data-result-list-item-id`). The consumer resolves the leader to map geometry only through that
   identity and the record's own persisted facts, such as route IDs or saved route-distance
   bounds. It never matches by display text, such as a road or route name.
3. **Bound to one source.** The leader belongs to one exact source generation, such as a collection,
   filter and sort, or a saved calculation identity. When the source changes, the previous leader
   and explicit focus are cleared before any new leader binds. The old focus is never carried over,
   even when IDs coincide. An item removed from the active source also loses explicit focus.
4. **Never stale.** The map paint is removed when the surface unmounts, the source changes, the
   route is replaced, or the effective focused item has no exact mapped geometry. "No exact geometry" stays
   explicit as no paint. It is never approximated.
5. **Same focus identity.** Row emphasis and map emphasis resolve from the same effective focus ID.
   Do not style one row while highlighting another route.
6. **Input provenance.** Only an actual user scroll from this list or one of its clipping/scrolling
   ancestors that changes the visible leader resumes scroll focus. The gesture must start after the
   latest explicit focus action, and its measured scroll event must come from the same scroll chain.
   A completed scroll measurement that leaves the leader unchanged consumes that gesture; later
   resize, layout, rerender, mutation, and observer measurements cannot borrow it to clear focus.
7. **Read-only.** Following the leader reads already-presented data. It must not mutate route truth,
   scoring, evidence authority, caches, history or saved calculations.
8. **Shared mechanics, domain-owned semantics.** All consumers use the shared visible-list
   primitives. Each consumer keeps its own small adapter that maps its domain identity to its domain
   geometry. Do not write a widget-specific scroll listener. Do not write a generic adapter that
   erases domain identity, for example one that turns everything into "a lat/lng box" chosen by name.

## Shared primitives

| Primitive | File | Role |
| --- | --- | --- |
| `readVisibleResultItems` / `resultListViewport` | `src/hooks/useResultListScroll.ts` | Measures clipped row rectangles and returns the leading (and trailing) item ID. |
| `useResultListScroll` | `src/hooks/useResultListScroll.ts` | Observes the list's clipping/scrolling ancestors, resize, visual-viewport and focus changes. Coalesces work to one frame and reports whether a changed leader followed a fresh gesture from that scroll chain or a layout measurement. An explicit-focus boundary prevents earlier gestures from being reused. The `generation` key restarts it for a new source. |
| `resultListFocusReducer` / `resolveResultListFocus` | `src/hooks/useResultListFocus.ts` | Shared focus state machine: passive leader by default, explicit choice override, scroll hand-back, and source/item reset. Its monotonic selection revision fences stale scroll intent and same-ID reselects. |
| `useResultListFocus(scopeKey, itemIds)` | `src/hooks/useResultListFocus.ts` | Packaged consumer wiring for the reducer (issue #464): dispatches the source and item resets, and returns `focusedItemId`, `leadingItemId`, `explicit`, `focusBoundary`, `onLeadingItemChange` and `select`. Hand `focusBoundary` and `onLeadingItemChange` to `useResultListScroll`. Consumers use this instead of re-wiring the reducer. Library (Vault), Field Notes and Analyze Receipts all use it. |
| `useResultListPage` / `ResultListRowWindow` | `src/hooks/useResultListPage.ts` | Optional bounded row window for long lists (Library uses it). |
| Shared row focus presentation | `src/index.css`, `src/components/RouteFunctionSurface.css` | Full-width rows add `.result-list-row` and toggle `.is-leading` on the effective focused row (Library's expanded rows carry both `.vault-map-route-row` and `.result-list-row`). Analyze Receipts road rows also carry `.result-list-row`. Compact rows (`.compact-vault-row`, used by compact Library and Field Notes) mark the effective focused row with `data-focused-result="true"`. |

Row markup carries `data-result-list-item-id="<exact id>"`. `data-leading-result="true"` reports
the passive measured leader only. `data-focused-result="true"` (or `.is-leading`) marks the effective
focused row, which may differ from that measured leader after an explicit choice.

## Adopters

### Current

- **Library** (issue #420). Rows are saved routes, identified by `routeId` within the collection,
  filter and sort generation. The top visible route is the passive focus; an explicit row or map-item
  selection takes visual focus regardless of rank. Focus does not change the result window or camera.
  The controller (`src/hooks/useVaultBrowserPanelController.ts`) uses `useResultListFocus` with the
  exact preview generation as scope and the exact visible route IDs as items. A map-item focus request
  becomes `focus.select` only after its generation matches exactly and its route ID is visible; it never
  opens or selects the route. Row leader reports reach `focus.onLeadingItemChange` with their cause.
  The bounded result window, hydration and camera still follow the controller's separate
  generation-stamped leading result, not the focus.
- **Analyze Receipts** (issue #426, adopted on the #464 line). Rows are the saved road visits in the
  calculation receipts (`src/components/analyze/tabs/CalculationReceipts.tsx`). Identity is the saved
  visit ID (`visit:<saved visit index>`) within the saved calculation `sourceIdentity` (canonical: the
  ActiveTruthView id; partial: the accounting digest). The source generation is that `sourceIdentity`
  plus the list's current sort, filter and page: a re-sort, filter or page change drops the old focus
  before a new row binds. Focus comes from `useResultListFocus`, and the leader from `useResultListScroll`.
  The geometry is the visit's copied saved `startDistM`–`endDistM` interval along the loaded route
  (`src/domain/analyze/receipts/receiptLeaderSpan.ts`), never the road name or mile text. It is painted
  in the existing selected-section map pane, and the map pans to it without zooming in
  (`src/hooks/useReceiptLeaderSpanPaint.ts`). A visit without a usable saved interval stays focused in the
  list and paints nothing. Unmount, a source change, a route-axis change (id or revision), or no visible
  row clears the paint. Product behaviour (specified by Derek): as the rider scrolls, the top actually visible receipt
  stays live and highlighted, and the map pans its frame to that receipt's exact saved interval. This is
  the receipts surface's camera policy; it is not an open question. Receipts have no explicit focus
  surface, and none is to be invented: expanding a road row is "open", which neither takes nor moves
  focus, and focus never opens a row. Only the bottom Analyze sheet is wired.
- **Field Notes Library** (issue #464). Rows are the notes in the open collection (All, My notes,
  Saved). Identity is the Library item key: `own:<note id>`, `import:<imported place key>`,
  `compendium:<source key>` for a public route-library place in All notes, or `saved:<ref>` for a saved
  reference that cannot be read here. A route-library place is drawn as its own browsing pin,
  `lib:compendium:<source key>`, and is never a route pin, cue, audio or score input. Its source is the
  same collection source; a new route-library search replaces its rows, so a focused place that is not
  in the new results loses focus and does not regain it if it returns later. The source is the collection, the
  contribution kind, every filter, and the loaded route's `routeAxisDigest`
  (`src/lib/field-notes/field-note-library-focus.ts`). The geometry is the record's own stored point,
  drawn as the record's own pin: `lib:<item key>` for an overlay point, or an on-route imported pin's
  own key. A row without a stored point, a deleted own note, another account's note, or an unresolved
  saved reference has no pin, so it can be focused in the list but produces no map emphasis. Focus
  highlights the pin and never pans. An explicit row tap, pin tap, or "Show on map" may reveal the point
  through the existing reveal path, which pans without zooming. A second tap on the chosen row releases
  it: no row or pin is emphasised, and the map goes back to the view it had before the reveal unless the
  rider moved it. Opening Details, Save, Attach, and
  comments are independent of focus. The list keeps its own window-and-paging measure for map framing
  and older-page reads (result-window membership), separate from focus.

### Future (not implemented)

These surfaces are named here so that, when they are built, they adopt this contract. As of issue #464,
none has an eligible list. The exact missing product surface is recorded for each.

- **Hazards.** The leader should resolve by the hazard's persisted identity and its saved location or
  route interval, never by hazard label. *Missing surface (audited #464):* no list of hazard instances
  exists. Hazards appear only as optional rows (`hazard:<id>`, at `distM`) inside the mixed cue-sheet
  timeline (`src/components/CueSheet.tsx`). That timeline is a navigation list of cues, hazards, and Field
  Note rows that GPS auto-scrolls. Its hazard rows have no map link today, only a card flip. The events
  are derived from the current route presentation surface and are not persisted hazard records. A
  hazard-instance list with a map emphasis would be a new rider-facing safety presentation, which needs
  the human gate.
- **Weather measurement points.** The leader should resolve by the measurement's persisted identity
  and its saved sample position or time. It must not resolve by a displayed place name. *Missing
  surface (audited #464):* no scrolling map-linked list of weather points exists.
  - The Weather details' "Captured checkpoints" control (`WeatherVisualDetails.tsx`) is a choice group
    of explicit buttons and is already map-linked through `selectCheckpoint`. It is not a scroll list.
  - `RouteForecastConditionsSummary` lists checkpoint rows in the scenario panel, but has no map
    emphasis.
  - `RouteWeatherSummary`'s checkpoint list is not mounted by any host.

  Adopting either would mean adding a new map paint for a forecast row.

Each future consumer must preserve exact identity, keep the active state presentation-only, and
use the shared focus state machine rather than reimplementing scroll, tap, and reset behavior. The
domain adapter still owns how an exact item maps to route geometry or a measurement; the shared model
does not decide hazard semantics, weather calculations, or Field Note meaning.

## Known limits (Analyze Receipts)

- Saved receipt metres and the map's haversine walk the same ordered route points but may use
  slightly different earth models. A span whose end exceeds the displayed route length by more than
  0.5% (+1 m) is treated as unmapped. Within that slack, the end is clamped to the route end.
- The span paints only on its exact route axis. It carries the `routeAxisId` + `routeAxisRevision`
  copied from the saved calculation: canonical receipts copy them from the same ActiveTruthView, and
  partial v2 receipts from the accounting's `parent`. It paints only while both fields equal the map's
  current axis. A receipt without that axis authority (legacy or unavailable) never paints. The span is
  also shown only while its `sourceIdentity` is the calculation the sheet currently formats. Binding
  generations follow the exact axis value plus the expected saved-calculation source, not the GPX
  array, so a rehydrated route with the same axis and calculation keeps its leader. An axis or source
  that changes and later returns does not revive an older binding.
- Only the bottom Analyze surface is wired. The legacy side-drawer Receipts tab does not follow
  scrolling.
- Camera policy is per surface; the list rules above are shared. Receipts: passive focus pans the map
  (without zooming in) to the focused receipt's exact interval, as Derek specified. Field Notes: passive
  focus highlights the record's own pin and never pans; an explicit reveal pans through its existing
  path. Library: focus changes neither the result window nor the camera.
- Receipts have no explicit row or map selection, and this work adds none (expanding a row is not focus).
  If one is ever added, it must use the shared `select` override rather than reusing the expand toggle.
- Not yet verified in a protected full-app preview or a real browser.


---

## Source File: docs/05-product/prod-001-positioning.md

# Product Positioning

> **Revised 2026-12-07 under [ADR-087](../03-adrs/adr-087-lanterne_is_a_digital_multi_tool.md)** (Proposed), which would replace ADR-068's "bike safety brand" identity and its planning-to-riding limit. These revisions stand or fall with ADR-087 when Derek decides.

**Lanterne is a digital multi-tool for the ride, with safety at its core.** It is what a rider opens before, during and around a ride: whether to go now or later, what the weather will feel like, where the wind helps, what the road is like, when the light goes, and what is worth knowing about the places on the way.

Lanterne occupies a unique position within the cycling ecosystem.

It does **not compete directly** with most existing cycling platforms.

Instead, it sits **alongside them**.

------

## Cycling Platform Landscape

| Product      | Core Value                             |
| ------------ | -------------------------------------- |
| Strava       | performance tracking + social network  |
| RideWithGPS  | route planning and sharing             |
| Garmin       | device ecosystem and ride recording    |
| Komoot       | recreational route discovery           |
| **Lanterne** | the multi-tool for the ride: road, weather, wind, light and places, with safety at the core |

------

## The Gap Lanterne Fills

Existing tools answer questions like:

• How fast did I ride?
• How far did I go?
• What route should I follow?

Lanterne answers different questions:

**“What kind of road am I committing to?”**

**“Should I go now or later, and what will it feel like out there?”**

**“What is out there that I would be sorry to miss?”**

------

## When every way across is high stress

Level of Traffic Stress helps answer **“Can I get there on roads I’m comfortable riding?”** Sometimes there’s only one bridge and every route uses it. Lanterne asks **“If I go this way, where am I most exposed?”** A rider who can’t avoid that bridge may still be able to cut three miles of riding with fast traffic down to a few hundred yards.

[Why did we develop our own scoring methodology?](../explainers/exp-004-why_two_high_stress_roads_can_score_differently.md) explains the comparison, the British deaths per mile ridden and what riders in Waikato said about roads they use but dislike. [Read it in Help](https://www.lanterne.io/help#why-lanterne).

------

## The Lanterne Layer

Think of Lanterne as an **intelligence layer above the map**.

It reveals things that are otherwise invisible:

• traffic exposure
• infrastructure support
• route remoteness
• environmental context
• fatigue accumulation
• descent risk

These factors matter to anyone choosing a road, and they compound on long rides. They are rarely modeled.

Weather is not only a safety question. It is comfort, timing and energy: whether to wait an hour, which direction to ride so the wind helps on the way home, how warm or wet it will be.

Places have practical notes, and some have a story: see [Ride Journals and local knowledge](prod-016-ride_journals_and_local_knowledge.md).

Lanterne is **not a bike computer and not Strava**. It does not compete on ride recording, turn-by-turn navigation, performance analytics or social feeds. Riders can draw a route in Lanterne, or bring one as a GPX file or from Ride with GPS, record where they like, and open Lanterne for everything around the ride.

------

## The Rider Lanterne Serves

**Adventure riders are the core group:** riders who treat cycling as adventure, not sport. The explorer, the long-distance rider, the one who rides to see where the road goes. **The second group is riders doing more everyday rides who have latent adventure potential.** Both do different kinds of rides on different days (the usual ride, the spontaneous ride, the new road, the long day), and Lanterne is useful on all of them. The app assumes no special knowledge: the everyday profile is the default (Normal in the code today, to be renamed Road under ADR-068), and brevet words stay out of the default screens. See [The Rider, and Their Rides](prod-003-rider_archetypes.md).

Lanterne is not built for riders who treat cycling mainly as sport: racing, training plans, indoor riding.


---

## Source File: docs/05-product/prod-002-vision.md

# Lanterne — Product Vision

> **Superseded in part once ADR-087 is accepted (Proposed, 2026-12-07).** This vision was written for long-distance riders only. ADR-087 makes Lanterne a digital multi-tool for the ride, for riders who treat cycling as adventure rather than sport, with long days as one of the rides they do ([ADR-087](../03-adrs/adr-087-lanterne_is_a_digital_multi_tool.md), [Positioning](prod-001-positioning.md), [The Rider, and Their Rides](prod-003-rider_archetypes.md)). The questions and beliefs below still hold for the long day. Kept as written.

Lanterne is a **route intelligence system for long-distance cyclists**.

It helps riders understand the safety, support, remoteness, and environmental conditions of a route before and during a ride.

Lanterne exists for riders who travel **far, alone, and often at night**.

These riders must constantly answer questions like:

- How dangerous is this road?
- Is there support nearby if something goes wrong?
- How remote am I right now?
- What conditions will I encounter overnight?
- Is this route actually the best choice?

Most cycling apps answer none of these questions.

Lanterne does.

------

## What Lanterne Is

Lanterne is:

• a **route intelligence engine**
• a **decision support tool for endurance riders**
• a **safety-aware navigation companion**

It combines route geometry, infrastructure data, environmental modeling, and rider context to generate actionable insight.

------

## What Lanterne Is Not

Lanterne is **not**:

• a social fitness network
• a training analytics platform
• a leaderboard system
• a performance tracker

Those problems are already well solved.

Lanterne focuses on a different question:

**“Is this a good road to ride right now?”**

------

## Core Belief

Routes are not equal.

Some are safer.

Some are quieter.

Some are more remote.

Some are better at night.

Cyclists deserve to understand these differences before committing to hundreds of miles of road.

---

## Source File: docs/05-product/prod-003-rider_archetypes.md

# The Rider, and Their Rides

> **Rewritten 2026-12-07 under [ADR-087](../03-adrs/adr-087-lanterne_is_a_digital_multi_tool.md)** (Proposed). Replaces the archetype list of 2026-10-19 (ADR-068). It stands or falls with ADR-087 when Derek decides.

## One rider, many rides

Lanterne does not serve a list of separate personas. It serves one kind of rider across the different rides they do.

Derek, 2026-12-07, on a draft that split riders into a loop rider, a commuter, an explorer and a long-day rider: *"I'm number 1, I'm number 3, and I'm number 4. So I think all of these are different moments in a similar rider profile's range of rides."*

Two groups, in this order (Derek, 2026-12-07: *"Adventure riders are the core group. People doing more mundane rides but have latent adventure potential are the other."*):

1. **Adventure riders: the core.** The rider who treats cycling as adventure, not sport: the explorer, the person who goes long, the one who rides to see where the road goes. *"This is more for the adventurer, the explorer, the long distance person, not the people that just think of cycling as a sport."*
2. **Riders with latent adventure potential.** People whose riding is more everyday (a commute, errands, the same short loop) and who could be drawn further. For them Lanterne is useful on the rides they already do, and it makes the next road out feel possible.

## The rides

The same rider, on different days:

- **The usual ride.** A loop they know by heart, or the commute. Lanterne is useful here for timing, weather, wind, light and comfort, and possibly a reflection at the start ([PROD-018](prod-018-ride-reflection.md), tentative). The roads hold no surprises; the day might.
- **The new road.** A trip, a different town, a route someone shared, or just wanting something other than the loop. This is where the route check earns its keep: what kind of road am I committing to?
- **The spontaneous ride.** Not the usual, not a new road, not long: a ride picked on the day for variety, out of the roads the rider half-knows. Derek, 2026-12-07: *"the spontaneous or variety ride - they might not be usual but also not new and not long."*
- **The long day.** Rando, ultra, touring, bikepacking: far, often alone, sometimes through the night. Support, remoteness, fatigue and night conditions matter most here. This is what the advanced ride profiles are for. ADR-068 plans four (Rando, Ultra, Gravel, Touring/Bikepacking). Today the code has two, Randonneuring and Bikepacking, and no screen lets a rider pick one.

On any of them there may be a place worth stopping for ([Ride Journals and local knowledge](prod-016-ride_journals_and_local_knowledge.md)).

A feature is good when it makes one of these rides better. It does not need to serve all four.

The app still assumes no special knowledge. Every rider gets the everyday profile today (Normal in the code, to be renamed Road under ADR-068). Choosing another profile is planned, not built.

## Who Lanterne is not for

Riders who think of cycling mainly as a sport: racing, training plans, indoor and studio riding, chasing times. Existing apps serve them well, and Lanterne does not compete there ([Anti-Features](prod-006-anti_features.md)).


---

## Source File: docs/05-product/prod-004-guardrails.md

# Product Guardrails

These rules protect Lanterne from drifting away from its core purpose.

They should guide product and UI decisions.

------

## 1. Map First

The map is the primary interface.

Analysis supports the map — it never replaces it.

------

## 2. Calm Interface

Lanterne should feel calm and legible while riding.

The interface must avoid:

• dense dashboards
• flashing alerts
• unnecessary complexity

------

## 3. Progressive Disclosure

Information should appear gradually.

The rider should not be overwhelmed with data.

------

## 4. Safety Before Performance

Lanterne prioritizes safety context over performance metrics.

This means:

• traffic exposure matters more than speed
• infrastructure matters more than KOM segments

------

## 5. The Rider Is Often Alone

The product must assume the rider may be:

• remote
• fatigued
• riding at night
• without immediate assistance

Design decisions should reflect that reality.

------

## 6. Intelligence Should Feel Invisible

Lanterne performs complex analysis behind the scenes.

The rider should experience:

clarity, not complexity.

---

## Source File: docs/05-product/prod-005-ux_principles.md

# UX Principles

These principles guide the design of the Lanterne interface.

------

## Calm Over Clever

The interface should feel stable and trustworthy.

Avoid novelty that distracts from riding.

## Say It Directly

Use plain language in all rider-facing writing, including narration. Say what happens, why it happens and what the rider can see or do. Spell out the connection between facts. A rider should understand it on the first read or listen.

Lead each Field Note with the practical information and any limits on access or availability. In the Cyclist’s Almanac, keep the interesting history and explain how it connects to the place today. Include a cycling connection when it helps explain the story. An illustration should never be needed to understand the text.

------

## Visual Before Numeric

Maps, color, and spatial context should communicate meaning before numbers do.

------

## Context Matters

The meaning of a route changes with:

• time of day
• weather
• rider progress

The interface should reflect this.

------

## Reduce Cognitive Load

Cyclists often check navigation while moving.

Information must be readable at a glance.

------

## Encourage Good Decisions

The goal is not to overwhelm riders with data.

The goal is to help them make **better route decisions**.


---

## Source File: docs/05-product/prod-006-anti_features.md

# Anti-Features

> **Revised 2026-12-07 under [ADR-087](../03-adrs/adr-087-lanterne_is_a_digital_multi_tool.md)** (Proposed). "No Gamification" was written for the ultra-distance audience and is narrowed below. The narrowing stands or falls with ADR-087. The rest is unchanged.

These are features Lanterne intentionally avoids.

This document protects the product from feature creep.

------

## No Leaderboards

Competition is not the goal of Lanterne.

------

## No Segments

Segment chasing encourages risky riding behavior.

------

## No Social Feed

Riders can find one another’s writing through a byline, a route or a place. They choose what to read. Keep follower feeds, popularity rankings and pressure to post out of [Ride Journals and local knowledge](prod-016-ride_journals_and_local_knowledge.md).

------

## No Kudos

The platform does not exist to validate performance.

A rider can mark a guide listing helpful. That mark belongs to the listing. It never rewards distance or speed and never counts as an independent confirmation. See [ADR-081](../03-adrs/adr-081-rider_contributions_and_independent_confirmation.md).

------

## No Training Analytics

Training metrics belong in specialized training platforms.

------

## No Competitive Gamification

No points, streaks, badges, rankings, performance rewards or anything that scores one rider against another or against their own times.

[Hidden Gems](../03-adrs/adr-104-hidden_gems_map_art_and_mcp_hydration.md#points-and-drawings) are the one exception, decided by Derek on December 31, 2026. A rider sees how many Gems they have found, and points for the miles of those rides. Both are private. They carry no prize, ranking, streak or time comparison.

Playful prompts on a ride (take in every climb nearby, find the oldest bridge) are not ruled out by this. They are play, not competition. The guiding rule below still applies: nothing that pushes a rider to go faster, or onto a road or into a moment that is less safe.

Derek, 2026-12-07: this doc *"was written before I was thinking about how one would actually use it."*

------

## The Guiding Rule

If a feature encourages riders to ride **faster instead of smarter**, it likely does not belong in Lanterne.

---

## Source File: docs/05-product/prod-006-branding.md

# Lanterne In-App Branding Refresh

# **Nocturne Survey**

## Canonical logo

Use Derek's supplied white wordmark with the colored flame A, stored unchanged at `public/assets/lanterne-logo.svg`. Render branding through `src/components/BrandLogo.tsx` so event pages, the intro, authentication, onboarding, plan selection, the route drawer, and the map watermark share the same artwork.

The compact `mark` variant uses the original flame A, extracted from that SVG with a charcoal backing. It supplies the install prompt, browser favicon, and Apple home-screen icon. The white wordmark needs a dark backing when displayed over a bright map. Preserve its colors and aspect ratio; use width-based sizing.

The app's interactive lantern instrument and gesture tutorial retain their functional artwork. Old logo files are retained as unused assets; active branding references use the supplied identity. The intro film itself is reused unchanged, with the new wordmark displayed over it.

## Design Philosophy

**Nocturne Survey** defines the visual identity of Lanterne as a field instrument for riders who travel long distances through changing light.

The system combines two visual traditions:

**Night Signal** — a dark, lantern-lit atmosphere inspired by night riding, deep road solitude, and minimal light revealing the terrain ahead.

**Cartographer’s Kit** — the precise language of maps, surveys, and field notebooks: contour lines, elevation marks, coordinate ticks, and sparse annotation.

Together these influences produce a design that feels both **technical and human**. It should evoke the quiet intelligence of a rider studying a route under a lamp — part map room, part expedition notebook.

This aesthetic must never drift toward outdoor-brand nostalgia or decorative vintage styling. Lanterne is not a camping brand or a gear catalog. It is a **navigation and route-intelligence tool** built for riders who go long.

The visual system therefore balances:

- darkness and clarity
- warmth and precision
- exploration and discipline

Light should feel directional and intentional. Amber signals reveal important elements rather than illuminating the entire interface.

The result should feel like **a cartographer’s field notebook opened under lantern light**.

------

# Core Visual Principles

### 1. Darkness is the canvas

The interface emerges from a deep charcoal or near-black background.

Darkness is not merely a theme choice — it reflects the lived reality of long-distance riding, where navigation often happens in low light and focused attention.

UI elements should appear as if revealed by a lantern beam rather than sitting on a uniformly lit surface.

Edges may soften or fade subtly into shadow.

------

### 2. Light is a signal, not decoration

Warm amber acts as the visual “lantern” of the interface.

It highlights:

- key route insights
- active navigation elements
- selected tools
- important alerts

Amber should feel purposeful and restrained. It should not dominate the interface or become a decorative accent.

------

### 3. Cartographic precision

The interface borrows subtle cues from mapping and surveying tools:

- topographic contour lines
- coordinate ticks
- elevation notations
- small grid references
- map annotation marks

These should appear sparingly and lightly, never cluttering the interface.

The goal is to evoke the language of maps without turning the UI into a literal topographic poster.

------

### 4. Field-instrument restraint

The visual system should feel like a **tool**, not an illustration.

Avoid:

- decorative wilderness imagery
- camping iconography
- gear illustrations
- distressed vintage graphics
- heavy textures

The atmosphere should be quiet and precise, closer to a navigation instrument or survey notebook than an outdoor lifestyle brand.

------

# Color System

### Base

Deep charcoal / near-black backgrounds

Examples:

```
#0B0C0E
#121417
#171A1D
```

These should provide depth while avoiding pure black, allowing subtle texture and layering.

------

### Signal (Lantern Amber)

Primary highlight tone.

Examples:

```
#F4B942
#E7A72E
#C78D1A
```

Uses:

- active navigation indicators
- selection highlights
- key UI focus states
- subtle glow effects

Amber should feel warm and slightly muted rather than bright neon.

------

### Earth Accents

Muted tones inspired by terrain and maps.

Examples:

Moss green
 Slate gray
 Muted ochre
 Soft rust / ember

These should appear sparingly in secondary UI states or map-related elements.

------

### Red Shift

The current red accent moves toward a warmer ember tone.

Example direction:

```
#A13A2A
```

This prevents harsh contrast against the darker palette.

------

# Typography

Typography must reinforce the balance between **human narrative and technical precision**.

### Primary Serif — Georgia

Georgia remains the primary typeface for Lanterne.

It provides:

- warmth
- readability
- subtle old-world character
- editorial authority

Georgia should be used for:

- headings
- explanatory text
- narrative UI elements
- brand language

Its tone aligns with the idea that Lanterne is built by riders who think deeply about the road.

------

### Technical Counterweight — JetBrains Mono

JetBrains Mono provides the technical voice of the system.

It should be used for:

- coordinates
- route metrics
- elevation values
- technical labels
- system annotations

This pairing creates a productive tension:

**Georgia → human experience of the ride**
 **JetBrains Mono → instrument precision**

------

# Texture

Texture should be extremely subtle.

Acceptable:

- faint paper grain
- soft ink-bleed edges on drawn lines
- slight topo layering

Unacceptable:

- visible parchment backgrounds
- distressed textures
- coffee-stain effects
- scrapbook-style paper elements

The UI must still feel modern and high-quality.

Texture should only be noticeable when looked for.

------

# Form Language

UI shapes and graphical marks should feel inspired by cartographic notation:

- thin linework
- small ticks
- contour arcs
- measured spacing
- survey marks

Rounded or soft shapes should remain minimal.

Precision and alignment matter more than ornament.

------

# Light Behavior

A defining element of the Nocturne Survey aesthetic is **directional light**.

Design rule:

Elements appear as if emerging from darkness.

Amber light should:

- highlight important areas
- create focus
- subtly illuminate selected objects

Avoid flat, evenly lit surfaces.

The interface should maintain depth and shadow.

## Signal Light Model

In the Nocturne Survey aesthetic, amber is treated as **light**, not simply as a color.

This distinction is critical to the visual identity.

Most dark interfaces apply accent colors as flat fills.
 Lanterne instead uses amber to behave like **lantern light emerging from darkness**.

The goal is to evoke the experience of navigating a road at night where signals appear illuminated rather than painted.

### Design Rule

Amber should appear as **a glowing signal within darkness**, not a solid block of color.

Primary signal elements may use:

- a core amber tone
- a faint outer halo
- subtle blur falloff
- gentle fade into surrounding darkness

Example structure:

Core signal

```
#F4B942
```

Outer glow

```
rgba(244,185,66,0.12)
```

The glow should remain extremely subtle and never appear decorative.

------

## Where Signal Glow Is Appropriate

Glow should only appear on elements that represent **active signals or navigation focus**.

Examples include:

- current rider position marker
- active route highlight
- selected navigation state
- warning indicators
- directional arrows
- key route insight markers

These elements represent information that should visually behave like **beacons in the dark**.

------

## Where Glow Must Not Be Used

Glow must not be applied to:

- paragraph text
- large UI surfaces
- background panels
- long data tables
- general interface chrome

Overuse of glow reduces clarity and creates visual noise.

Most interface elements should remain matte and unlit so that signal elements stand out clearly.

------

## Visual Goal

The interface should feel like **a navigation instrument operating in darkness**, where light is used carefully to reveal important information.

Amber signals should behave like:

- a bicycle tail light
- a lantern on a dark road
- a compass needle catching light

This subtle behavior reinforces the product’s central metaphor and distinguishes Lanterne from conventional dark-mode interfaces.

------

# Why this addition matters

Adding this rule does three important things:

1. **Prevents flat orange UI**
    (the biggest risk in dark themes)
2. **Connects the aesthetic to the product metaphor**
    lantern / night riding / navigation
3. **Creates hierarchy automatically**
    signals glow, everything else stays quiet

That’s how the interface starts feeling **instrument-grade** instead of just “dark themed.”

------

# Visual Reference Canvas

A single canvas should visually express the Nocturne Survey philosophy.

The composition should include:

- deep charcoal background
- faint topographic line structures
- warm amber highlights
- sparse coordinate or survey marks
- minimal typography
- soft edge falloff into darkness

The result should feel like an **abstract map under lantern light**.

This canvas acts as the guiding reference for all subsequent UI work.

------

# Guardrails

The design must **never drift toward**:

- REI catalog styling
- vintage camping posters
- bikepacking gear aesthetics
- rustic outdoors branding

Lanterne is not an outdoor lifestyle brand.

It is a **route intelligence instrument** for riders who travel far and often through darkness.

The interface should reflect **discipline, focus, and quiet exploration**.


---

## Source File: docs/05-product/prod-007-visual_language.md

# Lanterne Visual Language

This document defines the visual signaling rules used across the Lanterne interface.

The goal is a system that riders can interpret instantly — especially in motion, fatigue, darkness, or poor weather.

The visual system should behave more like **aviation instrumentation** than a typical mobile UI.

---

# 1. Design Philosophy

Lanterne is not a decorative interface.

It is a **decision support instrument for long-distance riders**.

Visual signals must therefore be:

• stable  
• predictable  
• interpretable at a glance  
• usable under physical stress and fatigue  

Color and motion must always encode meaning.

Decorative variation is avoided.

---

# 2. Day / Night Mode Rule

## Backgrounds across Lanterne

Use **warm paper** (`#faf6ec`) wherever a light background is needed across the app and website. This includes pages, panels, dialogs, cards and forms. Avoid pure white backgrounds. Use dark ink for text on paper. Preserve the established colors for risks, alerts and map data.

In Dark mode, keep backgrounds black throughout loading, opening, switching and closing. A rider who has adjusted to the dark should never see a flash of a light page. Auto follows the app's effective appearance.

The Field Note peek stays black with Lanterne's red edge in both modes. Tapping the title or swiping up reveals the practical details and any Almanac story on one continuous surface. Use paper in Light and black in Dark. The title bar stays black when expanded. Opening a note never changes the map's lighting.

## Neutral Interface Elements

Neutral interface elements invert between day and night to maintain contrast with the map.

Examples:

• text  
• drawer handles  
• UI chrome  
• compass  
• scale bar  
• neutral icons  

Day mode:
charcoal

Night mode:
white

---

## Semantic Colors

Colors that encode meaning **never change between day and night mode**.

These colors represent real-world meaning and must remain stable to prevent cognitive confusion.

Examples:

• danger indicators  
• caution signals  
• infrastructure signals  
• environmental warnings  

Example rule:

red always means danger  
yellow always means caution  
green always means supportive conditions  
blue always means the highest level of something good, such as safety or accuracy  

Blue is not only for a separated path. It also marks a value that someone reviewed (ADR-093). A badge always shows its word too, never color alone.

Blue never marks what is current, selected or in use. Purple (`IN_USE_HEX`) does that, and it says nothing about how good a value is. Hot pink is a rider's own report.

These colors remain identical in both day and night modes.

---



---

## Source File: docs/05-product/prod-008-dynamic-risk-indicators.md

# prod-007 — Dynamic Risk Indicators

## Purpose

Lanterne uses **dynamic visual indicators** to communicate route risk.

These indicators adapt to **light state (day vs night)** so riders can interpret route conditions quickly while riding.

The goal is to maintain:

- strong legibility
- intuitive meaning
- consistent semantics

without forcing riders to interpret complex numeric data.

---

## Core Principle

Within a paint mode, the **meaning of colors never changes**.

Only the **visual palette** adapts to the surrounding light environment.

Example:

| Risk Level | Meaning | Day Color | Night Color |
|-------------|--------|-----------|-------------|
| Low risk | supportive riding environment | green | green |
| Moderate | caution | amber | amber |
| High risk | elevated danger | red | red |

Hue meaning must remain stable.

What changes between day and night is:

- brightness
- saturation
- contrast tuning

---

## Light-Aware Adaptation

Lanterne models **light state** using solar altitude.

States:

- Daylight
- Twilight
- Night

Dynamic risk indicators respond to this state automatically.

### Day Mode

Palette optimized for:

- bright outdoor viewing
- sun glare conditions
- high ambient light

Characteristics:

- slightly darker base colors
- stronger saturation
- thicker line rendering
- strong contrast against map background

---

### Night Mode

Palette optimized for:

- dark adaptation
- reduced eye strain
- minimal map glare

Characteristics:

- softer saturation
- slightly luminous glow
- reduced visual harshness
- subtle contrast against dark basemap

Night palettes must never appear **neon or overly bright**.

---

## Design Goals

Dynamic risk indicators must:

1. remain readable while riding
2. remain interpretable in peripheral vision
3. avoid overpowering the base map
4. preserve rider mental models
5. adapt automatically without user configuration

---

## Non-Goals

Dynamic risk indicators are **not intended to:**

- represent different risk definitions
- change score meaning
- encode additional data dimensions

They exist solely as a **visual legibility system**.

---

## Relationship to Route Safety Score

Dynamic risk indicators apply to two paint contracts:

- **Route Risk Paint** visualizes segment and crossing risk results derived from the canonical route score trace for the selected analyzed route.
- **Viewport Heatmap / Road-Stress Overlay** currently visualizes speed bands as a noncanonical proxy for surrounding roads.

They do not replace the Route Safety Score and do not change how it is calculated.

---

## Implementation Rule

All UI surfaces that display the same paint mode must use the **same dynamic palette logic** for that mode, including:

- route heatmap
- segment highlighting
- cue sheet risk markers
- map overlays

This ensures consistent visual interpretation across the product without collapsing route risk paint and viewport speed overlays into the same semantic claim.

---

## Design Rule

```
Hue = mode-specific meaning
Brightness = legibility
```

The hue assigned to a given risk or speed band must **never change between day and night**.

Only brightness, contrast, and saturation may adapt to light conditions.

This preserves rider intuition and prevents confusion during long rides.

---

## Future Extensions

Possible future improvements include:

- twilight palette interpolation
- color-blind accessibility palettes
- selectable paint modes such as speed, traffic, risk, elevation gain, and remoteness
- adaptive contrast based on ambient brightness

These enhancements must maintain the core rule:

**color meaning remains constant within each selected paint mode.**


---

## Source File: docs/05-product/prod-009-iconography.md

Weight rules
Map POIs: thin
Toolbar / controls / menus: regular
Selected state: fill
Hazards: regular icon inside a colored badge/halo
Admin-only tools: regular, sometimes bold for truly internal/debug stuff

That keeps the map quiet while letting controls and hazards stay legible.

Ship set I’d use
Link tree / main actions
where to → signpost
route to → navigation-arrow
draw → pencil-simple-line
load → tray-arrow-down
vault → vault
saved → bookmark-simple
history → clock-counter-clockwise
analyze → chart-line-up
cues → traffic-sign
stops & layers → stack
dev → wrench
inspect → magnifying-glass
Map buttons
current bearing → navigation-arrow
heatmap on/off → lightbulb
day / night → sun / moon
street / satellite → map-trifold
GPS → gps or crosshair

I’d use gps for state and crosshair for “center / locate me now.”

Drawing / editing
snap on → magnet
points + miles → ruler
elevation → mountains
cancel → x-circle
edit route → pencil-simple-line
hold to peek → eye

POIs: **water** / food / **rest** / **health** / **help**
potable water → drop
natural water crossings / water presence → waves
toilets → toilet
showers → shower
restaurants / food → fork-knife
cafes → coffee
convenience / resupply → storefront
supermarket / grocery → shopping-cart
gas station → gas-pump
lodging → bed
campgrounds → tent
post office → mailbox
hospital → hospital
clinic / medical help → first-aid-kit
pharmacy → pill or prescription
police → shield or police-car
fire station → fire-truck
emergency phone → phone-call

Blunt cut:

use pill, not prescription for map POIs. Faster read.
use storefront, not ten different retail metaphors.
use fork-knife for generic food and keep coffee as the only food sub-type worth separate visual treatment.
**Nature** / tourism
peaks → mountains
viewpoints → binoculars
springs → drop
park / green / shade → tree or park
monuments / memorials / ruins → columns if you insist, but I’d demote this whole bucket
Connectivity / ride computer / future continuity
bluetooth → bluetooth
bluetooth connected → bluetooth-connected
bluetooth unavailable → bluetooth-slash or bluetooth-x
radio / transmission → broadcast or radio
cell service → cell-tower
no cell / weak cell → cell-signal-slash, cell-signal-x
wifi / offline → wifi-slash, wifi-x
speaker on/off → speaker-high, speaker-slash
microphone on/off → microphone, microphone-slash
battery states → battery-high, battery-medium, battery-low, battery-warning
charging → battery-charging
download / offline save → download or cloud-arrow-down

This is where Phosphor really earns its keep. The family gives you continuity across the whole product instead of icon soup. That matches your own product principle of using simple icons and cues rather than turning Lanterne into a data cockpit.

Hazards

Here’s the important part: don’t use raw thin icons for hazards. Lanterne already treats hazards as a distinct rider-facing signal layer, and those need faster recognition than ordinary POIs.

Use these as the base glyphs, but wrap them:

railroad crossing → train
traffic conflict / turning conflict → traffic-sign
closure / obstruction / work / impassable vibe → barricade
remote corridor → road-horizon
cellular dead zone → cell-tower or cell-signal-x
service gap → storefront with custom slash/badge treatment
generic warning tier → warning-circle / warning-diamond / warning-octagon

For the custom ones:

dangerous-angle rail crossing
left turn across traffic
metal grate bridge
pinch point

…use Phosphor as the base language, but compose a Lanterne hazard symbol, not just a naked stock icon. That means regular weight, colored disc/halo, maybe a tiny overlay arrow or grate pattern. Raw stock icons alone will be too polite.


---

## Source File: docs/05-product/prod-010-poi_categories.md

# PROD-010 — POI Categories and Mode-Aware Stop Defaults

Status: Draft  
Owner: Product  
Last Updated: 2026-03-26

## Purpose

Define Lanterne's rider-facing POI catalog for stops and route-support services, including:

- canonical top-level stop categories
- launch subcategories
- category membership rules
- mode-aware default toggle behavior
- user override and persistence behavior
- confidence and truthfulness rules for ambiguous stop types

This document is the product spec for what riders see in the Stops / Layers experience.
It is not an OSM schema dump.

---

## Product intent

Lanterne should help a rider answer a practical question quickly:

**Where can I get what I need next?**

That need may be:

- water
- calories
- caffeine / morale
- a restroom or shower
- a place to sleep or handle logistics

The stop system must reflect how long-distance riders actually think, not how map databases happen to classify amenities.

That means:

1. The user-facing taxonomy stays small and legible.
2. Messy real-world POIs may belong to more than one rider-facing category.
3. Defaults may change by ride mode.
4. Riders can override those defaults.
5. Those overrides persist.
6. Ambiguous stop types must be represented truthfully rather than implied as guaranteed services.

---

## Core design rules

### 1. Keep the rider-facing taxonomy small

Launch with five top-level stop categories:

- Eat
- Drink
- Bio
- Rest
- Boost
- Aid

Do not explode this into a 20-category ontology mess.

### 2. Support multi-category membership

Some POI subcategories are legitimately useful in more than one rider-facing category.

Examples:

- cafe belongs in Food and Boost
- convenience store belongs in Water and Food
- grocery belongs in Water and Food
- gas station belongs in Water and Food

The internal model must support one subcategory being surfaced under multiple parent categories.

### 3. No shadow mode system

POI defaults must attach to the application's canonical ride mode system.

The POI layer must **consume** the main mode/profile identifier already used elsewhere in the product.
It must not create its own parallel set of mode names or logic.

Working examples may include:

- road / normal
- randonneur
- ultra
- bikepacking_gravel

Whatever the final canonical mode IDs are, POI defaults must key off those exact IDs.

### 4. Defaults are a starting point, not a prison

Every mode has standard subcategory defaults.
Those defaults are applied automatically when the rider enters that mode.
But once a rider changes a toggle, that override belongs to them and must persist.

### 5. Be honest about uncertain stop types

Some stop types are useful because riders know they are *often* helpful, not because they are guaranteed.

Examples:

- cemeteries may have exterior spigots or hose access
- freshwater crossings may provide untreated water access

These belong in the system, but they must never be presented as guaranteed potable water.

---

## Canonical top-level categories

## 1. Eat

Use for calories and meaningful resupply.

Examples surfaced here may include:

- restaurants
- fast food
- cafes
- convenience stores
- groceries

---

## 2. Drink

Use for places a rider may reasonably seek in order to refill or obtain water.

Examples surfaced here may include:

- public drinking water
- water taps / fountains
- convenience stores
- groceries
- gas stations
- cemeteries
- freshwater crossings

### Water truth rule

Not all Water items have equal confidence.

- public drinking water = high confidence
- convenience stores / groceries / gas stations = commercial water availability likely
- cemeteries = possible / situational water source
- freshwater crossings = possible untreated water source

The UI must preserve that distinction.

---

## 3. Go

Use for bodily maintenance and hygiene.

Examples surfaced here may include:

- public restrooms
- showers
- camp shower facilities when clearly tagged

------

## 4. Rest

Use for sleep, recovery, shelter, and practical logistics during long rides.

Examples surfaced here may include:

- hostels
- motels
- B&Bs, inns and guest houses
- lodging
- shelters where clearly relevant
- post offices

Post offices belong here because for long-distance riders they are logistics anchors, not because they are literally restful.

---

## 5. Boost

Use for quick caffeine, sugar, morale or psychological lift.

Examples surfaced here may include:

- cafes
- coffee shops
- bakeries
- dessert / ice cream
- convenience-store snack stops

This category is intentionally rider-centric rather than ontologically pure.

---

## 6. Aid

A combination of health related locations and municipal services. 

Examples surfaced here may include:

- pharmacies
- hospitals
- police stations
- urgen care facitlies
- fire departments
- bike shops (added January 1, 2027)

---

## 

## Launch subcategory registry

The launch model should be defined at the **subcategory** level, not just at the category level.

Suggested launch registry:

| Subcategory ID | Rider label | Parent categories | Notes |
|---|---|---|---|
| public_drinking_water | Drinking water | Water | High-confidence potable source |
| convenience_store | Convenience store | Water, Food, Boost | Commercial resupply / drinks / snacks |
| grocery | Grocery | Water, Food | Meaningful resupply |
| gas_station | Gas station | Water, Food | Drinks, snacks, basic commercial stop |
| cemetery_water_candidate | Cemetery | Water | Possible seasonal / exterior spigot source; not guaranteed |
| freshwater_crossing | Freshwater crossing | Water | Possible untreated water source |
| restaurant | Restaurant | Food | Meal stop |
| fast_food | Fast food | Food | Fast calories |
| cafe | Cafe / coffee | Food, Boost | Canonical dual-category example |
| bakery | Bakery | Boost, Food | Short-stop fuel / morale |
| dessert | Dessert / ice cream | Boost | Psychological lift / sugar stop |
| public_restroom | Restroom | Bio | Core bodily support |
| shower | Shower | Bio | Hygiene / recovery |
| guest_house | B&B or inn | Rest | B&Bs, inns and guest houses; most are small and need booking |
| hostel | Hostel | Rest, Bio | Rest anchor; may imply shower but should not auto-assume |
| lodging | Lodging | Rest | Motel / hotel / inn |
| shelter | Shelter | Rest | Only when clearly tagged and truly useful |
| post_office | Post office | Rest | Logistics anchor |
| bike_shop | Bike shop | Aid | Bikes and parts, and often repairs. Comes from OpenStreetMap, so a shop can be missing or closed |

### Deferred from launch

| Subcategory ID | Reason deferred |
|---|---|
| repair_station | Tag coverage inconsistent; evaluate later |
| pharmacy | Useful, but not essential to v1 stop taxonomy |
| laundromat | Useful for expedition use, but not a launch-critical stop type |

Bike shops were held back at launch because OpenStreetMap misses some and keeps some that have closed. Derek decided on January 1, 2027 to show them under Aid. The same is true of every other kind of stop, and a rider with a broken bike is better off with a list to call than with none.

---

## Confidence classes

Each subcategory must carry a confidence class that controls language, icon treatment, and future note collection.

| Confidence class | Meaning | Examples |
|---|---|---|
| confirmed_service | Strongly implied by POI type | drinking water, restroom, grocery |
| likely_commercial | Commercial source likely but not guaranteed by metadata | convenience store, gas station |
| rider_inferred | Known rider heuristic; situational | cemetery water candidate |
| untreated_natural | Natural source may exist but requires rider judgment | freshwater crossing |

### UI rule

Confidence class affects:

- detail-card language
- optional info tooltip copy
- future field-note prompts
- future ranking / filtering

Confidence class does **not** create a separate visible top-level category.

---

## Detail-card copy rules for ambiguous sources

### Cemetery

Use language along the lines of:

> Often a possible seasonal water source due to exterior spigots or hose access. Not guaranteed.

### Freshwater crossing

Use language along the lines of:

> Potential untreated water source. Availability and suitability vary.

Do not label either of these as potable by default.

---

## Mode-aware defaults

## Principle

The rider should not have to reconfigure the stop system every time they switch riding context.

A bikepacking rider and a road rider do not need the same default stop mix.

Therefore:

- defaults are defined per **mode x subcategory**
- defaults are loaded automatically when a mode becomes active
- rider overrides are stored per **mode x subcategory**
- effective state = rider override when present, otherwise mode default

---

## Launch default matrix

The table below is the recommended v1 default behavior.

| Subcategory ID | Road / Normal | Randonneur | Ultra | Bikepacking / Gravel |
|---|---:|---:|---:|---:|
| public_drinking_water | on | on | on | on |
| convenience_store | on | on | on | on |
| grocery | on | on | on | on |
| gas_station | on | on | on | on |
| cemetery_water_candidate | off | on | on | on |
| freshwater_crossing | off | off | off | on |
| restaurant | on | on | on | on |
| fast_food | on | on | on | on |
| cafe | on | on | on | on |
| bakery | off | on | on | on |
| dessert | off | off | off | on |
| public_restroom | on | on | on | on |
| shower | off | off | on | on |
| hostel | off | on | on | on |
| lodging | off | on | on | on |
| shelter | off | off | on | on |
| post_office | off | off | off | on |

### Why these defaults

#### Road / Normal

Prioritize conventional, high-confidence support with minimal map clutter.

#### Randonneur

Expose more survival-oriented support for long self-supported brevets without drifting fully into expedition assumptions.

#### Ultra

Bias toward resilience and recovery support for very long efforts and sleep-deprived contexts.

#### Bikepacking / Gravel

Bias toward remote-resource discovery, logistics, and hygiene because riders are more likely to rely on unconventional or distributed support.

---

## User override behavior

## Effective toggle rule

For each subcategory in the active mode:

```text
if user_override exists for (user, mode, subcategory):
    effective_state = user_override.enabled
else:
    effective_state = mode_default.enabled
```

## Persistence rule

Overrides must persist by **mode**.

That means:

- if a rider turns cemeteries on in Bikepacking / Gravel, that preference should persist the next time they return to Bikepacking / Gravel
- that change should not automatically alter Road / Normal defaults

This keeps the system intelligent without becoming confusing.

## Reset controls

Provide both:

- **Restore defaults for this mode**
- **Restore defaults for all modes**

Do not make riders manually untangle a mess once they have customized many toggles.

---

## Persistence architecture

## Logged-out rider

Store POI overrides locally on device.

Recommended storage:

- localStorage for simple UI state, or
- IndexedDB if the app is already centralizing offline/user settings there

Recommended key shape:

```text
poiPrefs:v1
```

Recommended payload shape:

```json
{
  "mode_preferences": {
    "road": {
      "public_drinking_water": true,
      "cemetery_water_candidate": false
    },
    "bikepacking_gravel": {
      "public_drinking_water": true,
      "cemetery_water_candidate": true,
      "freshwater_crossing": true
    }
  },
  "updated_at": "2026-03-26T00:00:00Z"
}
```

## Logged-in rider

Persist preferences to the backend and mirror them locally for resilience.

Recommended relational shape:

### `user_poi_preferences`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| user_id | uuid | owner |
| mode_id | text | canonical app mode |
| subcategory_id | text | registry ID |
| enabled | boolean | override state |
| updated_at | timestamptz | last write |

### Behavior

- write-through to backend on change
- mirror locally for fast boot and offline resilience
- on login, merge local and server preferences by most recent `updated_at`
- if merge cannot be resolved cleanly, prefer newest row per `(mode_id, subcategory_id)`

This avoids both data loss and weird cross-device surprises.

---

## Registry model

The product should maintain a canonical POI subcategory registry.

Recommended shape:

### `poi_subcategory_registry`

| Column | Type | Notes |
|---|---|---|
| subcategory_id | text | stable key |
| rider_label | text | UI label |
| icon_key | text | icon mapping |
| confidence_class | text | confirmed_service / likely_commercial / rider_inferred / untreated_natural |
| launch_status | text | launch / deferred / hidden |
| sort_order | integer | drawer ordering |
| active | boolean | kill switch |

### `poi_subcategory_category_membership`

| Column | Type | Notes |
|---|---|---|
| subcategory_id | text | FK to registry |
| category_id | text | water / food / boost / bio / rest |

### `poi_mode_defaults`

| Column | Type | Notes |
|---|---|---|
| mode_id | text | canonical app mode |
| subcategory_id | text | FK to registry |
| default_enabled | boolean | default state |
| sort_order | integer | optional mode-specific ordering |

This is the cleanest shape because it separates:

- what a POI type is
- what categories it belongs to
- how it behaves by mode

Do not hard-code this logic in scattered UI components.

---

## UI behavior

## Stops / Layers drawer

The drawer should present:

1. top-level categories
2. expandable subcategory lists
3. visible on/off state for each subcategory
4. a simple reset action
5. optional info affordance for ambiguous stop types

## Recommended interaction model

- top-level category toggle controls visibility for the category as a whole
- expanding the category reveals its subcategory toggles
- subcategory toggle changes override the default for the active mode only
- mode switch rehydrates the toggles for that mode immediately
- user edits should survive app restart and sign-in state changes where possible

## Category toggle behavior

Top-level category toggles should be treated as a convenience layer in the UI, not as the source of truth.

The source of truth remains the subcategory state.

In practice:

- category ON = at least one subcategory enabled, or all enabled if user explicitly turned category on
- category OFF = all child subcategories disabled for current mode
- mixed child states should show an indeterminate visual state if supported

Do not let category toggles erase subcategory nuance invisibly.

---

## Map rendering rules

1. Mode defaults affect **which POI types are active**, not how map rendering fundamentally works.
2. Existing clustering / batching behavior remains intact.
3. Switching modes should update visible stop layers without requiring app reload.
4. User overrides should not trigger hidden global resets.
5. Ambiguous water sources should be visually distinguishable in their card copy even if they share the Water family.

---

## Field notes and future feedback loop

This document does not require full rider field-note implementation to ship v1.

But the stop model should leave room for it.

Best future candidates for confirmation prompts:

- cemetery water candidate
- freshwater crossing
- shower
- hostel

Future prompt example:

- Did you find water here?
  - Yes
  - No
  - Optional note

That future observational layer should strengthen confidence without polluting the canonical POI registry.

---

## Non-goals

This spec does not require:

- bike shops at launch (added later, on January 1, 2027)
- perfect OSM completeness
- a new independent profile system for POIs
- server-side POI preference logic before local persistence exists
- separate top-level categories for uncertain sources

---

## Final decision summary

Lanterne launches with five top-level rider-facing stop categories:

- Water
- Food
- Boost
- Bio
- Rest

Key launch decisions:

- cemeteries are included in Water as a rider-inferred water candidate
- freshwater crossings are included in Water as a possible untreated source
- cafes remain canonical to Food and also appear in Boost
- showers belong in Bio
- hostels and post offices belong in Rest
- bike shops waited at launch, and are in Aid since January 1, 2027

POI defaults are mode-aware.
Those defaults derive from the main application mode system.
Riders can override any subcategory toggle.
Those overrides persist by mode and survive app restart.

That gives Lanterne a stop system that is simple on the surface, truthful in the details, and flexible enough to serve very different long-distance riding contexts.


---

## Source File: docs/05-product/prod-010-safety_score_methodology_v3.md

# Lanterne Safety Score — Public Methodology (v3.1-launch, superseded)

> How Lanterne measures the relative motor-vehicle risk of an endurance cycling route.

---

## Supersession Notice

This v3.1 methodology is historical. The active canonical model is [DS-015 - Safety Scoring Model 5.5](../02-architecture/design/ds-015-safety_scoring_model.md).

Current doctrine:

- detail-level truth preserves independent road-risk and crossing-risk outputs
- the combined Route Safety Score is an evidence-informed product calibration, not a pure empirical truth about the universal exchange rate between road exposure and crossing exposure
- Route Family Rank is the rider-facing simplification
- there is no canonical 1-100 score, school-like curve, or A-F band
- crossing risk is additive with per-event guardrails; route-level crossing-share caps are diagnostics, not score clamps
- separated paths/MUPs carry zero continuous-road risk, while score-bearing crossings still count
- confidence follows DS-020/DS-029 risk-weighted provenance, not flat data-coverage buckets

The remaining sections document the legacy V3.1 launch model for lineage only. They must not be cited as current product or implementation authority.

---

## What the Safety Score measures

In the superseded V3.1 model, the Safety Score estimated the **relative expected motor-vehicle harm per mile** for a bicyclist on a given route and projected it into a 0-100 shell. That projection is no longer canonical.

It does **not** measure weather, fatigue, navigation difficulty, or surface quality. Those are separate layers.

---

## 1. Continuous Slice Risk

Every route is divided into slices. Each slice's risk contribution is:

```
ContinuousSliceRisk = SliceMiles × (0.60 × SpeedFactor + 0.40 × TrafficFactor) × InfraFactor × ShoulderFactor
```

### SpeedFactor

Based on posted or inferred speed limit of the road:

| Speed (mph) | SpeedFactor |
|-------------|-------------|
| ≤ 20        | 0.50        |
| 25          | 1.00        |
| 30          | 1.60        |
| 35          | 2.30        |
| 40          | 3.10        |
| 45          | 4.00        |
| 50          | 5.00        |
| 55+         | 6.20        |

Values between breakpoints are interpolated linearly.[^1]

### TrafficFactor

Based on AADT (Annual Average Daily Traffic) **per lane**:

| AADT/lane      | TrafficFactor |
|----------------|---------------|
| < 2,000        | 0.60          |
| 2,000–3,999    | 1.00          |
| 4,000–7,999    | 1.50          |
| 8,000–11,999   | 2.00          |
| 12,000–15,999  | 2.50          |
| 16,000+        | 3.00          |

Traffic data is sourced through a fallback ladder:
1. Official AADT per lane (state DOT)
2. Official AADT total ÷ known lane count
3. Official AADT total ÷ inferred lane count (default: 2)
4. Nearby inferred AADT by highway type
5. Generic road-class traffic proxy
6. Unknown (factor = 1.10)[^2]

Each step down the ladder reduces confidence in the score.

**Rider-readable equivalents:** 5,000 AADT ≈ 208 vehicles/hour ≈ 3.5 vehicles/minute during a typical daytime hour.[^3]

### InfraFactor

| Facility Type             | InfraFactor |
|---------------------------|-------------|
| Protected / fully separated | 0.50       |
| Buffered lane             | 0.68        |
| Painted lane              | 0.82        |
| No dedicated facility     | 1.00        |

Sharrows receive no credit at launch.

### ShoulderFactor

Shoulder credit applies **only** when there is no dedicated bike facility **and** speed ≥ 30 mph.

| Shoulder Class | Width           | ShoulderFactor |
|---------------|-----------------|----------------|
| None          | < 2 ft (0.6 m) | 1.00 (no credit) |
| Narrow        | 2 ft to < 4 ft (0.6 m to < 1.2 m) | 1.00 (no credit) |
| Normal        | 4 ft to < 8 ft (1.2 m to < 2.4 m) | 0.88 |
| Wide          | ≥ 8 ft (2.4 m) | 0.78 |

---

## 2. Crossing Risk Contribution

When a route crosses or enters a road with significant motor-vehicle conflict, a per-event risk contribution is added:

```
CrossingEventContribution = min(E_cap, E0 × √(SpeedFactor × TrafficFactor) × WidthFactor × ControlFactor × MovementFactor)
```

- **E0 = 0.05** — base crossing risk points. This is a policy-derived constant representing the baseline danger of a single motor-vehicle crossing, calibrated against the continuous risk scale.[^4]
- **E_cap = 0.75** — maximum risk any single crossing can contribute, preventing outlier crossings from dominating the score.[^5]

### WidthFactor

| Lanes Crossed | WidthFactor |
|---------------|-------------|
| 1–2           | 1.00        |
| 3–4           | 1.25        |
| 5–6           | 1.60        |
| 7+            | 2.00        |

### ControlFactor

| Control Type     | ControlFactor |
|------------------|---------------|
| Signalized       | 1.00          |
| Stop-controlled  | 1.05          |
| Unknown          | 1.10          |

### MovementFactor

| Movement           | MovementFactor |
|--------------------|----------------|
| Straight           | 1.00           |
| Right turn / merge | 1.05           |
| Left across traffic| 1.20           |
| Unknown            | 1.10           |

### Scoring Eligibility

A crossing enters score math when **at least one** is true:
- Crossed road speed ≥ 30 mph **and** AADT per lane ≥ 2,000/day/lane
- Lanes crossed ≥ 3
- Left across traffic on a road with speed ≥ 30 mph or AADT per lane ≥ 2,000/day/lane

---

## 3. Route Rollup

```
ContinuousRPM = TotalContinuousRisk ÷ RouteMiles
EffectiveCrossingRPM = min(RawCrossingRPM, ContinuousRPM × 0.6667)
RawRPM = ContinuousRPM + EffectiveCrossingRPM
SafetyScore = 100 ÷ (1 + e^(1.4 × (RawRPM − 2.5)))
```

Legacy V3.1 used the 0.6667 cap to keep crossings below 40% of raw route risk. DS-015 supersedes that cap: crossing events retain per-event guardrails, route rollup is additive, and crossing share is diagnostic.

---

## 4. What is NOT in the Safety Score

The following are **explicitly excluded** from the canonical score:

| Factor | Why excluded |
|--------|-------------|
| Critical stretch / hotspot penalties | Report-only — shown for awareness, not score math |
| Time-of-day traffic | Contextual only — shown in cue sheet and explainers |
| Rail crossings, cattle grids, grates | Hazard overlay only |
| Weather / lighting | Separate intelligence layer |
| Signalized/stop crossing *counts* alone | Only scored when eligibility criteria are met |

---

## 5. Grade Scale

| Score | Grade |
|-------|-------|
| 97+   | A+    |
| 93–96 | A     |
| 90–92 | A−    |
| 87–89 | B+    |
| 83–86 | B     |
| 80–82 | B−    |
| 77–79 | C+    |
| 73–76 | C     |
| 70–72 | C−    |
| 67–69 | D+    |
| 63–66 | D     |
| 60–62 | D−    |
| < 60  | F     |

---

## 6. Confidence

Score confidence is based on data coverage:
- **High** — ≥ 80% of route miles have known speed, traffic, and facility data
- **Medium** — 50–79%
- **Low** — < 50%

---

## Appendix A: Worked Crossing Examples

### Low risk crossing
A rider crosses a 2-lane, 25 mph residential street with signalized control, going straight.
- **Not score-eligible**: speed < 30 mph, AADT per lane < 2,000, lanes < 3.
- **Contribution: 0** risk points. Still counted and displayed as a crossing event.

### Medium risk crossing
A rider turns left across a 4-lane, 35 mph collector with AADT 8,000 total (4,000/lane), stop-controlled.
- Score-eligible: speed ≥ 30 AND AADT/lane ≥ 2,000.
- SpeedFactor(35) = 2.30, TrafficFactor(4000/lane) = 1.50
- √(2.30 × 1.50) = 1.857
- 0.05 × 1.857 × 1.25 (4 lanes) × 1.05 (stop) × 1.20 (left) = **0.146 risk points**

### High risk crossing
A rider turns left across a 6-lane, 45 mph arterial with AADT 24,000 total (4,000/lane), unknown control.
- SpeedFactor(45) = 4.00, TrafficFactor(4000/lane) = 1.50
- √(4.00 × 1.50) = 2.449
- 0.05 × 2.449 × 1.60 (6 lanes) × 1.10 (unknown) × 1.20 (left) = **0.259 risk points**

---

## Appendix B: Benchmark Routes

| Route Profile | Expected RPM | Expected Score | Grade |
|---------------|-------------|----------------|-------|
| 100% bike path | ~0.05 | 97+ | A+ |
| Quiet residential (25 mph, low traffic) | ~0.5–0.8 | 90+ | A |
| Mixed suburban (35 mph, medium traffic) | ~1.5–2.0 | 70–80 | C/B |
| Urban arterial (45 mph, high traffic) | ~3.0–4.0 | 35–50 | F/D |
| Highway shoulder (55 mph, high traffic) | ~4.5+ | <30 | F |

---

[^1]: SpeedFactor breakpoints are policy-derived, calibrated against FHWA pedestrian/cyclist fatality risk data and normalized for the Lanterne risk scale.
[^2]: The unknown traffic factor (1.10) is a policy choice reflecting slight conservatism — unknown roads are treated as slightly above average rather than assumed safe.
[^3]: Assuming uniform 24-hour distribution. Actual peak-hour volumes are typically 8–10% of AADT.
[^4]: E0 (0.05) means a single baseline crossing contributes roughly the same risk as 50 meters of 25 mph residential road.
[^5]: E_cap (0.75) prevents any single crossing from contributing more risk than ~0.5 miles of high-speed arterial.


---

## Source File: docs/05-product/prod-011-hazard_severity_model.md

# prod-011 — Hazards System

## Purpose

Lanterne’s hazard system exists to surface **concrete rider decision moments**, not to dump every detected anomaly onto the map.

Hazards must help a rider answer:

- Should I pay attention here?
- Should I slow down here?
- Is this a place where route geometry or infrastructure meaningfully increases risk?

This system must remain **credible, sparse, and legible**.

If hazards become overly frequent, overly generic, or visually repetitive, riders will stop trusting them.

---

## Core Principle

**Hazard markers represent rider-relevant moments, not raw database observations.**

Lanterne may internally detect many route features, but only a subset should be promoted to rider-facing hazards.

The system therefore has three layers:

1. **Detection**  
   Raw internal recognition of route features or risk-relevant conditions.

2. **Qualification**  
   Rules that determine whether a detected feature is meaningful enough to be considered a rider-facing hazard.

3. **Display**  
   Rules that determine whether a qualified hazard should actually appear on the map at the current zoom and context.

Detection alone is not sufficient for display.

---

## Design Goals

The hazard system must:

- remain sparse enough to preserve trust
- surface truly meaningful risk moments
- use consistent visual language
- avoid cluttering the map
- distinguish informational POIs from rider warnings
- favor simple, explainable rules over fragile over-modeling

---

## Non-Goals

The hazard system is **not** intended to:

- represent every route inconvenience
- encode every turn or maneuver
- expose all internal hazard detections directly
- replace broader route-level scoring
- function as a comprehensive traffic simulation

---

## Visual Language

Hazards use a distinct marker grammar from POIs.

### POIs
- circular markers
- neutral styling
- informational only

### Hazards
- diamond markers
- yellow = warning
- red = acute hazard

This creates a fast visual hierarchy:

- **circle** = information
- **diamond** = hazard
- **yellow** = caution
- **red** = danger

Hazard icons should remain visually restrained and map-native.

Generic exclamation markers may be used as an interim system while the hazard taxonomy stabilizes, but the long-term goal is to use hazard-specific internal symbols where helpful.

---

## Hazard Severity Model

Lanterne uses a deliberately simple rider-facing hazard severity model.

### Warning
Yellow diamond.

Used for hazards that require rider attention but are not inherently acute in most contexts.

### Acute Hazard
Red diamond.

Used for hazards where route geometry, infrastructure, or crossing conditions materially elevate rider risk.

### Severity Rule

Hazard severity should be simple, stable, and explainable.

If a rule cannot be easily explained to a rider or implemented consistently, it should not be part of the MVP hazard system.

---

## Display Rules

Not every qualified hazard should appear as an independent map marker.

### 1. Hazard Clustering

Multiple nearby hazards must not create “hazard confetti.”

Within a local route-distance window, only the most important hazard should be shown by default.

Additional nearby hazards should be available through tap / inspect / detail views.

### 2. Minimum Marker Spacing

Hazard markers should only appear as separate markers when they represent distinct rider decision moments.

Back-to-back hazards within a short distance should be suppressed or clustered unless severity escalates.

### 3. Zoom Discipline

At overview zoom levels, the map should show only the most meaningful hazards.

Closer zoom levels may reveal more warnings.

Inspect / admin views may reveal the full internal hazard set.

### 4. Red Must Be Rare

Red markers should remain sparse and high-trust.

If red markers become common, the system loses credibility.

---

## Hazard Taxonomy

The rider-facing hazard system should stay intentionally small.

### Supported Rider-Facing Hazards

- Railroad crossing
- Angled RR tracks
- Metal grate bridge
- Pinch point
- Service gap
- Cellular dead zone
- Remote corridor

Additional hazards may be added later only if they represent a clear rider decision moment and can be explained simply.

---

## Railroad Crossings

Railroad crossings are one of the clearest examples of a meaningful rider-facing hazard.

However, not all railroad crossings are equally risky.

Lanterne therefore distinguishes between:

- **RR Crossing**
- **Angled RR Tracks**

### Base Detection

Any crossing with railroad track interaction may qualify as an RR crossing.

### Angled RR Tracks

Use this label when the rider’s crossing angle relative to the tracks is less than 50 degrees.

This label is descriptive, not interpretive.

It describes a concrete physical condition rather than editorializing about danger.

### Railroad Crossing Severity

Use a simple angle-based rule:

- crossing angle `< 50°` → **acute hazard** (red)
- crossing angle `>= 50°` → **warning** (yellow)

This rule is intentionally simple and should not be overcomplicated in the rider-facing system.

### Recommended Display Labels

Examples:

- `RR Crossing`
- `RR Crossing · Angled RR Tracks`
- `RR Crossing · Triple-track crossing`
- `RR Crossing · Angled RR Tracks | angle=48.1°`

Detailed metadata belongs in the tooltip / drawer / inspect layer, not in the always-on map marker itself.

---

## Left-Turn Policy

Generic left-turn markers are disabled.

Reason:

Normal turning movements are too context-dependent to function as reliable standalone rider-facing hazards.

A turn alone does not create a credible physical hazard marker in the same way that:

- angled tracks
- grate bridges
- pinch points
- service gaps

do.

### Future Exception

A future intersection-conflict model may reintroduce a limited class of left-turn exposure hazards only when supported by robust context such as:

- multiple traffic lanes
- hostile crossing movement
- lack of refuge
- limited protection
- meaningful exposure

Until that model is mature, generic left-turn hazards remain off.

---

## Tooltips and Detail Layer

The map marker should remain simple.

The detail layer is where nuance belongs.

Examples of appropriate detail:

- track count
- crossing angle
- no shoulder
- posted speed
- nearby surface condition
- road classification
- signal presence
- confidence notes

The marker communicates:
- warning vs acute
- hazard location

The detail layer communicates:
- why it matters

---

## Trust and Restraint

Lanterne’s hazard system must preserve rider trust.

That means:

- no over-emitting
- no generic maneuver clutter
- no false sense of precision
- no inflation of ordinary route conditions into hazards

The system should feel selective and credible.

A rider should come to believe:

> If Lanterne marked this, it is worth noticing.

---

## Product Standard

A hazard should only be shown when it meets all three tests:

### 1. Physical Reality
Is this a real, concrete condition on the route?

### 2. Rider Relevance
Does this condition meaningfully affect rider decision-making or safety?

### 3. Display Worthiness
Is this important enough to deserve one of the limited always-on map markers?

If the answer to any of these is no, it should not appear as a rider-facing hazard marker.

---

## Implementation Guidance

The MVP implementation should prioritize:

- simple threshold logic
- sparse display rules
- high marker credibility
- clustering
- stable color semantics

Do not prematurely over-model hazard severity.

The system should first become:

- understandable
- legible
- trustworthy

before becoming more sophisticated.

---

## Guiding Principle

**Hazards should mark decision moments, not observations.**

Lanterne should feel calm, selective, and credible — not alarmist.


---

## Source File: docs/05-product/prod-012-review_surfaces.md

# prod-012 — Review Surfaces

## Purpose

Lanterne exposes route review information differently depending on who is using the system.

A solo rider, an organization-level route editor, and a developer diagnosing internal logic do not need the same level of detail.

This document defines the intent, audience, and display rules for route review surfaces.

The goal is to prevent internal diagnostics from leaking into rider-facing UX.

---

## Core Principle

**Internal granularity, external restraint.**

Lanterne may internally detect, score, and store many route-level observations, anomalies, and hazard signals.

Not all of those belong in every user-facing surface.

Review surfaces must be tailored to the decision-making needs of the audience.

---

## Audience Levels

Lanterne defines three review levels:

1. **Developer / Admin View**
2. **Power User View**
3. **User View**

Each level exists for a different purpose.

---

## 1. Developer / Admin View

### Audience
Internal developers, admins, superusers, and trusted QA operators.

### Purpose
Expose internal route diagnostics, data contradictions, enrichment issues, model oddities, and debugging signals.

This view exists to help diagnose:

- scoring contradictions
- hazard over-emission
- matching issues
- unusual segment boundaries
- enrichment anomalies
- suspicious classification behavior
- false positives / false negatives

### Characteristics
This surface may include:

- raw hazard detections
- anomaly records
- grouped contradiction patterns
- segment boundary oddities
- unusual segment breaks
- bike facility / score mismatches
- exposure diagnostics
- underlying source attributes
- provenance / OSM tags / internal logic traces
- suppressed or hidden rider-facing hazards for QA purposes

### Rules
- This surface is allowed to be dense.
- This surface is allowed to expose internal logic.
- This surface is not required to be simple for ordinary riders.
- This surface should prioritize debugging, checking, and trust-building in the model.

### Examples
Appropriate developer/admin items include:

- Protected bike lane scored risky
- Unusual segment break
- Facility / score mismatch
- Matching discontinuity
- Hidden metal grated bridge detections
- Suppressed hazard clusters
- Internal contradiction groups

---

## 2. Power User View

### Audience
Users creating, editing, curating, or managing routes at scale for an organization.

Examples:
- RUSA route designers
- route librarians
- organization-level route managers
- experienced map editors working across many routes

### Purpose
Surface route conditions that are meaningful for map design, route curation, and route quality control.

This view should help answer:

- Where are the route’s meaningful exposure corridors?
- Where are the rider-facing hazards?
- Which roads may deserve manual spot-checking?
- Which sections may be questionable for organizational routing standards?

### Characteristics
This view should be more selective than developer/admin view.

It should emphasize:
- grouped patterns
- corridor-level concerns
- strong rider-relevant exposures
- severe route warnings
- route-design-relevant exceptions

It should avoid:
- raw segment spam
- low-level internal debugging artifacts
- vague anomalies with no route-design action

### Inclusion Rules
Power users should see:

- everything shown to ordinary users
- any concentrated or grouped route-level hazard pattern
- any corridor with significant rider exposure
- any road or route section with **55 mph+ speed limit**
- any hazard cluster that may alter route design judgment
- any strong contradiction likely to indicate map truth or route suitability issues

### Exclusion Rules
Power users should not see by default:

- unusual segment breaks
- raw matcher oddities
- ungrouped internal exposure records
- low-confidence debug-only diagnostics
- repeated segment-level duplicates of the same issue

### Examples
Appropriate power-user review items include:

- High-speed exposure corridor
- Severe crossing cluster
- 55 mph+ road section
- Facility / score mismatch cluster
- Repeated hazard concentration on one corridor
- Service gap corridor
- Cellular dead zone corridor

---

## 3. User View

### Audience
Individual riders.

### Purpose
Provide a quick, credible surface for rider orientation and hazard awareness.

This view is not for debugging, taxonomy exploration, or route-model inspection.

It should help a rider do two things well:

1. orient themselves quickly on the route
2. jump into a fast real-world check such as Google Street View

### Characteristics
This surface must be sparse, simple, and high-trust.

Users should only see rider-relevant hazards that are concrete and meaningful.

The user view is not a diagnostic panel.

### User-Facing Hazard Scope
Users should see:

- rider-facing hazards
- meaningful hazard markers
- location-based warnings worth checking visually
- quick access to Street View where useful

Users should **not** see:

- left-turn markers
- regular railroad tracks / ordinary RR crossing markers
- raw anomalies
- internal contradiction categories
- unusual segment breaks
- low-level scoring logic
- route-debugging artifacts

### User Intent
For riders, this surface is primarily:

- a quick way to orient where they are
- a quick way to inspect a meaningful hazard
- a quick way to jump into Google Street View

This is not a route-debugging workflow.

---

## Review Surface Hierarchy

### Developer / Admin
Broadest and deepest surface.

Can include:
- raw detections
- grouped diagnostics
- anomalies
- contradictions
- hidden/internal records
- model oddities

### Power User
Curated route-design surface.

Can include:
- grouped exposures
- grouped hazards
- corridor-level concerns
- rider-facing hazards
- speed-based route concerns
- route-quality exceptions

### User
Narrowest and simplest surface.

Can include:
- rider-facing hazards only
- sparse, concrete warnings
- map orientation aids
- quick Street View access

---

## Hazard Visibility Policy by Audience

### Developer / Admin
May see:
- all hazard types
- clustered and uncluttered views
- suppressed hazards
- left-turn detections if still retained internally
- ordinary RR crossings
- internal hazard logic

### Power User
Should see:
- user-facing hazards
- severe route hazards
- grouped hazard patterns
- meaningful route-design risks
- 55 mph+ road sections
- any clustered route concern likely to matter to a route editor

### User
Should see:
- hazards only
- no left turns
- no regular railroad tracks / ordinary RR crossings
- no debug-only categories

User-facing hazards should remain sparse and credible.

---

## Review Surface Design Rules

### 1. Distinct audience, distinct logic
A surface should never expose information simply because it exists internally.

### 2. Group before showing
If multiple adjacent observations represent one meaningful corridor or issue, show the grouped pattern, not the raw instances.

### 3. Favor actionability
If the viewer cannot reasonably act on the information, it probably belongs in a deeper layer.

### 4. Preserve trust
A review surface with too many weak items loses credibility.

### 5. Keep rider view calm
The rider-facing view should remain selective, simple, and confidence-building.

---

## Current Product Interpretation

At present, many items in “Segments Worth Reviewing” behave like developer/admin diagnostics rather than power-user or rider-facing review items.

Examples include:
- Protected bike lane scored risky
- High speed road exposure as repeated raw instances
- Unusual segment break

These may remain valuable internally, but they should not all surface equally across all audiences.

---

## Product Standard

A review item should only appear on a given surface if it passes both tests:

### Relevance Test
Is this meaningful to this audience?

### Actionability Test
Can this audience reasonably do something useful with it?

If the answer to either is no, it should belong in a deeper layer.

---

## Guiding Principle

**Different users need different truths surfaced.**

Lanterne should not expose the same review surface to riders, route curators, and developers.

The system should stay:
- deep internally
- selective externally
- calm for riders
- useful for editors
- diagnostic for admins


---

## Source File: docs/05-product/prod-013-map_visibility_system.md

# prod-010-map_visibility_system.md

## Status
Draft

## Purpose

Define the **Map Visibility System** for Lanterne.

This document governs how hazards, POIs, indices, conditions, and future field-note signals are surfaced on the map across different product contexts.

It is **not** a hazard taxonomy document.
That belongs to hazard policy.
This document is about **surfacing, visibility, precedence, aggregation, and user control**.

---

## 1. Problem Statement

Lanterne now contains multiple kinds of map-visible intelligence:

- hazard markers
- POIs / services
- score and index overlays
- environmental conditions
- future field notes / community signals
- admin/debug inspection layers

These cannot all follow one generic zoom rule.

The old mental model — “POIs appear only when zoomed in enough” — is too crude.
The newer hazard needs also prove that “hazards” are not one visibility behavior either.

Different things matter in different contexts:

- browsing the map casually
- planning a ride before a route exists
- drawing or editing a route
- reviewing an active route
- riding with navigation running
- admin debugging / QA

The system therefore needs a **context-aware visibility engine** rather than scattered, category-specific display hacks.

---

## 2. Design Goals

1. **Future-proof the map layer system** so new categories do not require custom one-off logic.
2. **Separate calculation truth from presentation behavior.**
3. **Allow different visibility defaults by context** while preserving canonical category definitions.
4. **Give riders meaningful control** over map noisiness without turning the app into an unreadable GIS cockpit.
5. **Support both broad awareness and local detail.**
6. **Support route-corridor logic** for route planning and route review.
7. **Support index overlays and threshold warnings** as first-class citizens.
8. **Support future field notes / confidence-backed community signals** cleanly.
9. **Support admin inspection modes** without leaking them into the standard rider experience.
10. **Reduce RouteMap conditional sprawl** by centralizing visibility policy.

---

## 3. Core Product Rule

Lanterne should decide map visibility using four inputs:

1. **What kind of entity is this?**
2. **What context is the rider in?**
3. **What has the rider enabled or disabled?**
4. **At the current scale, should this appear as detail, aggregation, threshold band, or not at all?**

This means visibility is not determined by zoom alone.
It is determined by **entity class + context + user preferences + scale**.

---

## 4. Entity Families

The visibility system will treat map-visible intelligence as belonging to one of these families.

### 4.1 Hazard
Discrete hazard-like route signals.

Examples:
- angled railroad tracks
- metal grate bridges
- regular railroad crossings
- no-shoulder bridges
- pinch points
- covered bridge cautions
- future narrow underpasses / cattle grids / similar

### 4.2 POI
Discrete services, resources, and destinations.

Examples:
- water
- food
- cafes
- gas
- convenience stores
- lodging
- bike shops
- hospitals
- post offices
- showers

### 4.3 Index Overlay
Derived route or segment intelligence rendered as overlay, threshold band, or hotspot layer.

Examples:
- safety risk threshold areas
- remoteness hotspots
- fatigue hotspots
- descent risk hotspots
- future service scarcity warnings

### 4.4 Condition Overlay
Ride-time contextual overlays.

Examples:
- wind impact zones
- precipitation concern zones
- heat / cold alerts
- light / glare windows

### 4.5 Note / Observation Layer
Future rider-contributed or system-curated notes.

Examples:
- field note: seasonal cemetery spigot confirmed
- field note: bridge deck slippery when wet
- field note: store permanently closed
- confidence-backed community signal

### 4.6 Debug Overlay
Internal-only inspection layers.

Examples:
- raw hazard detections
- rejected hazard candidates
- clustering boundaries
- route corridor bounds
- suppression reasons
- fetched-but-hidden entities

---

## 5. View Contexts

The same category may surface differently depending on what the rider is doing.

### 5.1 Browse
No active route. Rider is scanning the map, exploring geography, or loosely scouting options.

### 5.2 Plan
Rider is drawing a new route or editing a route candidate.
This is more route-aware than Browse but less locked than full route review.

### 5.3 Route Review
A route exists and is being inspected as a whole.
This is where corridor-wide aggregation matters most.

### 5.4 Ride
On-bike / live navigation / glanceable mode.
Noise must be reduced aggressively.
High-salience things matter most.

### 5.5 Admin Debug
Internal inspection mode.
This context may bypass normal suppression, show raw layers, and expose reasoning / diagnostics.

---

## 6. Visibility Outcomes

For any category in any context, the system should resolve to one of a small set of render outcomes.

### 6.1 Hidden
Not shown.
May still be calculated or fetched.

### 6.2 Aggregate Bubble / Cluster
Shown as a count bubble, cluster, density marker, or corridor bubble.
Used when broad awareness matters more than exact pinpointing.

### 6.3 Individual Marker
Shown as discrete points.
Used when zoom/detail level supports precise inspection.

### 6.4 Threshold Overlay
Shown as highlighted route slices, shaded segments, or threshold breach regions.
Used mainly for index overlays and some conditions.

### 6.5 Analysis Only
Not shown as a map layer by default.
Available in explanations, summaries, comparisons, or details panels.

### 6.6 Debug Detail
Shown only in admin/debug contexts.

---

## 7. Hazard Surfacing Classes

Hazards are not one display behavior.
They split into four surfacing classes.

### 7.1 Global Persistent Hazards
Important enough to be represented even without an active route.

Examples:
- angled railroad tracks
- metal grate bridges

Behavior:
- eligible in Browse, Plan, Route Review, Ride
- may appear off-route
- broad zooms use cluster / aggregate presentation
- closer zooms may reveal individual markers
- user can still disable them

### 7.2 Route-Persistent Hazards
Important mainly in relation to a current or drafted route.

Examples:
- standard railroad crossings
- no-shoulder bridges
- pinch-point bridges
- covered bridge cautions

Behavior:
- usually not shown globally in casual browse
- shown when relevant to draft route or active route corridor
- broad route view uses route-bubble aggregation
- closer zooms reveal individual markers

### 7.3 Analysis-Only Hazards
Affect scoring or explanation but do not normally appear as persistent map markers.

Examples:
- left-turn exposure
- subtle maneuver penalties
- intersection complexity penalties

Behavior:
- contribute to analysis and explanation
- may appear in route explanation drawer, comparisons, or diagnostics
- not part of default map clutter

### 7.4 Optional Detail Hazards
Valid to surface, but likely default-off due to noise.

Examples:
- some maneuver classes
- lower-severity caution markers
- future advanced hazard categories

Behavior:
- available to users who want a richer map
- typically exposed through advanced toggles or presets
- never hard-coded out of the system entirely

---

## 8. POI Surfacing Classes

POIs should behave differently in different contexts.

### 8.1 Browse POIs
Used when the rider is casually exploring or scouting.

Behavior:
- if the user enables a category, broad-zoom aggregate awareness is allowed
- individual markers should still depend on detail level / zoom
- the system should not assume “no route = show nothing”
- the rider may pan around the map looking for food, water, lodging, etc.

Design rule:
**Browse supports aggregate awareness, not raw clutter.**

### 8.2 Plan POIs
Used while drawing or editing a route.

Behavior:
- stronger emphasis on route-proximate relevance than Browse
- broader corridor and look-ahead logic than Ride
- good context for showing lodging / resupply opportunities well beyond current viewport
- broad route or draft view should show bubbles across the candidate route

### 8.3 Route Corridor POIs
Used when a route is fully engaged / reviewed.

Behavior:
- if a POI category is enabled, the system should consider the entire active route corridor
- broad zoom shows route-level aggregate bubbles / counts
- closer zoom reveals individual markers
- distant corridor POIs should not disappear just because the viewport is broad

Design rule:
**In route contexts, relevance is corridor-based, not purely viewport-based.**

### 8.4 Ride POIs
Used during active navigation.

Behavior:
- only a small subset should matter by default
- favor high-utility categories such as water, food, lodging, bailout options, maybe bike shop / medical depending on mode
- reduce noise aggressively
- surface only near-route, near-future, or explicitly requested items

---

## 9. Index Overlay Surfacing

Indices are first-class map entities.
They should not be treated as fake POIs.

### 9.1 Supported Index Overlay Modes

#### Gradient Overlay
Continuous route or road coloring.
Useful for heatmap-like experiences.

#### Threshold Warning Overlay
Only show where an index crosses a threshold.
Examples:
- remoteness over threshold
- danger above threshold
- descent risk above threshold

#### Hotspot Overlay
Show only meaningful clusters / hotspots / notable stretches.

#### Summary Only
Visible in drawer or route summary but not on the map.

### 9.2 Initial Candidate Index Layers
- safety risk threshold
- remoteness threshold
- fatigue threshold
- descent risk threshold
- future service scarcity / bailout scarcity layer

### 9.3 Product Rule
Indices keep their canonical meaning.
What changes is:
- prominence
- default visibility
- thresholding
- explanation
- ordering by context / mode

---

## 10. Condition Overlay Surfacing

Conditions are contextual and should usually appear more selectively than stable route truth.

Examples:
- wind impact zones
- precipitation concern windows
- glare warnings
- light transitions

Behavior:
- often threshold-based rather than always-on
- strong candidate for Ride and Route Review contexts
- should remain visually lighter than the core hazard / route layer unless severe

---

## 11. Field Notes and Observation Surfacing

Future field notes should plug into this system cleanly.

### 11.1 Note Types
- rider field note
- reviewed field note
- stale / low-confidence note
- system-curated note

### 11.2 Likely Surfacing Rules
- not all notes should be always visible
- notes may aggregate at broad zoom
- notes may appear only when relevant to a category the rider has enabled
- notes may require confidence / recency rules before surfacing prominently

### 11.3 Design Rule
Notes are not the same thing as canonical hazards or POIs.
They need their own family so future confidence and freshness systems do not contaminate the core entity model.

---

## 12. User Control Model

Riders should be able to tune map noisiness, but the product should not throw them into a 50-toggle cockpit by default.

### 12.1 Rider Controls
Users may control:
- which POI categories are on
- which hazard categories are on
- which overlays are on
- whether they want a minimal vs rich map
- advanced threshold settings for selected overlays later

### 12.2 Presets
The product should support presets such as:
- Minimal
- Planning
- Hazard Aware
- Services / Resupply
- Expedition
- Custom

### 12.3 Rule
Defaults come from context.
Overrides come from user preferences.
Presets provide fast, understandable bundles.

---

## 13. Visibility Precedence Rules

The system must resolve visibility in a stable order.

### 13.1 Precedence Order

1. **Entity existence**
   - does the system actually have this entity / overlay available?
2. **Context eligibility**
   - is this category valid in the current context?
3. **User toggle / preset state**
   - has the rider enabled or disabled it?
4. **Admin override**
   - if admin/debug is active, should normal suppression be bypassed?
5. **Fetch scope**
   - viewport, local radius, route corridor, or broader cached geography?
6. **Render mode selection**
   - hidden, aggregate, marker, threshold overlay, summary only
7. **Scale / density constraints**
   - cluster, cap, or refine into detail
8. **Final style priority**
   - ensure one layer does not visually destroy another

### 13.2 Important Rule
Fetch scope and render scope are separate decisions.

Example:
- a route POI category may fetch the full route corridor
- render broad bubbles at wide zoom
- and render individual markers only when zoomed in

This separation is required to prevent future dead ends.

---

## 14. Fetch Scopes

The visibility engine should support these fetch scopes.

### 14.1 Viewport
Current visible map only.

### 14.2 Local Radius
A user-centered or map-centered radius for local browsing.

### 14.3 Route Corridor
Entire route corridor for active or drafted route.

### 14.4 Cached Regional / Tile Scope
Used mainly for aggregate browse awareness or precomputed cluster data.
This should be handled carefully for performance.

---

## 15. Aggregation Rules

Aggregation is not just a performance hack.
It is the main way the map stays readable.

### 15.1 When to Aggregate
- broad zooms
- dense categories
- route-wide review contexts
- browse contexts with category awareness turned on

### 15.2 Aggregation Types
- map cluster bubble
- category count badge
- route corridor bubble
- hotspot grouping
- threshold band

### 15.3 Product Rule
The system should prefer **truthful awareness over false precision** at broad scale.

---

## 16. Context Defaults

These are product defaults, not hard locks.

### 16.1 Browse
Default emphasis:
- minimal clutter
- aggregate hazard awareness for globally persistent hazards
- aggregate POI awareness if user enables categories
- no route-only hazard spam
- indices mostly off unless intentionally enabled

### 16.2 Plan
Default emphasis:
- route drafting support
- route-proximate hazards
- route-proximate POIs
- some broader look-ahead for lodging / resupply categories
- selected overlays helpful for decision-making

### 16.3 Route Review
Default emphasis:
- corridor-wide hazards and POIs
- score explanation support
- overlay toggles meaningful here
- broad route bubbles at large zoom, detail on zoom-in

### 16.4 Ride
Default emphasis:
- glanceability
- near-future relevance
- major warnings
- minimal clutter
- keep most optional details suppressed unless explicitly requested

### 16.5 Admin Debug
Default emphasis:
- show why things are visible or hidden
- raw markers allowed
- raw detections allowed
- suppression reasons visible
- cluster and fetch diagnostics available

---

## 17. Technical Architecture Shape

This system should be implemented as a **visibility engine**, not scattered conditional logic inside individual map components.

### 17.1 Canonical Category Registry
Each category should define:
- key
- entity family
- surfacing class / default policy
- supported contexts
- whether user-toggleable
- whether aggregate-capable
- whether threshold-capable
- allowed fetch scopes
- default context presets

### 17.2 Context Resolver
A centralized resolver should determine effective visibility using:
- category config
- current context
- user prefs
- active route state
- zoom / density / viewport
- admin flags

### 17.3 Output of Resolver
The resolver should produce something like:
- shouldFetch
- fetchScope
- shouldRender
- renderMode
- aggregateOrDetail
- suppressionReason(s)

### 17.4 Suppression Reason Logging
Especially in admin mode, the system should record why an entity did not show.

Examples:
- category disabled
- invalid in context
- no fetched entities
- route not active
- under zoom threshold for detail
- aggregated instead of detailed
- density cap applied
- threshold not met

This is essential for QA and future sanity.

---

## 18. Non-Goals

This system does **not** define:
- the full hazard taxonomy
- the scoring formulas
- the remoteness model
- note confidence algorithms
- clustering algorithm internals
- styling specifics for every icon

It defines **how already-defined intelligence gets surfaced**.

---

## 19. Acceptance Criteria

This system is correct when:

1. New categories can be added without writing one-off visibility hacks.
2. Hazards no longer all behave like one category.
3. POIs no longer depend on a single simplistic zoom rule.
4. Browse, Plan, Route Review, Ride, and Admin Debug can each have distinct defaults.
5. Route corridor POIs can remain visible in aggregate even when zoomed far out.
6. Index overlays can be surfaced without pretending they are POI markers.
7. Future field notes can plug in without warping hazard or POI logic.
8. Users can tune map density without needing to micromanage every layer by default.
9. Admin mode can explain why something did or did not render.
10. RouteMap complexity decreases or at minimum stops growing through special-case branches.

---

## 20. Recommended Next Steps

1. Convert this document into a canonical registry + resolver design.
2. Refactor existing hazard and POI logic into that system.
3. Add admin suppression-reason inspection.
4. Wire a first index overlay using the same engine.
5. Add rider presets after the engine exists.
6. Add field-note surfacing only after the family model exists.

---

## 21. Simplified Mental Model

```text
Everything visible on the map is an entity.
Every entity belongs to a family.
Every family supports a set of policies.
The current context chooses defaults.
The user can override many of them.
The engine decides whether to hide, aggregate, detail-render, or threshold-render.
Zoom influences the final form, but it does not decide visibility by itself.
```

---

## 22. Mermaid Flowchart

```mermaid
flowchart TD
    A[Map entity candidate] --> B{Entity family?}
    B -->|Hazard| C[Hazard policy path]
    B -->|POI| D[POI policy path]
    B -->|Index overlay| E[Index policy path]
    B -->|Condition overlay| F[Condition policy path]
    B -->|Field note / observation| G[Note policy path]
    B -->|Debug overlay| H[Debug policy path]

    C --> I{Current context?}
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I -->|Browse| J[Load browse defaults]
    I -->|Plan| K[Load planning defaults]
    I -->|Route Review| L[Load route-review defaults]
    I -->|Ride| M[Load ride defaults]
    I -->|Admin Debug| N[Load admin defaults]

    J --> O[Apply user preset + category toggles]
    K --> O
    L --> O
    M --> O
    N --> O

    O --> P{Admin override active?}
    P -->|Yes| Q[Allow debug bypasses]
    P -->|No| R[Normal policy path]

    Q --> S[Resolve fetch scope]
    R --> S

    S -->|Viewport| T[Fetch visible area only]
    S -->|Local radius| U[Fetch browse radius]
    S -->|Route corridor| V[Fetch full active/draft route corridor]
    S -->|Regional cached tiles| W[Fetch aggregate regional data]

    T --> X{Any entities returned?}
    U --> X
    V --> X
    W --> X

    X -->|No| Y[Hidden + log suppression reason]
    X -->|Yes| Z{Render policy outcome?}

    Z -->|Analysis only| AA[Do not render on map; surface in explanation layer]
    Z -->|Threshold overlay| AB[Render threshold band / hotspot overlay]
    Z -->|Aggregate| AC[Render cluster / bubble / corridor aggregate]
    Z -->|Detail| AD[Render individual markers]
    Z -->|Debug detail| AE[Render raw debug layer]

    AC --> AF{Zoom/density allow detail expansion?}
    AD --> AG[Apply style priority + draw]
    AB --> AG
    AE --> AG
    AA --> AH[Done]
    Y --> AH

    AF -->|No| AI[Keep aggregate view]
    AF -->|Yes| AJ[Expand to detail markers]

    AI --> AG
    AJ --> AG
    AG --> AK[Visible on map]
```

---

## 23. Example Precedence Scenarios

### Scenario A — Browse + Metal Grate Bridges On
- family: hazard
- class: global persistent
- context: browse
- result: aggregate bubbles at broad zoom, individual markers when zoomed in enough

### Scenario B — Browse + Lodging On
- family: POI
- context: browse
- result: aggregate awareness allowed, but raw marker spam suppressed

### Scenario C — Route Review + Lodging On
- family: POI
- context: route review
- fetch scope: full route corridor
- result: route bubbles across whole route, individual markers on zoom-in

### Scenario D — Route Review + Left-Turn Exposure
- family: hazard
- class: analysis-only
- result: explanation layer only unless future advanced-detail toggle explicitly enables map surfacing

### Scenario E — Ride + Remoteness Threshold Overlay
- family: index overlay
- context: ride
- result: only threshold breaches shown, not full noisy overlay

### Scenario F — Admin Debug + Metal Grate Bridge QA
- family: hazard
- context: admin debug
- result: raw markers may be forced on, aggregation may be bypassed, suppression reasons visible

---

## 24. Final Product Rule

Lanterne should not ask:

> “At what zoom do we show this?”

It should ask:

> “In this context, for this kind of thing, with this rider preference state, what is the right form of visibility?”

That is the durable system.


---

## Source File: docs/05-product/prod-013-map_visibility_system_flowchart.md

# prod-010-map_visibility_system_flowchart.md

```mermaid
flowchart TD
    A[Map entity candidate] --> B{Entity family?}
    B -->|Hazard| C[Hazard policy path]
    B -->|POI| D[POI policy path]
    B -->|Index overlay| E[Index policy path]
    B -->|Condition overlay| F[Condition policy path]
    B -->|Field note / observation| G[Note policy path]
    B -->|Debug overlay| H[Debug policy path]

    C --> I{Current context?}
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    I -->|Browse| J[Load browse defaults]
    I -->|Plan| K[Load planning defaults]
    I -->|Route Review| L[Load route-review defaults]
    I -->|Ride| M[Load ride defaults]
    I -->|Admin Debug| N[Load admin defaults]

    J --> O[Apply user preset + category toggles]
    K --> O
    L --> O
    M --> O
    N --> O

    O --> P{Admin override active?}
    P -->|Yes| Q[Allow debug bypasses]
    P -->|No| R[Normal policy path]

    Q --> S[Resolve fetch scope]
    R --> S

    S -->|Viewport| T[Fetch visible area only]
    S -->|Local radius| U[Fetch browse radius]
    S -->|Route corridor| V[Fetch full active/draft route corridor]
    S -->|Regional cached tiles| W[Fetch aggregate regional data]

    T --> X{Any entities returned?}
    U --> X
    V --> X
    W --> X

    X -->|No| Y[Hidden + log suppression reason]
    X -->|Yes| Z{Render policy outcome?}

    Z -->|Analysis only| AA[Do not render on map; surface in explanation layer]
    Z -->|Threshold overlay| AB[Render threshold band / hotspot overlay]
    Z -->|Aggregate| AC[Render cluster / bubble / corridor aggregate]
    Z -->|Detail| AD[Render individual markers]
    Z -->|Debug detail| AE[Render raw debug layer]

    AC --> AF{Zoom/density allow detail expansion?}
    AD --> AG[Apply style priority + draw]
    AB --> AG
    AE --> AG
    AA --> AH[Done]
    Y --> AH

    AF -->|No| AI[Keep aggregate view]
    AF -->|Yes| AJ[Expand to detail markers]

    AI --> AG
    AJ --> AG
    AG --> AK[Visible on map]
```


---

## Source File: docs/05-product/prod-014-lanterne_push_intelligence - Lovable Prompt.md

> - Build a production-grade **Push Intelligence subsystem** for Lanterne.
>
>   This is not a UI feature.
>   This is a **bounded domain module** that must be clean, testable, and extensible.
>
>   ------
>
>   # 🔴 Core Objective
>
>   Enabling riders to:
>
>   - plan a push
>   - execute a push
>   - track actual vs plan
>   - project forward outcomes
>   - receive prescriptive guidance
>
>   This system must remain **radically transparent** and must never collapse into a single opaque “ETA.”
>
>   ------
>
>   # 🔴 Core Design Principle (NON-NEGOTIABLE)
>
>   The system must always keep these four layers separate:
>
>   1. **Official Constraints**
>   2. **Rider Plan**
>   3. **Actual Ride State**
>   4. **Guidance / Projection**
>
>   These must exist as separate typed objects and must never be merged into one combined state.
>
>   ------
>
>   # 🔴 Architecture Requirements (CRITICAL)
>
>   Treat this as an **enterprise-style bounded domain module**.
>
>   ## Separation of concerns
>
>   - Business logic MUST NOT exist in React components
>   - Projection math MUST live in pure functions
>   - Database access MUST be isolated in repositories
>   - Planner mode and ride mode MUST use the same engine
>   - No duplication of timing logic across files
>
>   ## Required layers
>
>   ### 1. Domain Layer (types + contracts)
>
>   Defines all core objects:
>
>   - Push
>   - OfficialConstraints
>   - PushPlan
>   - PushRunState
>   - RiderModel
>   - Stop
>   - ProjectionOutput
>
>   ### 2. Engine Layer (pure logic)
>
>   All calculations:
>
>   - projection
>   - required speed
>   - required watts
>   - stop budget
>   - gap calculations
>
>   Pure functions only:
>
>   - no side effects
>   - no DB
>   - no UI
>
>   ### 3. Runtime Layer (orchestration)
>
>   Handles:
>
>   - GPS updates (~15–30 sec cadence)
>   - event handling
>   - state transitions
>   - recalculation triggers
>
>   ### 4. Repository Layer
>
>   Handles:
>
>   - Supabase reads/writes
>   - push state
>   - events
>   - snapshots
>
>   No DB calls outside this layer.
>
>   ### 5. Adapter Layer
>
>   Maps:
>
>   - route slices → engine input
>   - cues → engine input
>   - rider samples → rider model
>   - future Strava data → rider samples
>
>   ### 6. UI Layer (consumer only)
>
>   - renders data
>   - dispatches actions
>   - no calculations
>
>   ------
>
>   # 🔴 Required Folder Structure
>
>   ```text
>   src/lib/push-intelligence/
>     domain/
>       types.ts
>       official-constraints.ts
>       push-plan.ts
>       push-state.ts
>       rider-model.ts
>       stop.ts
>       projection.ts
>   
>     engine/
>       project-push.ts
>       compute-speed.ts
>       compute-watts.ts
>       compute-gap.ts
>       compute-stop-budget.ts
>   
>     runtime/
>       reducer.ts
>       event-handlers.ts
>       recalculation-policy.ts
>   
>     repos/
>       pushes-repo.ts
>       push-plans-repo.ts
>       push-events-repo.ts
>       projection-repo.ts
>   
>     adapters/
>       route-adapter.ts
>       cue-adapter.ts
>       rider-adapter.ts
>   
>     selectors/
>       get-finish-cushion.ts
>       get-required-effort.ts
>       get-stop-budget.ts
>   
>     tests/
>       projection.test.ts
>       stop-logic.test.ts
>       reconciliation.test.ts
>   ```
>
>   ------
>
>   # 🔴 Core Entities
>
>   ## Push
>
>   - id
>   - route_id
>   - start_mile
>   - end_mile
>   - type
>   - status
>
>   ## Official Constraints
>
>   - official_start_time
>   - official_finish_time OR ruleset
>   - control points (optional)
>
>   ## Push Plan (versioned)
>
>   - planned_departure_time
>   - pace_basis (plan / rider_model / hybrid)
>   - planned_flat_speed
>   - rider_model_id
>   - performance_basis_default (last_60_min)
>
>   ## Stops
>
>   - index
>   - label
>   - mile
>   - planned_duration
>   - anchor_type
>
>   ## Push Run State
>
>   - current_mile
>   - moving_time
>   - stopped_time
>   - recent_speed (last 60 min)
>   - active_stop
>
>   ## Projection Output
>
>   - finish_eta
>   - gap_to_plan
>   - gap_to_cutoff
>   - required_speed
>   - required_watts (optional)
>   - stop_budget
>   - explanation
>
>   ------
>
>   # 🔴 Core Logic
>
>   ## Projection Engine (PURE FUNCTION)
>
>   Inputs:
>
>   - route slices (distance + grade)
>   - rider model
>   - plan
>   - actual state
>   - stops
>
>   Steps:
>
>   1. Compute baseline speed per segment
>      - terrain-adjusted
>      - rider-specific if available
>   2. Adjust with observed performance
>      - default: last 60 min
>   3. Simulate forward
>      - accumulate time
>      - inject stop durations
>   4. Output:
>      - finish ETA
>      - cue ETAs
>      - gap to plan
>      - gap to cutoff
>      - required speed
>      - required watts (if available)
>      - stop budget
>
>   ------
>
>   # 🔴 Recalculation Triggers
>
>   Recompute ONLY when:
>
>   - GPS update (15–30 sec cadence)
>   - stop start
>   - stop end
>   - stop skipped
>   - plan changed
>   - ride start
>   - ride end
>
>   DO NOT recompute continuously.
>
>   ------
>
>   # 🔴 Stop Logic
>
>   - detect or confirm stop start
>   - track stop duration
>   - on resume → update projections
>
>   If rider skips stop:
>   Prompt:
>
>   - move stop forward
>   - remove stop
>   - ignore
>
>   ------
>
>   # 🔴 Rider Model
>
>   Rev 1:
>
>   Inputs:
>
>   - distance
>   - moving time
>   - elevation
>   - optional watts
>
>   Outputs:
>
>   - flat speed
>   - terrain slowdown curve
>
>   If watts available:
>
>   - compute required watts
>
>   If not:
>
>   - DO NOT fabricate
>
>   ------
>
>   # 🔴 UI Integration
>
>   Expose data as objects:
>
>   - finish_cushion
>   - required_speed
>   - required_watts
>   - stop_budget
>   - next_control_cushion
>
>   UI tiles consume these.
>
>   Do NOT hardcode UI logic in engine.
>
>   ------
>
>   # 🔴 Defaults
>
>   - performance basis: last 60 min
>   - primary metric: finish cushion
>   - fallback: flat speed
>   - fallback stops: none
>
>   ------
>
>   # 🔴 Constraints
>
>   - All outputs must be explainable
>   - No hidden blending of plan vs actual
>   - No fake precision
>   - Must work with intermittent GPS
>   - Must degrade gracefully
>
>   ------
>
>   # 🔴 Quality Bar
>
>   - deterministic outputs for same inputs
>   - unit-testable logic
>   - no DB calls in components
>   - no projection logic in UI
>   - single source of truth per concept
>
>   ------
>
>   # 🔴 Extensibility (REQUIRED)
>
>   Must support future:
>
>   - Strava ingestion (rider samples)
>   - multi-push expedition logic
>   - power sensor integration
>   - tile-based UI expansion
>
>   These must plug in via adapters, NOT rewrite engine logic.
>
>   ------
>
>   # 🔴 Deliverables
>
>   Implement:
>
>   1. database schema integration
>   2. pure projection engine
>   3. runtime reducer
>   4. stop handling logic
>   5. projection snapshot system
>   6. clean API for UI consumption
>
>   ------
>
>   # 🔴 Final Rule
>
>   This system must answer:
>
>   > “What happens if I keep going like this, and what should I do next?”
>
>   Not:
>
>   > “What numbers can we show on a screen?”


---

## Source File: docs/05-product/prod-014-lanterne_push_intelligence.md

# PROD-014 — Lanterne Push Intelligence

## Lanterne now understands the ride, not just the route

Lanterne was built to answer a simple question:

**What is this road actually like?**

We broke routes into truth:

- traffic
- support
- remoteness
- surface
- environmental conditions

That helped riders understand what they were getting into before they left home.

But once the ride begins, a different question takes over:

**Am I still going to make it?**

Until now, no tool has answered that well.

Cycling computers show what already happened:

- speed
- distance
- power
- heart rate

They do not tell you what happens next.

------

## Introducing Push Intelligence

Lanterne now models a ride as a **push**.

A push is a block of execution:

- a 200K
- a 600K
- a 1200K
- a day in a multi-day crossing
- a “ride until I crack” effort

Instead of treating a ride as one long average, Lanterne now understands:

- what you planned
- what actually happened
- what the rules demand
- what happens next

------

## What Lanterne shows you now

Before the ride:

- When you’ll hit each cue
- When you’ll finish
- How much room you have before the cutoff
- How many stops you can afford
- How hard you’ll need to ride

During the ride:

- Your projected finish time
- Your gap to your plan
- Your gap to the cutoff
- The pace you need from here
- The effort you need from here (watts, if you ride with power)
- How much time you can still afford to stop

After each stop:

- What it cost you
- Whether it matters
- What changed

------

## Not just tracking — guidance

Lanterne does not just tell you what is happening.

It tells you what to do.

If you’re slipping:

- how much faster you need to ride

If you’re ahead:

- how much time you can spend

If you’re on the edge:

- whether you need to change the plan

------

## Stops are part of the ride

Stops aren’t noise.

They’re where rides are won or lost.

Lanterne lets you:

- plan stops
- track them live
- adjust them on the fly

If you skip a stop:

> “Still planning to stop before the next control?”

If you take too long:

> “That cost you 12 minutes. You’re now 18 minutes behind plan.”

No guessing. No pretending.

------

## Built for how riders actually ride

Some riders think in speed.

Some riders think in watts.

Lanterne supports both.

If you ride with power, you’ll see:

- the effort you need to hold
- not just the speed you’ll end up with

Because serious riders don’t chase mph.
They manage effort.

------

## Multi-day rides, finally handled properly

Lanterne doesn’t force you to pretend a 20-day ride is one giant effort.

It breaks rides into pushes.

After each push, it helps you decide:

- Keep the original goal?
- Tighten the next pushes?
- Or adjust the plan and be honest about it?

No silent changes. No fake optimism.

------

## Built for the real world

Lanterne works with:

- intermittent GPS
- imperfect plans
- missed stops
- changing conditions

It doesn’t assume perfection.

It shows you the truth, and helps you decide what to do next.

------

## The next step

Lanterne started as route intelligence.

Now it becomes ride intelligence.

Because the question isn’t just:

> “What is this road?”

It’s:

> “What happens if I keep going like this?”

---

## Source File: docs/05-product/prod-015-event-notes.md

# Event notes

Event notes are public, single-column letters with large Georgia text, warm off-white ink (`#eeeae2`), and a charcoal background (`#171819`). The supplied white Lanterne wordmark with its colored flame A and a quiet footer frame the writing. The CRCX note lives at `/crcx`. Editable pages also live at `/about`, `/reflectors`, and `/app`. Reflectors and App contain Derek’s approved introductory articles; About remains a “More soon.” starter page. The homepage continues to open the map application. Older links `/eyecatcher` and `/eyecatchers` redirect to `/reflectors`; `/lanterne` redirects to `/app`.

## Add a note

Add new pages in `src/content/event-notes.ts`. Each entry defines its URL path, event label, browser title, description, paragraphs, signature, optional links, and optional media. Entries register their own routes through `src/App.tsx`; no separate page component is needed. Choose a unique path that does not collide with an existing application route.

The first note preserves Derek's supplied wording and Instagram destination. Its photo is stored at `public/assets/events/crcx-ride.jpeg`, so deployment does not depend on access to his Photos library.

Printable direct QR assets are in `docs/05-product/assets/crcx-direct-qr.svg` and `.png`. They encode `https://lanterne.io/crcx` itself. The previously supplied sticker's QR uses a short-link provider and currently opens the homepage; replace that QR with the direct asset before printing.

Set `intro: true` to open with the existing Lanterne intro film. CRCX enables this. Visitors tap play to hear the film, then the screen fades into the letter when it ends. A “Read the note” shortcut and Escape reveal the letter immediately. The letter remains accessible if the video fails to load. This mode omits the app's map-gesture tutorial and does not read or change `lanterneIntroSeen`; a fresh visit to the note starts with the film even for an existing app visitor. Omit `intro` for a note that opens directly on the writing.

An image entry needs `src`, descriptive `alt`, and intrinsic `width` and `height`. An optional `caption` appears below the image. Images retain their full proportions. Optional `afterParagraph` places media before the writing (`0`) or after a numbered paragraph (`1` through the paragraph count). Omit it to keep the existing end-of-page placement. Optional image `align` is `full`, `left`, or `right`; left/right images wrap alongside the writing at widths of 700 px and above and become full width on smaller screens. Videos may be positioned in the writing and retain a full-width frame.

Add a YouTube video to the `media` array using its eleven-character video ID:

```ts
{
  type: "youtube",
  videoId: "VIDEO_ID_11",
  title: "A descriptive video title",
  caption: "An optional caption",
}
```

Replace the placeholder ID before publishing. Embeds use YouTube's privacy-enhanced host, lazy loading, a responsive 16:9 frame, and no autoplay. Multiple images, videos, and links are supported. Omit `media` or `links` for a plain letter. No additional YouTube video has been selected for CRCX.

## Edit inline: draft, then publish

Open `/crcx?edit=1` (or choose “Edit note” in the footer) and sign in. Signed-in users can edit and preview a private draft on their own device; only Lanterne administrators can publish. Click the writing to edit it directly. Paragraphs, signature, event name, links, image URLs/descriptions/captions, and YouTube videos can be changed in the page. Page details contains the browser title, description, and intro toggle. The registered URL stays fixed so printed QR codes keep working.

Paragraphs support simple text formatting in Preview and the reader: start a paragraph with `#`, `##`, or `###` followed by a space for a heading; surround words with `**` for bold. Other text and HTML stay literal. The editor retains these markers in the source text.

Choose **+ Insert photo** before the writing or after any paragraph, paste a photo URL, and supply its description. Every image has **Placement** and **Image layout** controls. Choose full width, left with text wrapping, or right with text wrapping. Existing photos can be moved from the end into the writing; removing a paragraph retains its images at the nearest preceding position. Preview uses the same ordering and wrapping as the published view. Images are added by URL; file uploads are not part of this editor.

Typing saves a private draft in this browser's local storage, scoped to the signed-in user and page. Drafts do not sync between devices and are lost if browser storage is cleared. Preview shows the draft without publishing. For administrators, **Publish changes** explicitly publishes for everyone. Other signed-in users see a private-draft notice and a disabled Publish button. Discard restores the loaded live version. Failed publishing keeps the local draft. A newer live version blocks stale publication; inspect it before explicitly keeping the draft for a subsequent publish.

Published overrides use the existing `app_config` table, key `event-note:published:/crcx`, value `{ version: 1, note }`. Existing public SELECT and administrator INSERT/UPDATE RLS policies remain the authorization boundary. No private drafts enter this publicly readable table. Writes require a verified session and use conditional updates on `updated_at` (or an initial insert) to detect competing publishes. No schema, policy, Supabase client, or backend changes are required. Only bounded plain content is accepted; published links require HTTPS and video embeds accept YouTube IDs from supported hosts. Invalid content cannot preview or publish.

On load, a valid published override takes precedence over the checked-in default. Repository-authored copy may also be published through the normal frontend release process when no override exists; verify that boundary before releasing content. If public content cannot load, reading falls back to the bundled note; the editor blocks publishing until it can load the live version successfully. Removing an override intentionally requires an administrator/operator action outside this editor. New event paths still require a code release.

The intro video has no overlaid Lanterne logo. The letter has no visible “A note from Derek” label; its event name remains an accessible heading.

## Scope and release

Content overrides publish without a frontend redeployment. The page reads without authentication, map controls, or loading the main route-analysis application. Reading pages restore browser scrolling and zoom without changing the map application's viewport contract.

The loader is `src/pages/EventNote.tsx`, the shared reading layout is `src/pages/EventNoteView.tsx`, and styles are in `src/pages/EventNote.css`. The editor is lazy-loaded only when requested. Existing app routes and providers live in `src/MainApplication.tsx` and load when needed.

Public wording and claims remain subject to the human gate in `AGENTS.md`. Implementation validation does not certify a phase or authorize merging or production deployment.


---

## Source File: docs/05-product/prod-015-future-hazard-controls.md

# PROD-015 — Future hazard controls

**Status:** Future product/design catalog, 2026-10-07. These controls are not available in the current settings UI.
**Owner:** Derek Minner
**Decision:** Keep the current drawer compact and expose live controls only. Move planned controls into this catalog.
**Related:** [PROD-011 Hazards System](prod-011-hazard_severity_model.md), [DS-028 Hazard Ingestion, Normalization, and Presentation](../02-architecture/design/ds-028-hazard_ingestion_normalization_and_presentation_spec.md), [compact drawer phase](../04-execution/compact-hazard-settings-phase-ticket.md).

## Current versus future

The current interface has four presentation groups: Road surface, Conflict points, Pinch points, Surroundings. Road surface collects the existing live metal-surface and wheel-catching filters. Railroad tracks is one visible control governing both existing rail aliases. These presentation groups do not recategorize canonical hazard evidence or change severity, route qualification, scoring, marker paint, persisted IDs or preferences.

The 21 entries below were marked `planned` in `src/lib/presentation/hazard-registry.ts` on 2026-10-07. Their stable IDs remain in the registry for stored preferences and future work, but neither the compact drawer nor the compatibility subtype sheet exposes them as switches. Since December 24, 2026 three of them are live, with data from the notes Lanterne wrote ([DS-028 §2.8](../02-architecture/design/ds-028-hazard_ingestion_normalization_and_presentation_spec.md)): `loose_sand_gravel`, `blind_turn` and `flood_prone_low_road`. No planned toggle produces data or guarantees coverage. The old category is retained here as source context; the eventual grouping of moving hazards needs a separate product decision.

## Deferred catalog

| Existing category | Stable toggle ID | Rider label | Qualification to preserve | Intended source path |
|---|---|---|---|---|
| road_surface | `loose_sand_gravel` | Loose sand/gravel | Recurring loose aggregate on pavement or shoulder. | Future user reports and surface-condition layers |
| road_surface | `shoulder_debris` | Shoulder debris | Debris that forces riders out of the shoulder or bikeable edge. | Future user reports |
| road_surface | `asphalt_cracks` | Asphalt cracks | Recurring cracks, seams, or broken asphalt surface. | Future user reports and pavement-condition layers |
| road_surface | `cobbles` | Cobbles | Cobbled or set-stone road surface. | Future OSM surface tags and user reports |
| road_surface | `potholes` | Potholes | Common or recurring pothole zones. | Future user reports |
| road_surface | `concrete_gaps` | Concrete gaps | Surface-level seams or slab gaps that affect ride quality. | Future user reports |
| wheel_grabbers | `gapped_storm_grate` | Gapped storm grate | Storm drain or grate gap aligned with the riding line. | Future user reports |
| wheel_grabbers | `deep_pothole` | Deep pothole | Individual severe pothole likely to trap or deflect a wheel. | Future user reports |
| wheel_grabbers | `deep_concrete_gap` | Deep concrete gap | Individual severe slab gap likely to trap or deflect a wheel. | Future user reports |
| dynamic_hazards | `wildlife_crossing` | Wildlife crossing | Known animal crossing or frequent wildlife conflict point. | Future user reports and advisory layers |
| dynamic_hazards | `loose_dog` | Loose dog | Known loose-dog location reported by riders. | Future user reports |
| dynamic_hazards | `pedestrians` | Pedestrians | Known pedestrian-heavy riding conflict point. | Future user reports and local activity layers |
| dynamic_hazards | `parked_door_swing` | Parked door swing | Door-zone exposure where parked cars conflict with the riding line. | Future user reports and parking-context layers |
| pinch_points | `tight_guardrail` | Tight guardrail | Guardrail or barrier that removes recovery room. | Future user reports and barrier layers |
| pinch_points | `shoulder_ends` | Shoulder ends | Abrupt loss of shoulder or bikeable edge. | Future user reports and road-edge layers |
| surroundings | `cliff_edge` | Cliff edge | Exposed edge or steep drop near the riding line. | Future user reports and terrain-edge layers |
| surroundings | `falling_rocks` | Falling rocks | Known rockfall exposure near the riding line. | Future user reports and advisory layers |
| surroundings | `blind_turn` | Blind turn | Sight-line limited curve or turn reported as rider-relevant. | Future user reports and geometry layers |
| surroundings | `large_wildlife_advisory` | Large wildlife advisory | Static advisory area for recurring large-wildlife exposure. | Future advisory layers |
| surroundings | `weather_exposure_zone` | Weather exposure zone | Static exposure area; live weather remains a separate future layer. | Future exposure layers |
| surroundings | `flood_prone_low_road` | Flood-prone low road | Low road or crossing with recurring flood exposure. | Future advisory layers and user reports |

## Admission into the UI

### Route and viewport context

Derek clarified that hazard viewing must work against the current viewport when no route is loaded, and against the route when one is loaded. The compact settings remain available in both contexts. The unavailable-data explanation uses “this area” without a route and “this route” with one. The current map host has no viewport-only hazard retrieval wired to this drawer, so no-route availability remains explicitly unavailable. Adding viewport evidence, its spatial query ownership, coverage and freshness is separate future work; an empty viewport result must never be treated as verified absence without coverage evidence.

A future implementation must establish an actual producer or report intake, route attachment, provenance, qualification, coverage and explicit unavailable states before a switch becomes current. Temporary reports need defined freshness and expiry. The existing DS-028 topology and route-qualification rules still apply. Planned source paths in this table are ideas, not implemented integrations.

Preserve prior child choices independently of parent visibility gates. Product review must resolve the eventual presentation group and rider-facing wording; independent implementation review and ChatGPT/Derek final gate must check the receipts before cutover. This catalog does not schedule or authorize any future implementation.

## Color exploration

The compact settings drawer uses neutral controls. A local preview compares small orange/red/blue/green icon accents across Hazards, Stops and Layers with white icons. Labels stay white on the common charcoal surface. Category accents identify controls, not assign severity or mark a route safe. The final category palette is undecided. Existing warning/acute hazard marker colors and scoring colors remain governed by their current contracts.


---

## Source File: docs/05-product/prod-016-ride_journals_and_local_knowledge.md

# Ride Journals and local knowledge

**Product 016 · December 22, 2026**

A rider gets home safely, savors the experience and goes as far as possible, in that order. Along the way they might learn something worth leaving for the next rider.

Imagine stopping at a park because you need a restroom. You should know which door to try, whether it is likely to be open and what to do if it is closed. If you have time, you can learn why green mist moves across the fountain when a trolley passes underneath. You might find another cyclist’s account of the night they came through. Weeks later you might write about what happened to you there.

That last step is voluntary. A reader who never posts deserves the whole experience. A rider who corrects the location of the door has contributed something valuable, even if they never publish an essay.

## What makes this a community

The place gives two strangers something in common. One rider might be thinking about the person who taught them to ride. The next might be reading those words on the same bench years later. Leave room for the part of a ride that never shows up in a track or a photograph.

Start with the writer’s account. Let the writer choose which passages belong on the map. Let a reader find the full story, follow another account of that place or quietly move on. If the story mentions an unexpected place to fill a bottle, give a researcher enough context to check it. Once verified, the tip can help someone who never reads either story.

## Choose the decision before changing the feature

Read the paired decision for the reason and the living specification for behavior and acceptance examples. **Recorded** captures the direction and boundaries of this edition. It does not accept older proposals, authorize partner relationships or claim future work is running. Preserve the recorded decision. Supersede it explicitly if the direction changes. Update the companion spec when implementation changes.

| When changing… | Decision | Specification |
|---|---|---|
| Journal authorship | [ADR-074 · Ride Journals and the writing community](../03-adrs/adr-074-ride_journals_and_the_writing_community.md) | [DS-071 · Writing, reading and publishing an edition](../02-architecture/design/ds-071-ride_journals_and_the_writing_community_spec.md) |
| Places and routes | [ADR-075 · Linking passages, places and routes](../03-adrs/adr-075-linking_passages_places_and_routes.md) | [DS-072 · Finding a story on a ride and returning to the passage](../02-architecture/design/ds-072-linking_passages_places_and_routes_spec.md) |
| Local sources | [ADR-076 · Local sources and contributor relationships](../03-adrs/adr-076-local_sources_and_contributor_relationships.md) | [DS-073 · Building a city reference directory and crediting contributors](../02-architecture/design/ds-073-local_sources_and_contributor_relationships_spec.md) |
| Place research | [ADR-077 · Official Stops and practical Field Notes](../03-adrs/adr-077-official_stops_and_practical_field_notes.md) | [DS-074 · Screening, reconciling and researching places](../02-architecture/design/ds-074-official_stops_and_practical_field_notes_spec.md) |
| Availability | [ADR-078 · Service hours and changes in access](../03-adrs/adr-078-service_hours_and_changes_in_access.md) | [DS-075 · Evaluating service hours and rechecking changes](../02-architecture/design/ds-075-service_hours_and_changes_in_access_spec.md) |
| Almanac | [ADR-079 · The Cyclist’s Almanac](../03-adrs/adr-079-cyclists_almanac.md) | [DS-076 · Selecting, writing and presenting Almanac cards](../02-architecture/design/ds-076-cyclists_almanac_spec.md) |
| Images and galleries | [ADR-080 · Illustrations and the original photographs](../03-adrs/adr-080-illustrations_and_original_photographs.md) | [DS-077 · Reversible images, galleries and reading in the dark](../02-architecture/design/ds-077-illustrations_and_original_photographs_spec.md) |
| Rider participation | [ADR-081 · Rider contributions and independent confirmation](../03-adrs/adr-081-rider_contributions_and_independent_confirmation.md) | [DS-078 · Helpful marks, comments, private notes and corrections](../02-architecture/design/ds-078-rider_contributions_and_independent_confirmation_spec.md) |
| Group rides | [ADR-082 · Group rides and meeting places](../03-adrs/adr-082-group_rides_and_meeting_places.md) | [DS-079 · Recurring rides, dated evidence and changes](../02-architecture/design/ds-079-group_rides_and_meeting_places_spec.md) |
| Getting around | [ADR-085 · One app for the map and the reading pages](../03-adrs/adr-085-one_app_for_the_map_and_reading.md) | [DS-081 · Moving between the map and the reading pages](../02-architecture/design/ds-081-moving_between_the_map_and_reading_spec.md) |
| Local partners | [ADR-083 · Local shops, listing stewardship and partnerships](../03-adrs/adr-083-local_shops_listing_stewardship_and_partnerships.md) | [DS-080 · Shop profiles, listing claims and business relationships](../02-architecture/design/ds-080-local_shops_listing_stewardship_and_partnerships_spec.md) |

## How one ride connects to another

1. Begin at [the hospital in Butler](https://www.lanterne.io/journal/derek-minner/ride-of-my-life-part-1). Turn over the drawing to see the bicycle outside. The author chose a ride about the places he lived. That choice gives a reader a story without making his homes destinations.
2. Arrive at [the Liberty Bell](https://www.lanterne.io/journal/places/liberty-bell) from the map. Read the practical tip, read the finish of Part 2 there and follow the [Almanac](https://www.lanterne.io/almanac?place=C0021) into local cycling history. Each kind of writing names its source.
3. At [Point Pleasant, Ohio](https://www.lanterne.io/journal/places/point-pleasant), a different ride brings the reader to a different birthplace. The dimensions of a small house make sense in bicycle lengths. **Read from here** opens the relevant paragraph of *Kentucky Roulette*. The historical account, photograph and published course each answer a different question.
4. A regional publication could add two more perspectives. [Julian Bender’s account](https://www.thetrellisphilly.com/reflections-on-the-jersey-devil-hunt-pt-1/) explains how he chose roads through the Pine Barrens. [Dan Powers’s account](https://www.thetrellisphilly.com/speak-of-the-devil/) describes riding a section. Link out with credit. A local writer can remain published elsewhere. This is an example of future curation.

## What crosses a boundary?

| From | What may carry over | What needs a separate decision or check |
|---|---|---|
| A story or photograph | An attributed memory, link or research lead | Publication rights, a public pin, service facts and present conditions |
| An Official Stop | A facility, service and source | Rider-specific advice, access, hours, water quality and route relevance |
| A practical Field Note | A useful observation with scope and date | An independent confirmation, editorial recommendation or Almanac story |
| A guide listing | One discussion and helpful count across its cards | A private note, correction, ownership or new claim |
| A club calendar | A sourced occurrence, place and role | Recurrence, tonight’s status, a return trip, parking or a business deal |
| A course or a ride | A labeled connection to the writing | The rider’s precise track, an entrance, safe passage or a score |

A correction can change tomorrow’s advice without rewriting yesterday’s memory. A new report about a damaged bridge belongs in the evidence process. A memoir of crossing it in the rain remains the author’s account. Keep [route and score authority](../03-adrs/adr-059-single_route_truth_and_score_ledger_pipeline.md), [independent confirmation](../03-adrs/adr-028-field_note_confirmation_model.md) and [observation boundaries](../03-adrs/adr-040-user-observations-as-overlay-evidence-not-canonical-truth.md) intact.

## Release boundary

**December 23 edition.** One writer, 21 public entries, 185 reversible illustrations and 15 mapped landmarks across two rides. Philadelphia has a separately readable guide, Almanac, sources, ride examples and listing discussions. The map and the six sections are one app: Map, Journals, Places, Almanac, Group rides and Sources. The [journal](../../scripts/journal/README.md) and [city guide](../../scripts/city-guide/README.md) have separate publishing procedures.

**Still open.** Self-service publishing, ongoing research jobs, time-of-arrival filtering, narrated Almanac cards, live schedule monitoring, checked listing claims and merchant offers each need implementation and verification. [ADR-086](../03-adrs/adr-086-value_added_services_at_cost_plus_40_percent.md) sets what listeners and writers pay for voices, pictures and AI. Payment to writers, syndication, moderation of new writing and who may speak for a group remain product decisions. No outreach is implied.

For a new city or refresh, start with [SYS-011 · City research and publication](../04-execution/01_system_manuals/sys-011-city_research_and_publication.md).

## Review a change

Walk it once from a map pin and once from a byline. Check the failure path with no signal, no permission, stale evidence or a missing picture. Verify useful information stays legible with the story closed, and that opening a story never alters the route. Try a second author, a second branch of a shop and a second pass through a place. A new version should make it easier to help another rider without rewarding attention, speed or distance.


---

## Source File: docs/05-product/prod-017-bike-maintenance-guide.md

# Bike maintenance from mileage — tentative

**Status: tentative. An idea, not a decision.** Raised by Derek on 2026-12-07. Nothing here is built.

## The opening

Strava, Garmin and similar tools are multisport, so bike care isn't their focus, even though they already know how far each bike has gone. Lanterne is only about the bike, so it can turn that mileage into maintenance reminders. That fits the multi-tool ([ADR-087](../03-adrs/adr-087-lanterne_is_a_digital_multi_tool.md)).

## The data is there

Checked on 2026-12-07 against a real account through Strava's API: the athlete's gear list returns each bike with its name, frame type, retired flag and **total distance**, and an activity carries the **gear id** of its bike when one was set. A ride with no bike set has no gear id. So mileage per bike, and mileage since a date, can be worked out for the rides a rider can share and that have the right bike on them, and only for those.

Three cautions:

- **Mileage is only as accurate as the rider's bike tagging.** Activities are credited to whatever bike was set for them, often a default. Lanterne should show which bike it is counting, and let the rider correct it.
- **Some rides have no bike.** Lanterne should say how many rides it could not count, not guess a bike for them.
- **Gear lists include indoor and retired bikes.** Smart trainers and virtual-riding "bikes" accumulate distance with no chain wear on the road bike. Retired bikes should be skipped, and trainers excluded or handled differently.

## Three settings

Derek's framing: the guide's reminders have three settings.

1. **Off.**
2. **Full-service.** Reminders to take the bike to the shop: "about due for a service".
3. **Self-service.** Reminders for riders who maintain their own bikes, with what to check and how.

**Lanterne encourages self-service.** Derek: *"encourage self service because it's a conduit to self-sufficiency which is part of rando ethos."* Being able to fix your own bike on the road is part of riding far, so the reminders also teach and don't just nag.

## How it might work

- The rider says what was done ("new chain", "had it serviced") and Lanterne resets that component's count from that date. Lanterne keeps this service log itself: Strava lets riders track parts on its own website, but the gear list Lanterne can read has the bike's distance and no parts. Lanterne's reason to exist here is the reminder and the how-to, not the odometer.
- Reminders arrive through the guide, in the same voice as everything else, and only when something is actually due.

## Open questions

- **Intervals.** How many miles between chain checks, tire checks or a full service depends on the component, conditions and riding. These numbers have to come from a cited source and be presented as guidance, never as Lanterne's own claim. None are set yet.
- **Shops.** Full-service mode could name the rider's own shop. Local shops are already Lanterne's distribution path (ADR-068), so this could be a reason for shops to carry it. A shop's name could not be bought: [ADR-083](../03-adrs/adr-083-local_shops_listing_stewardship_and_partnerships.md) keeps recommendations apart from business deals. Not designed.
- **Strava API terms** for this use, as in [PROD-018](prod-018-ride-reflection.md).


---

## Source File: docs/05-product/prod-018-ride-reflection.md

# Ride reflection — tentative

**Status: tentative. An idea with a cost estimate, not a decision.** Raised by Derek on 2026-12-07. Nothing here is built.

## The idea

On a ride a rider already knows (familiar roads, familiar weather), a navigation app has little to add. A ride reflection gives a reason to open Lanterne anyway. It is a short spoken piece at the start of the ride, about 45 seconds. Then the app is quiet.

Derek: *"… I would like that, personally, if I were just a user of an app."*

The model is a short daily piece that connects the reader to something bigger than them, without reading their own life back to them. The practical details of the ride (weather, when the rider will get back, blue hour and lights) can come with it. They are not what makes it worth hearing.

## How it should read

- **The place is the best source.** The ground the rider is on is what no other app has: what the ridge used to be, who built the road, what migrates over it this week. It is close to the rider without reciting the rider back to them.
- **The rider's history only when it's news.** A ride from years ago works if the rider had forgotten it. If it comes up every time, it is a parlor trick. This can only be history the rider keeps in Lanterne, not Strava's (see Strava, below).
- **The connection is why it was chosen, not a line it owes the rider.** Tell the thing well and trust the rider to make the link. Never connect through something everyone has done ("you've looked at the sky too").
- **Once, at the start, then silence.** Commentary during the ride competes with the bike computer. Lanterne should not.

## Integrated, or run through the rider's own AI

The two paths:

1. **Bring your own AI.** Lanterne writes the prompt and contributes the ride context; the rider runs it in their own AI assistant. Some assistants can also read the rider's own Strava (see Strava, below). This costs Lanterne nothing in tokens.
2. **Lanterne owns it.** The app generates and speaks the reflection itself.

**Tentative recommendation: Lanterne owns the reflection, and the rider's own AI is an optional add-on for deeper personal material.**

- **Timing.** It has to arrive when the rider starts, with their gloves on. A scheduled task in another app doesn't know a ride is starting, and copying and pasting a prompt is friction at the worst possible moment.
- **Audio.** A spoken piece at the ride start belongs in the app that is open. Another app's text reply does not fit.
- **The inputs are already here.** Route, location, weather, lights and blue hour are Lanterne's own data. The rider's AI would have to be given them.
- **The cost is affordable** (below).
- **Where bringing your own AI still fits:** depth. A rider who keeps a personal record elsewhere may already have an AI that knows them. That layer can come from there, where it already lives, instead of Lanterne duplicating it.

## Cost estimate

**Estimated, not measured.** Model prices are Anthropic list API rates as of 2026-12-07: Sonnet 5.5 at $2 / $10 per million input / output tokens, Opus 5.5 at $4 / $20. The web search price is from memory (about $10 per 1,000 searches) and needs checking. The speech cost is a placeholder.

The reflection should be one call, not an agent. The server collects the inputs first, then makes a single call with a short fixed prompt plus one or two searches.

| Per ride | Sonnet 5.5 | Opus 5.5 |
|---|---|---|
| About 15,000 tokens in, 2,500 out | ~$0.06 | ~$0.11 |
| 2 web searches | ~$0.02 | ~$0.02 |
| About 45 seconds of speech | ~$0.01 | ~$0.01 |
| **Per ride** | **~$0.09** | **~$0.14** |
| **22 rides a month** | **~$2** | **~$3** |

Two ways to bring this down, neither tried:

- **Generate the date-based part ("on this day") once a day for everyone,** using batch pricing at half off. It is about half of each call.
- **Cache facts about places by road segment or region,** so a rider's usual loop is researched once, not on every ride.

If the first halved the model cost and the second removed every search, 22 rides would come to about $0.90 a month on Sonnet and about $1.40 on Opus.

## Open questions

- **Playful prompts.** Allowed only as far as [Anti-Features](prod-006-anti_features.md) allows: play, never competition, and nothing that pushes a rider to go faster. One idea that came up, taking in every climb in 30 minutes, is out for that reason: it is a race against the clock.
- **Beside the Almanac.** The [Almanac](../03-adrs/adr-079-cyclists_almanac.md) already tells checked stories about places. A reflection should draw on those before it writes anything new, and it should never state an unchecked fact as if it were checked.
- **Who pays.** By [ADR-086](../03-adrs/adr-086-value_added_services_at_cost_plus_40_percent.md), the rider who asks for it, at Lanterne's cost plus 40%: from the table above, about $0.13 a ride on Sonnet and $0.20 on Opus. Nothing in Lanterne charges by use yet. Whether a membership covers some is open there too.
- **Which model.** The writing quality matters more than the cost difference between Sonnet and Opus. Test both against real routes before choosing.
- **Strava.** Its [API policy](https://www.strava.com/legal/api_policy) (sections 3.5 and 5.3, read 2026-12-23) bars using Strava data in the working of an AI application. So a reflection Lanterne writes cannot use it, even with the rider's permission. A rider who pays for Strava may connect a supported assistant to their own Strava, for personal use, through [Strava's official connector](https://support.strava.com/en-us/articles/15401531-how-do-i-connect-strava-to-an-ai-assistant). It listed Claude and Gemini on 2026-12-23, not ChatGPT. That is the other path above, and Lanterne takes no part in it.


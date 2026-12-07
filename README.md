<div align="center">
  <h1>VitalOrbit</h1>
  <p><strong>Astronaut Health Command Dashboard — NASA Space Apps Challenge 2026</strong></p>
  <p><em>Colour-first health monitoring for the astronaut, who on a long mission is the first responder.</em></p>

  [![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen)](https://iamartya15.github.io/vitalorbit-space-apps-2026/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
</div>

<br />

| | |
|---|---|
| **Live website** | https://iamartya15.github.io/vitalorbit-space-apps-2026/ |
| **Repository** | https://github.com/iamartya15/vitalorbit-space-apps-2026 |
| **Team** | VitalOrbit India · NASA Space Apps Challenge 2026 (Universal Event) |
| **Challenge** | Create Health Monitoring Software for Astronauts on Space Missions |
| **Full demo video** | [Watch the 35-second walkthrough (MP4)](https://drive.google.com/file/d/1fCE_wrsnlEC1_oEmcX3pVmJlgo9ZCv4h/view) |
| **All README media** | [Screenshots, GIFs and video (Google Drive folder)](https://drive.google.com/drive/folders/1yAyH8jcJcqlCcN7ax-X-pbAXYlGDQ_Ys) |
| **Demo deck** | [PDF (7 slides)](deck/VitalOrbit-Demo-Deck.pdf) · [PPTX](deck/VitalOrbit-Demo-Deck.pptx) |

VitalOrbit is a colour-first health monitoring dashboard that lets an astronaut see their own health at a glance: green / amber / red status, 7-day trend charts, smart alerts with plain-language actions, a daily health timeline, and a rule-based health chatbot. It is built for the astronaut, not the doctor: on a long mission the astronaut *is* the first responder. **Every value is simulated and labelled as such** — SIMULATED, DERIVED or ESTIMATE — and the app says plainly that it is not a medical device, does not diagnose, and is not endorsed by NASA.

This README documents everything in the project, view by view and feature by feature, **including what does not work**, with fresh screenshots captured from a local run of this exact code on **7 December 2026** (the live GitHub Pages site was also checked the same day and returns HTTP 200).

**Status legend:** ✅ Working (verified) · ⚠️ Partial / with conditions · ❌ Not working / not available

---

## Table of contents

1. [Demo video and animated tours](#demo-video-and-animated-tours)
2. [Feature list A–Z](#feature-list-az)
3. [Screenshots — every view](#screenshots--every-view)
4. [What works (verified)](#what-works-verified-7-dec-2026)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [Views and navigation](#views-and-navigation)
7. [Simulation model and data provenance](#simulation-model-and-data-provenance)
8. [Risk model and thresholds](#risk-model-and-thresholds)
9. [Tech stack](#tech-stack)
10. [Run it locally](#run-it-locally)

---

## Demo video and animated tours

**Full walkthrough video (35 seconds, MP4):** Overview → Crew Health → Environment → Radiation & Mission → Risk & Alerts → Methodology → Solar Particle Event scenario → AI Assistant → light theme.

▶️ **[Watch / download the full walkthrough](https://drive.google.com/file/d/1fCE_wrsnlEC1_oEmcX3pVmJlgo9ZCv4h/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1fCE_wrsnlEC1_oEmcX3pVmJlgo9ZCv4h)

### Animated page tours (GIF)

| | |
|:---:|:---:|
| **Overview** | **Crew Health** |
| <img src="https://drive.google.com/uc?export=view&id=1RfJq4QWujety-lMNb8_PoS2BDv3ejYOs" alt="Overview animated tour" width="430" /> | <img src="https://drive.google.com/uc?export=view&id=12Qxr8s7cDaFTLTzr43QUAF8p5y-jAE2P" alt="Crew Health animated tour" width="430" /> |

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| Overview view | Mission status, crew health, alerts, cabin, radiation and risk summaries, computed from the same live state and rule functions as the detail views | ✅ |
| Crew Health view | Per-astronaut vitals, 7-day trends and the daily schedule; every other view follows the selected crew member | ✅ |
| Vitals panel | Heart rate, blood oxygen (SpO₂), sleep, stress/mood score, exercise minutes, radiation dose — each with current value, safe-range band and status; values update every 3 seconds (simulated feed) | ✅ |
| Per-crew radiation | Daily dose tracked per astronaut with an exposure factor (EVA work vs shielded modules), so the engineer who did the spacewalk carries a higher dose | ✅ |
| 7-day trend charts | Heart rate, SpO₂, sleep and radiation dose (Chart.js), with the safe range as a green band so drift is visible before it becomes an alert | ✅ |
| Radiation & Mission view | Dose trend chart, the two dose quantities (dose equivalent vs effective dose) kept apart and explained, and how the mission clock works | ✅ |
| Environment view | Environment context, gravity/comms notes, countermeasures tracked, dose rate and daily action level for the selected environment | ✅ |
| Cabin Environment panel | Simulated cabin CO₂, oxygen partial pressure, pressure, temperature and humidity, with a cabin status badge and guidance when out of range | ✅ |
| Environment switcher | Spacecraft / ISS / Moon / Mars; switching changes hazard context, radiation dose rates and tracked countermeasures (ISS and Mars click-verified; Moon and Spacecraft use the same code path) | ✅ |
| Scenario: Solar Particle Event | Radiation dose rate surges (×6) and shielded-module alerts fire — verified: alerts rose to 10 active, 9 critical | ✅ |
| Scenario: CO₂ Scrubber Drift | Crew SpO₂ falls, resting heart rate rises, cabin CO₂ climbs, scrubber alert fires — verified: "CO₂ scrubber drift: cabin air quality falling" RED alerts raised | ✅ |
| Scenario recovery state | Leaving the CO₂ scenario interpolates vitals and cabin air back to the exact pre-scenario baseline over about 30 seconds; implemented and labelled in the UI, but the full 30-second recovery was not timed end-to-end during capture | ⚠️ |
| Alert engine | Rule-based thresholds evaluated on every reading (e.g. resting HR above 100 bpm for consecutive readings → amber alert); alerts ordered red before amber, raised/cleared events logged once, critical alerts announced to screen readers | ✅ |
| Composite risk alerts | Short sleep (< 6 h) + high stress (> 7/10) + elevated resting HR (> 100 bpm) fires one "Compound Fatigue & Cardiovascular Strain" alert instead of three overlapping warnings | ✅ |
| Alert log | Raised/cleared alert events with mission timestamps | ✅ |
| Per-alert decision support | Every alert shows trigger condition, live evidence, a suggested informational action, a basis label and its limitation; display-only, never presented as a NASA flight procedure | ✅ |
| 5-Hazards risk view | NASA's five hazards of human spaceflight, each mapped to the vitals it affects, its current risk level for the selected astronaut (plus crew worst case), and the countermeasure tracked | ✅ |
| "Why this risk?" detail | Each hazard card opens an explanation with exact inputs, the rule in plain words, threshold state, evidence basis and countermeasure; the expanders render in the UI but were not opened during screenshot capture | ⚠️ |
| Daily health timeline | Exercise, meals, sleep window and check-ins across the day; overdue items flagged from the mission clock; items can be ticked off | ✅ |
| Exercise adherence | Session-based model: four planned sessions a day (150 planned minutes vs the 120 min/day target), per-crew completion fractions; minutes accrue only while a session is running | ✅ |
| Health chatbot | Rule-based assistant in a floating panel: explainable answers ("Why is Okafor flagged?"), live-state answers, a Q&A bank on ~18 topics with education notes, and a project layer explaining the whole dashboard. Never diagnoses or prescribes, and says so | ✅ |
| Theme toggle | Dark (default) and light "mission control" themes in the header, persisted in localStorage — both themes screenshot-verified | ✅ |
| Mission clock | One continuous mission clock (SOL 142 at capture) drives the timeline, exercise sessions and charts | ✅ |
| Methodology view | Why this matters, data and resources used, the basis/source/limitation of every number, and full source references | ✅ |
| Provenance tags | Every displayed value is tagged SIMULATED, DERIVED or ESTIMATE, with the meaning of each tag explained in the UI | ✅ |
| Offline static app | No build step, no server, no accounts, no tracking; Chart.js is vendored in `vendor/`, so the app runs fully offline | ✅ |
| Demo deck | 7-slide presentation in the repo as PDF and PPTX | ✅ |
| Real OSDR / sensor data | NASA's Open Science Data Repository and Life Sciences Portal hold real spaceflight data, but no dataset is integrated: the releasable human datasets do not map honestly onto these six vitals, so the app keeps its labelled simulation instead of fabricating a mapping | ❌ |
| Backend / accounts | There is no backend, login or cloud sync — by design for this demo | ❌ |
| Diagnosis / prescription | The chatbot and alerts never diagnose or prescribe; questions needing data the dashboard does not hold (blood pressure, medication, diagnosis) get an explicit "insufficient data" answer | ❌ |

**Counts: ✅ 25 · ⚠️ 2 · ❌ 3 (30 features)**

---

## Screenshots — every view

*Captured 7 Dec 2026 from a local run of this repository's code (identical to the live GitHub Pages deployment). Click any screenshot to open the full-resolution file.*

#### Overview
Mission at a glance: mission status, crew health, alerts, cabin, radiation, risk, environment switcher and scenario controls. ✅

<a href="https://drive.google.com/file/d/1CX-6hTwaMiHY8o5Efb0Fu5zLXeBg6Muu/view"><img src="https://drive.google.com/thumbnail?id=1CX-6hTwaMiHY8o5Efb0Fu5zLXeBg6Muu&sz=w1280" alt="VitalOrbit Overview" width="880" /></a>

#### Crew Health
Crew overview (4 fictional astronauts) and the selected astronaut's vitals: Okafor at HR 105 bpm, sleep 5.4 h, dose 0.38 mSv — OVERALL: ALERT. ✅

<a href="https://drive.google.com/file/d/15oy1NJkUCVelMUlDSUXxUhb1pzZqZ2Mn/view"><img src="https://drive.google.com/thumbnail?id=15oy1NJkUCVelMUlDSUXxUhb1pzZqZ2Mn&sz=w1280" alt="Crew Health view" width="880" /></a>

#### Environment
Environment context and the cabin environment channels with status badges. ✅

<a href="https://drive.google.com/file/d/1GVY4Vk8G9MDjF7VvoOFQvydZUHmEytGu/view"><img src="https://drive.google.com/thumbnail?id=1GVY4Vk8G9MDjF7VvoOFQvydZUHmEytGu&sz=w1280" alt="Environment view" width="880" /></a>

#### Environment — Mars (surface) selected
The environment switcher applied live: Mission Status and all dose rates follow the selected environment. ✅

<a href="https://drive.google.com/file/d/1ivgd6bMT3fGYRtENWFh5zfDbTj80Xb_a/view"><img src="https://drive.google.com/thumbnail?id=1ivgd6bMT3fGYRtENWFh5zfDbTj80Xb_a&sz=w1280" alt="Mars environment selected" width="880" /></a>

#### Radiation & Mission
Dose trend vs the environment action level, and the two dose quantities kept apart. ✅

<a href="https://drive.google.com/file/d/10Op698fNXUzMWXBn7g8P2BsRCjnqBZ6r/view"><img src="https://drive.google.com/thumbnail?id=10Op698fNXUzMWXBn7g8P2BsRCjnqBZ6r&sz=w1280" alt="Radiation and Mission view" width="880" /></a>

#### Risk & Alerts
Active alerts with triggers, basis, limitations and suggested actions, plus the alert log and the five hazards. ✅

<a href="https://drive.google.com/file/d/1Eo1eGz-1BCJdViUVwdMW7c6bR2eUsnMO/view"><img src="https://drive.google.com/thumbnail?id=1Eo1eGz-1BCJdViUVwdMW7c6bR2eUsnMO&sz=w1280" alt="Risk and Alerts view" width="880" /></a>

#### Methodology
The basis, source and limitation of every number on the dashboard, with full references. ✅

<a href="https://drive.google.com/file/d/1Ym5BxL3jm2aqGh94CHJdafmsXlOvpfvT/view"><img src="https://drive.google.com/thumbnail?id=1Ym5BxL3jm2aqGh94CHJdafmsXlOvpfvT&sz=w1280" alt="Methodology view" width="880" /></a>

#### Scenario — Solar Particle Event
One click on the scenario control: 10 active alerts (9 critical), including "Solar particle event: radiation surge". ✅

<a href="https://drive.google.com/file/d/15O--7GWloRsM0JRWIZ-IE4KBywf-FR9w/view"><img src="https://drive.google.com/thumbnail?id=15O--7GWloRsM0JRWIZ-IE4KBywf-FR9w&sz=w1280" alt="Solar Particle Event scenario" width="880" /></a>

#### Scenario — CO₂ Scrubber Drift (on Mars)
11 active alerts, with RED "CO₂ scrubber drift: cabin air quality falling" alerts for the crew. ✅

<a href="https://drive.google.com/file/d/1lG4E5DfBqpass5MheCF_H-L0M-i5_FeV/view"><img src="https://drive.google.com/thumbnail?id=1lG4E5DfBqpass5MheCF_H-L0M-i5_FeV&sz=w1280" alt="CO2 Scrubber Drift scenario" width="880" /></a>

#### AI Health Assistant
The floating chatbot panel, openable from any view, with its simulation-only safety line. ✅

<a href="https://drive.google.com/file/d/1R29WCreQ7MYvJkNVtytNtub-4b6tbe72/view"><img src="https://drive.google.com/thumbnail?id=1R29WCreQ7MYvJkNVtytNtub-4b6tbe72&sz=w1280" alt="AI Health Assistant panel" width="880" /></a>

#### Chatbot answering
Asked "How is Okafor doing?", the assistant replies from its rule/topic layers with an education note. ✅

<a href="https://drive.google.com/file/d/1RqYW6JvttBKBljpd2QJCeICNPQ59K2wL/view"><img src="https://drive.google.com/thumbnail?id=1RqYW6JvttBKBljpd2QJCeICNPQ59K2wL&sz=w1280" alt="Chatbot answering a question" width="880" /></a>

#### Overview — light theme
The header theme toggle switches the whole dashboard to the light "mission control" theme. ✅

<a href="https://drive.google.com/file/d/1nTEXiDzAlZpKrnkBhdXVfNdI0x7yNb5L/view"><img src="https://drive.google.com/thumbnail?id=1nTEXiDzAlZpKrnkBhdXVfNdI0x7yNb5L&sz=w1280" alt="Overview in light theme" width="880" /></a>

---

## What works (verified, 7 Dec 2026)

| # | Feature | Evidence |
|---|---------|----------|
| 1 | Live site loads | https://iamartya15.github.io/vitalorbit-space-apps-2026/ returned HTTP 200; the same code was run locally for screenshots |
| 2 | All six views render populated | Overview, Crew Health, Environment, Radiation & Mission, Risk & Alerts, Methodology screenshots above |
| 3 | Live simulation loop | Vitals and mission clock change between captures (updates every 3 s); Okafor HR 103–105 bpm across shots |
| 4 | Alert engine + composite alert | "Compound Fatigue & Cardiovascular Strain" RED alert for Okafor (sleep 5.4 h, stress ~7.2/10, HR > 100) visible in Risk & Alerts |
| 5 | Solar Particle Event scenario | Clicked live: alerts rose to 10 active (9 critical) with a radiation-surge alert |
| 6 | CO₂ Scrubber Drift scenario | Clicked live: 11 active alerts, RED cabin-air alerts for multiple crew |
| 7 | Environment switcher | Mars (surface) selected live; mission status, dose rates and context followed |
| 8 | Chatbot | Panel opened and a question was answered with an education note |
| 9 | Theme toggle | Light theme rendered and screenshotted |
| 10 | Timeline + exercise model | Full-page capture shows DONE / OVERDUE / UPCOMING timeline states and 45/120 min session-based adherence |

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | Real astronaut data (OSDR/NLSP) | ❌ | No real dataset is integrated, deliberately: no openly licensed per-vital time series maps honestly onto the six dashboard vitals. All data is labelled simulation. |
| 2 | Backend, accounts, cloud sync | ❌ | None exists. The app is a static page; the only persistence is the theme in localStorage. |
| 3 | Medical diagnosis | ❌ | By design. The chatbot refuses diagnosis/prescription questions and answers "insufficient data" for data the dashboard does not hold. |
| 4 | Time-to-career-limit estimate | ❌ | Deliberately not computed: the 600 mSv career reference is an *effective* dose while the simulated rates are *dose equivalent*; dividing them would be invalid without a validated conversion model. The app states this wherever the projection appears. |
| 5 | CO₂ recovery state | ⚠️ | Implemented and labelled (deterministic ~30 s interpolation back to baseline); not timed end-to-end during this capture session. |
| 6 | "Why this risk?" hazard detail | ⚠️ | Expanders render on every hazard card; they were not opened during screenshot capture. |
| 7 | Two bundled NASA images unused | ⚠️ | `assets/` holds three NASA images; only the Earth-at-night ISS photograph is displayed. The other two remain from an earlier design. |

---

## Views and navigation

Single page, six views switched from the sidebar (a horizontal nav strip on mobile), plus the floating AI Assistant available from every view:

| View | Contents | Status |
|------|----------|--------|
| Overview | Mission summaries, environment + scenario controls, quick navigation | ✅ |
| Crew Health | Crew overview, vitals detail, 7-day trend charts, daily timeline, exercise adherence | ✅ |
| Environment | Environment context + cabin environment | ✅ |
| Radiation & Mission | Radiation trend, dose quantities explained, mission clock | ✅ |
| Risk & Alerts | Active alerts, alert log, five hazards | ✅ |
| Methodology | Why this matters, sources, parameter basis, references | ✅ |

## Simulation model and data provenance

No value in VitalOrbit is a real measurement. Every displayed value carries a provenance tag in the UI:

- **SIMULATED** — a generated demo reading (vitals, cabin channels).
- **DERIVED** — computed from simulated inputs by a stated rule (today's radiation dose = environment dose rate × fraction of day elapsed × the astronaut's exposure factor; exercise minutes from the session model; hazard risk from the hazard rules).
- **ESTIMATE** — an arithmetic extrapolation of a simulated rate (the dose projection: rate × time to the daily action level). It is shown with its method and is not a forecast.

How the simulated values are generated:

- **Seeded history (deterministic):** each fictional crew member has a fixed 7-day history per vital, written into `data.js`. The radiation history is stored canonically (unit days of ISS-rate exposure) and re-derived per environment, so environment switches are exact and reversible: ISS → Mars → ISS returns the exact original history.
- **Deterministic models:** exercise minutes are a pure function of mission time and the four-session schedule with per-crew adherence fractions; radiation dose is a pure function of environment, scenario multiplier, day fraction and exposure factor; scenario recovery interpolates linearly back to the exact pre-scenario snapshot over 10 ticks.
- **Variable parts (bounded random walks):** heart rate, SpO₂, stress and the cabin channels take small clamped random steps each 3-second tick around per-crew baselines. They make the display live without changing any rule outcome qualitatively.
- **Scenario reproducibility:** a Solar Particle Event always multiplies the dose rate by 6; a CO₂ drift always pushes cabin CO₂ up by a fixed step per tick; leaving CO₂ always restores the exact snapshot.

## Risk model and thresholds

Thresholds and reference ranges are grounded in NASA Human Research Program material:

| Vital | Safe range used | Basis |
|---|---|---|
| Resting heart rate | 60–100 bpm | Published reference range: standard clinical resting range; HRP cardiovascular risk context |
| Blood oxygen (SpO₂) | 95–100% | Published reference range: standard healthy saturation range |
| Sleep | 7–9 h target | Published reference range / NASA operational practice |
| Exercise | 120 min/day target | NASA operational practice (ISS crew exercise ~2 h/day) |
| Radiation | Environment dose rates with a daily action level at 90% of a nominal day | Simulation assumption, labelled as such in Methodology |

The full per-parameter basis, sources and limitations are listed in the app's Methodology view.

## Tech stack

- **Plain HTML, CSS and JavaScript** — no framework, no build step.
- `index.html` — six-view dashboard layout: sidebar navigation + views (no NASA logos, branding, flags or mission identifiers).
- `styles.css` — dark (default) and light "mission control" themes with a header toggle, persisted in localStorage; colour-first status.
- `app.js` — live simulation loop, scenario simulator, charts, timeline, chatbot UI.
- `data.js` — crew profiles, 7-day seeded histories, hazard model, reference ranges, environment profiles, alert rules, chatbot Q&A + live-state answers.
- `assets/` — one NASA photograph used in the UI (Earth at night from the ISS, NASA Image and Video Library), bundled locally for offline use and credited in the Methodology view.
- `vendor/` — Chart.js 4.4.1 (MIT, vendored so the app works fully offline).

## Run it locally

```bash
git clone https://github.com/iamartya15/vitalorbit-space-apps-2026.git
cd vitalorbit-space-apps-2026
# No build step, no server, no install. Either open index.html in a browser, or:
python3 -m http.server
# then open http://localhost:8000
```

Everything, including Chart.js, runs locally and offline.

---

## Author

**Amartya Kushwaha** — B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow. Team VitalOrbit India, NASA Space Apps Challenge 2026.
GitHub: [@iamartya15](https://github.com/iamartya15) · Live project: [iamartya15.github.io/vitalorbit-space-apps-2026](https://iamartya15.github.io/vitalorbit-space-apps-2026/)

## License

MIT — see [LICENSE](LICENSE).

---

*Screenshots, GIFs and the walkthrough video in this README were captured on 7 December 2026 from a local run of this repository's code (the live GitHub Pages site serves the same code and was checked the same day) and are hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/1yAyH8jcJcqlCcN7ax-X-pbAXYlGDQ_Ys) because this repository's upload path does not accept image binaries. Feature status was verified by running the app; anything not verified is marked ⚠️ or ❌ above instead of being claimed as working. VitalOrbit is a monitoring and awareness tool, not a medical device and not a diagnosis. NASA does not endorse this project.*

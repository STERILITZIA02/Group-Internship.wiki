# Sprint Plan

## Features we committed to

**Topic 9 · Landscape and Garden Planning** was selected on 19 November 2026. The garden pitch asks whether a household can choose where to plant a tree while it can still move the stake. Maya wants shade over dinner and sun on the strawberries. Peter, in a different garden, wants to see where his hose catches on the way back to the tap.

| Pitch feature | What the household should be able to do | How we can check it |
| --- | --- | --- |
| Plan the yard | Set scale and north. Place and drag plants and garden features on a 3D plan. Edit the same yard on a phone or tablet, save it and open it again. | Move the tree beside the table by touch. Reopen the plan and find the tree, table, bed, tap and gate where they were saved. |
| Preview growth and shade | See the difference between a newly planted tree and its mature canopy. Choose a date and local time to see where its shadow falls. | At 6 pm on the same Auckland summer day, move only the tree. Compare the shade on the seats and strawberries from the same viewpoint. |
| Choose plants | Read a plant profile, see which site conditions explain a match, and check relevant New Zealand plant safety and biosecurity information. | Try a sunny spot and a shaded one. Show which profile detail affected the result, its source, and any information still unknown. |
| Compare planting spots | Compare access, clearances and the hose route alongside planting cost and ongoing upkeep. | Keep both layouts. Measure the narrow point on the bin route and trace the hose from tap to bed to tree. Show the price and care assumptions behind each option. |
| Care over time | Reopen the chosen planting spot. Plan around planting dates and weather, set tasks and reminders, and review past changes. | Give the saved tree a “Check soil moisture” task. Reopen it, find the reminder, record the check and see the earlier planting decision. |
| Optional AI planning help | Ask for help explaining a planting decision when wanted. The household can do the full comparison and choose a spot itself. | With help enabled, ask why one spot fits and compare the answer with the recorded plant and yard facts. Repeat the planning flow with help off. |

The scope comes from the Topic 9 slides *Who gets the shade? Who waters?*, *The planting test*, *A garden plan the household can revisit* and *Why luxluane for garden planning?*. We also promised to walk the bin and watering routes with the people who use them. The existing garden renders give us a yard to start from. [Yard and two planting options](https://github.com/STERILITZIA02/Demo-3d/tree/62540529c33b2dfdbfb42ef3d176b60e4b1fe0fb/prototypes/pitch-778)

## Proposed weekly plan

Junan Yu is PM. The team will select issues, agree dates and assign implementation owners at weekly planning. Each row below describes a proposed review, with room to move work after the field test. [Sprint board](https://github.com/users/STERILITZIA02/projects/2) · [Weekly work statements](Weekly-Work-Statements)

| Sprint | Work to bring to review |
| --- | --- |
| 01 · Scope | Review the pitched features against the two garden stories. Put the yard, table-side option and fence-side option next to the acceptance checks. |
| 02 · First editable yard | Try the garden scene on a real phone and tablet. Drag one tree, save, reload and check its position. Use the result to choose the editor stack. |
| 03 · Two layouts | Set scale and north, place fixed features, then save A and B from one yard. Switching layouts keeps the same camera and moves only the intended objects. |
| 04 · Growth and shade | Show planting size and mature spread. Check the direction of the summer evening shadow against the pitch model. Try a winter afternoon too. |
| 05 · Route comparison | Trace the hose and measure bin clearance in both layouts. Walk the routes with the people who use them. Record which observation changed their preferred spot, how long the choice took and where they needed help. |
| 06 · Plant choice | Review a small set of profiles with a gardener. Demo one explained match, one poor fit and one missing fact. Link each relevant NZ advisory to its source. |
| 07 · Cost and upkeep | Compare plant and material estimates, recurring care and the household's own time for A and B. Save the preferred spot and the reason for choosing it. |
| 08 · Care on the next visit | Add planting dates, forecast context, tasks, reminders and a change history. Follow one saved tree through a return visit and complete its care task. |
| 09 · Planning help and retest | Try opt-in AI help against the same plant records. Repeat the unassisted flow on touch devices and address the problems seen on site. |
| 10 · Handover | Have another person reopen the chosen plan, explain the trade-off and find the next task. Hand over the runnable project, sample yard and field-test findings. |

**First measurement check.** In the existing level-yard model, the drawn hose runs **5.20 m** to the table-side tree and **7.82 m** to the fence-side tree, both via the bed. At the fence the opening is **630 mm** for a **540 mm** bin, leaving **90 mm** across its width. Use those figures to check the editor's units and route measurements. The site walk answers whether a person can comfortably turn and push the bin there. [Garden geometry and route points](https://github.com/STERILITZIA02/Demo-3d/blob/62540529c33b2dfdbfb42ef3d176b60e4b1fe0fb/prototypes/scenes/pitch_models.py)

## Technology shortlist

Start with one touch-friendly web app. Keep metres, north, plant IDs and routes in a shared plan model so the drawing, measurements and saved plans all read the same values. The choices below are candidates for trials.

| Need | Candidate and first check |
| --- | --- |
| Browser editor | Try Vue, TypeScript and Vite for the interface, with Three.js for the yard. Drag a tree along the ground and orbit the camera with a separate gesture. Judge both on a real phone and tablet before adopting the stack. [Vue quick start](https://vuejs.org/guide/quick-start.html) · [Three.js drag controls](https://threejs.org/docs/pages/DragControls.html) |
| Sun and shadows | Use SunCalc for the sun position and a Three.js directional light for the shadow. Compare the result with the existing Astral/Mitsuba scene at **15 January 2027, 18:00 NZDT**. Check north, units and time zone before judging the picture. [SunCalc](https://github.com/mourner/suncalc) · [Directional light](https://threejs.org/docs/pages/DirectionalLight.html) · [Demo reference](https://github.com/STERILITZIA02/Demo-3d/blob/62540529c33b2dfdbfb42ef3d176b60e4b1fe0fb/README.md) |
| Save and reopen | Try Dexie over IndexedDB for layouts, plant IDs, tasks and history on one device. For the first cross-device handover, try exporting a plan and importing it on the other device. Decide whether shared online storage is needed after that trial. [Dexie guide](https://dexie.org/docs/Tutorial/Getting-started) |
| Plant profiles and NZ checks | Start with a few manually sourced Auckland profiles. Record the botanical name, light, mature spread and source where available. Check human toxicity and pest-plant listings separately. An unlisted plant stays “unknown” for that check. [Auckland Botanic Gardens](https://www.aucklandbotanicgardens.co.nz/plants-for-auckland) · [National Poisons Centre](https://poisons.co.nz/articles-and-info/common-poisons-around-the-garden/view/top-10-poisonous-plants-of-new-zealand/) · [MPI National Pest Plant Accord](https://www.mpi.govt.nz/biosecurity/how-to-find-report-and-prevent-pests-and-diseases/partnerships-programmes-and-accords/national-pest-plant-accord-for-preventing-the-sale-of-invasive-weeds-in-nz) |
| Weather and care | Try Open-Meteo's daily precipitation forecast for the garden location and local date. Show when it was fetched and let the household keep or move a task if the forecast is unavailable. Check attribution and non-commercial API terms for the course demo. [Forecast API](https://open-meteo.com/en/docs) · [Terms](https://open-meteo.com/en/terms) |
| Verification | Use Vitest for route length, clearance and plant-match rules. Use Playwright for the save–reload–compare flow and check the drag gesture on real hardware. [Vitest](https://vitest.dev/guide/) · [Playwright device emulation](https://playwright.dev/docs/emulation) |

At the first review, choose the editor from the touch trial and agree how a second person will reopen a saved plan. The AI provider and hosting can wait until the team knows what those features need.

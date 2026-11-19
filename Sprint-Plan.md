# Sprint Plan

## Features we committed to

| Feature | Acceptance check |
| --- | --- |
| Scaled 3D yard editor | Set north and scale. Place plants and fixtures on a phone or tablet. Drag a tree, save the yard and reopen it with every object in place. |
| Growth and shade | Switch between planting size and mature canopy. At the same Auckland date, local time and viewpoint, move the tree and compare the shadow on the dinner table and strawberry bed. |
| Plant selection | Compare a sunny site with a shaded one. Show which plant traits explain the match and link the relevant NZ safety and biosecurity records. Leave unverified traits unknown. |
| Planting-site comparison | Compare two layouts for bin clearance, hose length, planting cost and upkeep. Show the assumptions behind the estimates. |
| Ongoing care | Open a saved tree, check its planting date and forecast, set a reminder, complete a soil-moisture check and find the entry in its history. |
| Optional AI help | Ask why a plant fits a spot and check the answer against the saved yard and plant profile. Complete the same comparison with help off. |

## Proposed weekly plan

| Sprint | Review |
| --- | --- |
| 01 · Scope | Match the two [household stories](https://github.com/STERILITZIA02/Group-Internship/wiki/Project-Description#two-households) to the table-side and fence-side planting options. |
| 02 · First editable yard | Try moving, saving and reopening one tree on a phone and tablet. Choose the editor stack from that trial. |
| 03 · Two layouts | Save both options from one measured yard. Switch between them with the camera and fixed features in place. |
| 04 · Growth and shade | Compare the summer evening shadow with the reference render, then try a winter afternoon. |
| 05 · Site walk | Walk the bin and hose routes with the people who use them. Record their choice, what influenced it, time to agreement and any help needed. |
| 06 · Plant choice | Review a small set of plant profiles with a gardener. Try a good match, a poor fit and a plant with a missing trait. |
| 07 · Cost and upkeep | Compare material costs and care time for both sites. Save the preferred spot and the household’s reason. |
| 08 · Return visit | Reopen the tree and follow its care task from planting date through reminder to completion. |
| 09 · Planning help | Try AI explanations against the plant records. Retest the unaided workflow and address problems from the site walk. |
| 10 · Handover | Ask another person to reopen the yard, explain the choice and find the next task. Deliver the app, sample yard and field findings. |

### Reference measurements

| Garden model | Measurement |
| --- | --- |
| Hose from tap via bed to tree | Table site **5.20 m** · fence site **7.82 m** |
| Bin route at the fence | **630 mm** opening for a **540 mm** bin · **90 mm** spare width |

[Garden geometry and route points](https://github.com/STERILITZIA02/Demo-3d/blob/62540529c33b2dfdbfb42ef3d176b60e4b1fe0fb/prototypes/scenes/pitch_models.py)

## Technology shortlist

The editor, measurements and saved layouts share one model of the yard in metres, with a north direction, plant IDs and route points.

| Need | Candidate and first check |
| --- | --- |
| Browser editor | Vue, TypeScript and Vite for the interface. Test Three.js ground-plane dragging and camera rotation as separate touch gestures. [Vue quick start](https://vuejs.org/guide/quick-start.html) · [Three.js drag controls](https://threejs.org/docs/pages/DragControls.html) |
| Sun and shadows | Feed SunCalc’s solar position to a Three.js directional light. Compare north and shadow direction with the Astral/Mitsuba render for 15 January 2027 at 18:00 NZDT. [SunCalc](https://github.com/mourner/suncalc) · [Directional light](https://threejs.org/docs/pages/DirectionalLight.html) · [Demo reference](https://github.com/STERILITZIA02/Demo-3d/blob/62540529c33b2dfdbfb42ef3d176b60e4b1fe0fb/README.md) |
| Save and reopen | Store layouts, plant IDs and tasks in IndexedDB with Dexie. Export a plan from a phone and import it on a tablet to check the handover. [Dexie guide](https://dexie.org/docs/Tutorial/Getting-started) |
| Plant profiles and NZ checks | Source botanical names, light needs and mature spread from Auckland profiles. Record human toxicity and pest-plant status separately, with a source for each finding. [Auckland Botanic Gardens](https://www.aucklandbotanicgardens.co.nz/plants-for-auckland) · [National Poisons Centre](https://poisons.co.nz/articles-and-info/common-poisons-around-the-garden/view/top-10-poisonous-plants-of-new-zealand/) · [MPI National Pest Plant Accord](https://www.mpi.govt.nz/biosecurity/how-to-find-report-and-prevent-pests-and-diseases/partnerships-programmes-and-accords/national-pest-plant-accord-for-preventing-the-sale-of-invasive-weeds-in-nz) |
| Weather and care | Use Open-Meteo’s daily precipitation forecast with the garden’s local date. Show the forecast time and let the household reschedule a task. [Forecast API](https://open-meteo.com/en/docs) · [Terms](https://open-meteo.com/en/terms) |
| Verification | Use Vitest for route length, clearance and plant matches. Exercise save and reload in Playwright and test touch gestures on a phone and tablet. [Vitest](https://vitest.dev/guide/) · [Playwright device emulation](https://playwright.dev/docs/emulation) |

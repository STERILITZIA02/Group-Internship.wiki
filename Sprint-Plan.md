# Sprint Plan

## Features we committed to

| Feature | Acceptance check |
| --- | --- |
| Scaled 3D yard editor | Set north and scale. Place plants and fixtures on a phone or tablet. Drag a tree, save the yard and reopen it with every object in place. |
| Growth and shade | Switch between planting size and mature canopy. At the same Auckland date, local time and viewpoint, move the tree and compare the shadow on the dinner table and strawberry bed. |
| Terrain editing | Grade a slope and level a bed. Save and reopen the yard on a second device. Spot heights match the edit and plants still meet the ground. |
| Environmental overlays | Switch between sunlight, water sources, estimated soil moisture and wind speed on the same yard. Inspect a value to see its source and units, or select a water source to see its location. |
| Heavy-rain risk assessment | Open a yard with a hollow and compare it with a version graded to drain downhill. Keep the rain scenario and camera fixed. Identify where water could collect in each layout and save the preferred grading plan with a reason. |
| Plant selection | Compare a sunny site with a shaded one. Show which plant traits explain the match and link the relevant NZ safety and biosecurity records. Leave unverified traits unknown. |
| Planting-site comparison | Compare two layouts for bin clearance, hose length, planting cost and upkeep. Show the assumptions behind the estimates. |
| Ongoing care | Open a saved tree, check its planting date and forecast, set a reminder, complete a soil-moisture check and find the entry in its history. |
| Optional AI help | Ask why a plant fits a spot and check the answer against the saved yard and plant profile. Complete the same comparison with help off. |

## Sprint schedule

[Sprint meeting notes](https://github.com/STERILITZIA02/Group-Internship/wiki/Meeting-Log#sprint-meetings)

Each member can add a backlog item beside their name or link an existing issue. Use another row for a second item.

### Sprint 1 · Product design and project architecture (weeks 1–2)

Design the journey from opening a sample yard to choosing a tree position and scheduling its first care task. Sketch the editor and property panel for desktop, tablet and phone. In a clickable prototype, show how someone selects a tree, moves it, enters a precise position and compares two sites without losing the view.

Map the boundaries between the editor, 3D view, scene model and backend. Choose the stack and sketch how a signed-in user or agent reads and saves a deck. Use one sample tree to agree on units, north, IDs and the save format.

Sketch the controls for grading a bed and switching layers. Use two terrain profiles to show what a designer would compare after heavy rain.

**Acceptance.** A teammate walks through both tree positions in the prototype and explains their choice. Another teammate uses the architecture sketch and a sample deck to trace the edit from the screen to storage. Record the decisions and any open questions in the Sprint 2 backlog.

| Backlog items | Priority | Who | Status | Additional detail |
| --- | --- | --- | --- | --- |
| | | Junan Yu | | |
| | | Yingnan Li | | |
| | | Yi Zong | | |
| | | Shunxinzhu Li | | |
| | | Lingyu Meng | | |

### Sprint 2 · User-testable MVP (weeks 3–4)

Build the editor from the reviewed prototype and deploy the app and backend with the selected hosted database. Users can register, sign in, create and name a workspace, and reopen it from their workspace list. From a sample yard, they can inspect a plant, compare shade and access at two sites, save their choice and reason, and add the first care task.

**Acceptance.** A first-time user completes that workflow on a phone or tablet and explains what influenced the choice. After signing out, they can sign in on a second device, reopen the workspace, edit it and save again. A second account can access only its own workspaces. An authorised MCP client edits the sample tree through the same service and reads back the saved change.

| Backlog items | Priority | Who | Status | Additional detail |
| --- | --- | --- | --- | --- |
| | | Junan Yu | | |
| | | Yingnan Li | | |
| | | Yi Zong | | |
| | | Shunxinzhu Li | | |
| | | Lingyu Meng | | |

### Sprint 3 · Feature expansion and feedback (weeks 5–6)

Deliver the remaining planting and care tools. Run the terrain, overlay and heavy-rain checks above on one saved yard. Ask the tester which grading plan they would choose and what influenced their choice. Fix and retest straightforward problems this sprint. Take feedback that needs research, algorithm validation or a change to the interaction design into Sprint 4.

**Acceptance.** Users complete several connected tasks, save and reopen their work with consistent results. A tester or teammate verifies each quick fix. Each challenge carried into Sprint 4 has a use case, evidence and a way to judge improvement.

| Backlog items | Priority | Who | Status | Additional detail |
| --- | --- | --- | --- | --- |
| | | Junan Yu | | |
| | | Yingnan Li | | |
| | | Yi Zong | | |
| | | Shunxinzhu Li | | |
| | | Lingyu Meng | | |

### Sprint 4 · Distinctive capability and technical challenges (weeks 7–8)

Select a distinctive capability that helps users make a better garden decision or removes a difficult step. Use the feedback collected in Sprint 3 to choose the direction. Prototype the most uncertain part before integrating it into the workspace. Evaluate algorithms, machine learning or AI where the task calls for inference, prediction or optimisation.

**Acceptance.** A user tries the capability in their own plan and explains which decision changed or which step became easier. Revisit the original challenge scenarios and record the results against their acceptance checks.

| Backlog items | Priority | Who | Status | Additional detail |
| --- | --- | --- | --- | --- |
| | | Junan Yu | | |
| | | Yingnan Li | | |
| | | Yi Zong | | |
| | | Shunxinzhu Li | | |
| | | Lingyu Meng | | |

### Sprint 5 · Polish, release and handover (weeks 9–10)

Refine the frontend layout, touch interactions and feedback states through usability testing. Debug the full workflow, fix functional defects and performance bottlenecks, and run regression checks. Tag the final release and prepare the sample yard, run instructions, verification record and presentation materials.

**Acceptance.** On the target phone and tablet, complete registration, editing, comparison, saving, cross-device reopening and plant care on the release version. Retest the recorded defects and performance issues. A teammate unfamiliar with the module starts the tagged release from the README and demonstrates it independently.

| Backlog items | Priority | Who | Status | Additional detail |
| --- | --- | --- | --- | --- |
| | | Junan Yu | | |
| | | Yingnan Li | | |
| | | Yi Zong | | |
| | | Shunxinzhu Li | | |
| | | Lingyu Meng | | |

## Technology shortlist

The editor, measurements and saved layouts share one model of the yard in metres, with a north direction, plant IDs and route points.

| Need | Candidate and first check |
| --- | --- |
| Browser editor | Vue, TypeScript and Vite for the interface. Test Three.js ground-plane dragging and camera rotation as separate touch gestures. [Vue quick start](https://vuejs.org/guide/quick-start.html) · [Three.js drag controls](https://threejs.org/docs/pages/DragControls.html) |
| Sun and shadows | Calculate the sun position from the selected location and local date and time. Check that the rendered shadow follows the yard’s north orientation. [SunCalc](https://github.com/mourner/suncalc) · [Directional light](https://threejs.org/docs/pages/DirectionalLight.html) |
| Workspace storage | Trial a managed database with the backend chosen in Sprint 1. Verify account ownership and cross-device save and load against the deployed MVP. |
| Plant profiles and NZ checks | Source botanical names, light needs and mature spread from Auckland profiles. Record human toxicity and pest-plant status separately, with a source for each finding. [Auckland Botanic Gardens](https://www.aucklandbotanicgardens.co.nz/plants-for-auckland) · [National Poisons Centre](https://poisons.co.nz/articles-and-info/common-poisons-around-the-garden/view/top-10-poisonous-plants-of-new-zealand/) · [MPI National Pest Plant Accord](https://www.mpi.govt.nz/biosecurity/how-to-find-report-and-prevent-pests-and-diseases/partnerships-programmes-and-accords/national-pest-plant-accord-for-preventing-the-sale-of-invasive-weeds-in-nz) |
| Weather and care | Use Open-Meteo’s daily precipitation forecast with the garden’s local date. Show the forecast time and let the household reschedule a task. [Forecast API](https://open-meteo.com/en/docs) · [Terms](https://open-meteo.com/en/terms) |
| Verification | Use Vitest for route length, clearance and plant matches. Exercise save and reload in Playwright and test touch gestures on a phone and tablet. [Vitest](https://vitest.dev/guide/) · [Playwright device emulation](https://playwright.dev/docs/emulation) |

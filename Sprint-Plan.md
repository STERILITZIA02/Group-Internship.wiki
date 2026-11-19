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

## Sprint schedule

### Sprint 1 · Foundations and conventions (weeks 1–2)

Build a runnable garden scene. Agree on coordinates, units, north, plant IDs and the save format. Choose the language, stack, database and tools. Define the create, save and load interfaces. Implement sign-in, sign-out and account-based loading in the development environment. Establish editor and property-panel templates, shared components, branching, PR review, version tags and release steps.

**Acceptance.** A teammate follows the README from a clean checkout, signs in, moves and saves a tree, then signs in again. Its ID and position are preserved. A change submitted through the agreed PR workflow builds and passes the automated checks.

### Sprint 2 · User-testable MVP (weeks 3–4)

Deploy the app and backend with a hosted database on AWS or another provider chosen by the team. Users can register, sign in, create and name a workspace, and reopen it from their workspace list. From a sample yard, they can inspect a plant, compare shade and access at two sites, save their choice and reason, and add the first care task.

**Acceptance.** A first-time user completes that workflow on a phone or tablet and explains what influenced the choice. On a second device, the same account can reopen the workspace, edit it and save again. A second account can access only its own workspaces.

### Sprint 3 · Feature expansion and feedback (weeks 5–6)

Deliver the remaining commitments with clear implementation paths and the supporting interactions that let people complete related tasks in one workspace. Invite users to try each increment. Record their intended outcome and where they got stuck. Fix and retest straightforward problems during the sprint. Route feedback that needs research, algorithm validation or substantial interaction changes to Sprint 4.

**Acceptance.** Users complete several connected tasks, save and reopen their work with consistent results. A tester or teammate verifies each quick fix. Each challenge carried into Sprint 4 has a use case, evidence and a way to judge improvement.

### Sprint 4 · Distinctive capability and technical challenges (weeks 7–8)

Select a distinctive capability that helps users make a better garden decision or removes a difficult step. Use the feedback collected in Sprint 3 to choose the direction. Prototype the most uncertain part before integrating it into the workspace. Evaluate algorithms, machine learning or AI where the task calls for inference, prediction or optimisation.

**Acceptance.** A user tries the capability in their own plan and explains which decision changed or which step became easier. Revisit the original challenge scenarios and record the results against their acceptance checks.

### Sprint 5 · Polish, release and handover (weeks 9–10)

Refine the frontend layout, touch interactions and feedback states through usability testing. Debug the full workflow, fix functional defects and performance bottlenecks, and run regression checks. Tag the final release and prepare the sample yard, run instructions, verification record and presentation materials.

**Acceptance.** On the target phone and tablet, complete registration, editing, comparison, saving, cross-device reopening and plant care on the release version. Retest the recorded defects and performance issues. A teammate unfamiliar with the module starts the tagged release from the README and demonstrates it independently.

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

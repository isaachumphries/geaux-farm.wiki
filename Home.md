Geaux Farm is a Flutter gardening app for home growers in the Gulf South. It recommends plants from local climate data, schedules care around the user's free time, and lets people share grow guides.

- **Where we are:** [Progress](Progress), a snapshot of each gate, epic, and open risk.
- **How to contribute:** [AGENTS.md](https://github.com/isaachumphries/geaux-farm/blob/main/AGENTS.md) in the repo (branches, PRs, reviews, frozen contracts).
- **Work queue:** the [geaux-farm kanban](https://github.com/users/isaachumphries/projects/2) board.
- **Design:** the [team Figma](https://www.figma.com/design/wy6Rmfb70vvrmECIJDVmlH/design_1?node-id=0-1&p=f&t=b5VpQUqDwtGvkiYD-0).

## Planning set

These pages are the planning set and the spec for behavior and copy. Issues and AGENTS.md cite them as `plan/NN-name.md`; each one is the wiki page with the same name.

| Doc | What it covers |
|---|---|
| [00 Master plan](00-master-plan) | Vision, feedback on the original outline, feature tiers, core journeys, doc index |
| [01 Layout plan](01-layout-plan) | Screen inventory, frame codes, design tokens (Figma brief) |
| [02 Onboarding](02-onboarding) | Onboarding steps, exact copy, controls, validation, persistence |
| [03 Plant catalog](03-plant-catalog) | `plants.json` schema, where the data comes from, plant data APIs we evaluated, the 60-plant seed list |
| [04 Recommendations](04-recommendations) | Climate profile, scoring, in-season rule, sorting, worked example |
| [05 Garden and care](05-garden-and-care) | My Garden, Grow this, watering model, tasks, notifications |
| [06 Weather](06-weather) | Open-Meteo forecast, caching, weather UI, garden alerts |
| [07 Community](07-community) | Guides, feed ranking, auth, Supabase schema and RLS |
| [08 Local tab](08-local-tab) | Farmers markets and the local board (stretch) |
| [09 Architecture](09-architecture) | Packages, providers, Drift schema, Dart contracts, routes, Supabase |
| [10 Team and timeline](10-team-and-timeline) | SME areas, gates, contract freeze, demo script |

## Editing these pages

- Copy and behavior on these pages are the spec. Change them on purpose, not in passing.
- Frozen contracts (the `plants.json` schema, Dart contracts, `0001_init.sql`, the route table, and design tokens) still change only together with the code PR that implements the change, and the owning SME reviews it (AGENTS.md § 4). Link that PR in the wiki edit message.

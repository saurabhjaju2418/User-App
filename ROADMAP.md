# Roadmap - User-App

**Status: Building (legacy Angular app, modernised deps, thin docs)** - local
2026-12-20.

## In plain English
A simple user directory: see a list of users, tap one, see their details
(name, email, address, birthday, gender). Small on purpose - it is a clean
Angular practice/portfolio app, not a product with real user data.

## Where it is today (honest, from the local clone)
- Angular 22.1 dependencies, TypeScript ~6, RxJS 7.8, Vitest, pnpm 10
  (`package.json`). Scripts: `ng serve`, `ng build`, `ng test --watch=false`.
- Routes: `''` -> lazy HomeComponent, `details/:id` -> lazy DetailsComponent,
  `**` -> redirect home (`src/routes.ts`).
- User model: `id, name, email, address, birthday, gender` (`src/app/user.model.ts`).
- Data source: static `assets/data.json` (`src/apiUrls.ts` exports
  `home = "assets/data.json"`). No backend, no auth.
- README is only setup + `ng serve` - it does not explain what the app does.
- Leftover legacy files: `tslint.json`, Karma config, Protractor e2e folder.
  Verify what still runs before claiming tests pass; do not claim CI green
  without evidence.

## Phase 1 - Prototype scaffold (this folder)
- [x] `phase1/index.html`: working dummy demo, no backend, no network.
  Seeded fictional users, search, select a user to see details (mirrors
  home -> details/:id), add a user with validation that explains the fix.
- [ ] Saurabh tries the demo; confirm list + details is the right core flow.
- [ ] Rewrite README: what it is, screenshot, run/test commands that were
  actually verified, honest status label.
- Acceptance: a visitor understands the app in 1 minute; no real personal data
  anywhere (seed data is fictional).

## Phase 2 - Make the Angular app solid
- [ ] Remove/replace dead legacy tooling (tslint, Karma, Protractor) or document
  why each file stays; Vitest unit tests for home + details; CI green.
- [ ] Loading / empty / error states for the data.json fetch; details page
  handles an unknown id gracefully (today `**` just redirects home).
- [ ] Full i18n string coverage (picker, English default) + Day/System/Dark.
- [ ] Accessibility pass: labels, focus order, selected state not colour alone.

## Phase 3 - Optional real backend (only if Saurabh wants it)
- [ ] Decide: stay static-demo, or add a small API (CRUD + validation) behind
  the same UI. No auth with real credentials in a portfolio demo.
- [ ] If API: OpenAPI contract, seeded fictional data, free-tier hosting only.

## Phase 4 - Ship v1.0
- [ ] One-command run verified from a clean clone; demo link (zero-spend,
  e.g. Cloudflare Pages / GitHub Pages) only after approval to publish.
- [ ] Tag v1.0; portfolio card with shipped features only.

## Standing rules that apply to every phase
- **Plain English first** in README/docs; technical detail second.
- **No language barrier:** mother-tongue picker, English default, never auto-switch
  from device locale. Phase 1 demo ships English/Hindi/Arabic (RTL) for the shell;
  full string coverage is a Phase 2 task, tracked openly.
- **Themes:** Day (current, preserved) / System / Dark.
- **UX:** primary button in a consistent place; labels above fields; errors explain
  the fix; scroll preserved on back; progress shown in multi-step flows; selected
  state never by colour alone; destructive actions separated from save/continue;
  empty states guide the next step; disabled buttons say why; readable line lengths.
- **UI:** no decorative gradients/glows (neutral `#f4f5f8`/white, one dark accent);
  Lucide-style line icons only, no emoji icons; no cards inside cards; no looping
  animations (150-250ms ease-out on user action only).
- **Zero spend:** free tiers only; any spend needs Saurabh's explicit approval first.
- **Honest status:** Raw / Building / Shipped / Live mean exactly that. Checkboxes
  move only for merged, tested, demoable work.
- **Approval gate:** this scaffold is local only. Nothing is pushed or published
  until Saurabh approves; group everything that fits into one approval / one commit
  with an informative message.

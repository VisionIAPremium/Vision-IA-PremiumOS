# Bolt Build Specification — VISION IA PREMIUM

Date: 2026-12-11  
Status: Ready to import into Bolt; not yet generated or deployed.

## Product vision
Build a modular AI/no-code platform with one central control plane. The platform is an ecosystem, not a collection of unrelated dashboards.

### Product modules
- **Global AI Core** — identity, permissions, plan entitlements, audit trail, module registry and orchestration.
- **OMNIX** — first product to validate with real users; content creation workspace (prototype until implemented).
- **CareerOS** — skills, learning paths, opportunities and career projects.
- **Business OS** — business workspace, tasks, finance overview and operating metrics.
- **Automation OS** — Make scenario catalog, approvals, run status and usage.
- **Growth Intelligence** — acquisition, activation, retention and revenue analytics.
- **Global Connect** — community, collaboration and content sharing.

## Stack and free-first constraints
- **Bolt.new**: UI and application generation. Import this GitHub repository into Bolt and build from this specification. ChatGPT has no authenticated Bolt.new builder connector in this session; no Bolt project has been created or modified yet.
- **Supabase**: existing project `wpveoqnyypncmgupitpz`; PostgreSQL + Auth + RLS. Reuse it; do not create a duplicate project.
- **GitHub**: source of truth and version history. Keep application code in a dedicated app repository; this repository remains the architecture/operations brain.
- **Make**: existing team `VISION-IA-PREMIUM` / team ID `1392211`; use free allowance only. Five existing scenarios were found inactive. Do not activate any scenario until connections, payload, tests and cost are verified.
- **Stripe**: test mode only; live payments disabled. Never store secret keys in source control.

## Plans
### FREE
- Price: €0.
- Default plan for every new user.
- Initial limits: 3 active projects, 10 demo actions/day, 1 workspace.
- Access only to modules explicitly marked free-enabled.
- Usage counted server-side, not in local storage.

### PREMIUM
- Price: not yet approved; show “Tarif à définir”.
- Purchasable: false.
- Access: preview/demo only until a lawful merchant setup and explicit approval are completed.
- Premium entitlements must never be granted from client-side flags or signup metadata.

## Billing safety
- Billing mode: test only.
- Live checkout: disabled.
- Premium purchase: disabled.
- No real charges, auto-recharges or paid service upgrades.
- Store only payment-provider references and status; never card data.
- Subscription states: trialing, active, past_due, canceled, incomplete.
- Webhook processing must verify signatures, enforce idempotency and audit changes.

## Authentication and authorization
- Supabase Auth for identity.
- RLS on every user-owned table.
- Roles assigned server-side only; never trust user-editable metadata.
- Admin access requires a verified server-side role.
- Tenant/workspace isolation on every read and write.
- No service-role key in client code.
- Keep secrets in provider-managed environment variables.

## UX requirements
- French-first, responsive desktop/mobile.
- Visual identity: dark navy/black, white, restrained gold accents.
- Main areas: Overview, Projects, Modules, Automations, Plans & Usage, Admin & Audit.
- Show a real status on each module: planned, prototype, testing, available, paused.
- Distinguish real features from demo/simulated features.
- Provide empty, loading, error and permission-denied states.
- Accessibility: keyboard navigation, labels, contrast, semantic controls.

## Build phases
1. Connect the existing Supabase project using its project reference; configure only public client settings in browser.
2. Build authentication, protected routing, workspace shell and user profile.
3. Build plan/entitlement UI against subscription_plans, user_subscriptions, usage_counters and get_my_entitlements().
4. Build the module registry and project dashboard.
5. Build admin audit and health views, protected server-side.
6. Build Make scenario catalog and manual approval controls; initially read-only.
7. Add test-mode billing UI only after test credentials are securely configured in Bolt/Supabase secrets.
8. Add automated tests for auth, RLS assumptions, plan gating, quotas and admin authorization.
9. Build and verify preview. Do not publish without explicit approval.

## Definition of done
- A user can sign up/sign in, access their own workspace and see the FREE plan.
- Plan limits are enforced server-side.
- Premium is visibly a preview, not purchasable.
- Module statuses match the database.
- Admin routes are denied to ordinary users.
- No real payment flow exists.
- Tests and build pass; README documents environment variable names without secret values.

## Bolt agent instruction
Import this repository into Bolt.new, connect to the existing Supabase project wpveoqnyypncmgupitpz, and implement this specification incrementally. Do not create a new Supabase project. Do not add paid dependencies or paid hosting. Do not invent API keys. If Bolt reports no free credits, stop without upgrading and preserve the repository as the handoff source.

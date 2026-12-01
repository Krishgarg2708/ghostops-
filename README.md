# GhostOps

**Your workflows fail. GhostOps brings them back.**

A frontend-only prototype of a workflow reliability platform. It detects workflow failures, diagnoses the root cause, proposes and executes recovery, and verifies the outcome. There is no backend: all data, the execution engine and the "AI" are simulated in the browser with deterministic logic and stored in `localStorage`.

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check + production build to dist/
npm run preview    # serve the production build
```

To build for static hosting without SPA rewrites (e.g. a plain file host), use hash routing:

```bash
VITE_HASH_ROUTER=1 npx vite build
```

## Try the demo in 60 seconds

1. Open `/` and click **Launch Interactive Demo** (or **Explore Demo Workspace** on `/login`).
2. On **Interactive demo**, click **Run Workflow**. Invoice Processing fails at the ERP API with a schema mismatch and an incident opens.
3. Click **Diagnose with GhostOps AI**, then **Generate recovery plan**, then **Execute Recovery**.
4. Watch recovery, verification and resolution. Then open the Command Center, Recovery Center, Verification and Analytics pages: they have all updated.

Other paths worth trying:

- **Approval flow:** open `INC-1047` (Support Ticket Triage, high risk). Approve the recovery, then execute it.
- **Automatic recovery:** on *Business Reporting* click **Simulate Failure**. Its policy is Level 3, so GhostOps diagnoses, recovers and verifies on its own.
- **Builder:** `/app/workflows/create`. Drag nodes, connect them, validate, test, save and run.
- **Command palette:** `⌘K` / `Ctrl+K`.
- **Reset:** Settings → Demo settings → Reset demo.

## Stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn-style components on Radix primitives, React Router, Framer Motion, React Flow (`@xyflow/react`), Recharts, Lucide, Zustand (with `persist`), React Hook Form and Zod, cmdk, Sonner.

## Architecture

```
src/
  app/            App, routes, providers
  pages/          Landing, auth, onboarding, and every /app page
  components/
    ui/           Button, Card, Badge, Dialog/Sheet, Tabs, Input, Select, Switch, Tooltip, Dropdown…
    layout/       AppShell, Sidebar, Header, CommandPalette, PageHeader
    workflow/     WorkflowCanvas, WorkflowNode, NodePanel, SimulateFailureDialog, WorkflowActions
    incident/     LogViewer, Timeline, ExecutionTrace, DiagnosisPanel, LifecycleStepper
    recovery/     RecoveryPanel (plan, risk, approval, execution)
    verification/ VerificationPanel (expected vs actual evidence)
    analytics/    ChartCard and chart theme
    landing/      HeroFlow and section demos
  features/
    engine.ts     The simulation engine (see below)
  store/          Zustand stores: data (persisted), ui (theme/auth), live (transient)
  data/seed.ts    Deterministic demo workspace: Northstar Operations
  lib/            Catalogs (failures, strategies, node kinds), builders, metrics, mock AI
  types/          Domain types
```

### Simulation engine (`src/features/engine.ts`)

All state changes go through one Zustand store, so every page reflects the same truth.

- `runWorkflow(id, { fail, failNodeId })` creates an execution, animates nodes in topological order, writes logs, and on failure creates an incident, notification, audit event and activity entry.
- `diagnose(incidentId)` runs a phased investigation and attaches a root cause, evidence, confidence and impact.
- `proposeRecovery(incidentId)` builds a plan from the failure type, evaluates risk (financial workflows escalate to high) and checks the applicable policy to decide whether approval is required.
- `approveRecovery` / `rejectRecovery` handle approvals.
- `executeRecovery(incidentId)` runs the plan steps, resumes the execution from the failed node, then runs **verification** checks (API response, database state, workflow completion, etc.). Only a passed verification resolves the incident.
- Level 3 policies auto-diagnose and auto-recover low-risk failures.

Outcomes are deterministic: the same scenario always produces the same result. KPIs and charts are derived from store state, so they never contradict the simulation.

### Persistence

`ghostops-data` (workspace data) and `ghostops-ui` (theme, simulated session) live in `localStorage`. Executions interrupted by a page reload are marked cancelled on load. Reset from Settings or the workspace switcher.

## Honesty notes

- Authentication is simulated; it provides no security.
- Integrations are labelled as simulated and never contact external systems.
- GhostOps AI is a deterministic function over demo data (`src/lib/ai.ts`); no model is called.
- Pricing on the landing page is illustrative.

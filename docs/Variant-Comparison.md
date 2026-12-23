# Variant Comparison

The variants compared at the level of **concepts and architecture**, not
implementation detail. For what each project is, see the [catalog](Variants.md);
for how it got there, see [History.md](History.md).

Scope: the app / pattern-showcase variants, in the two groups the
[catalog](Variants.md) defines — **A · Hypermedia pattern showcases**
(`…ssfe-patterns-*` repos — see the "Terminology" work package in
`docs/ai/wip.md` for the pending repo rename), one per template technology,
and **B · "person"
use-case apps** (the same domain
app, one per technology/architecture). `2026-05-02_hypermedia-htmx-patterns-docs` (the
documentation site, and its throwaway predecessor `2026-05-01_springboot-hono-docs`)
is not a variant and is left out of the tables.

Most axes below (where HTML is generated, the cross-language contract,
native-image) only vary **within Group B** — the Group A showcases are all
single-process, single-language, server-rendered and differ only in *view
technology* (Axis 2).

---

## Overview matrix

| Variant (project) | Group | Backend + language | HTML generated where | View technology (concept) | Dynamic-update style | htmx |
|---|---|---|---|---|---|---|
| `2025-08-23_…jte-htmx` | A | Spring Boot, Java | in the JVM | plain JTE templates | fragments, per-module demos | 4.0.0 |
| `2025-08-23_…jte-vc-htmx` | A | Spring Boot, Java | in the JVM | JTE + server-side View Components | fragments + event-driven refresh | 4.0.0 |
| `2025-08-23_…thymeleaf-htmx` | A | Spring Boot, Java | in the JVM | Thymeleaf fragments/slots | fragments, per-module demos | 4.0.0 |
| `2025-12-21_…quarkus-qute-htmx` | A | Quarkus, Java | in the JVM | Qute templates | fragments, per-module demos | 4.0.0 |
| `2025-12-27_…hono-htmx` | A | Hono on Bun, TypeScript | in the (single) JS process | Hono `html``` **and** `hono/jsx` | fragments, per-module demos | 4.0.0 |
| `2025-12-31-springboot-hono-poc` | B | Spring Boot **+** Hono, Java + TS | separate Hono process (HTTP) | Hono `html``` / JSX | fragments | 2.0.8 → 4.0.0 |
| `2026-01-24_hypermedia-dynapage-demo` | B | Spring Boot **+** Hono, Java + TS | separate Hono process (HTTP) | Hono components | **4 strategies compared:** OOB · `hx-partial` · event-JSX · event-HTML | 2.0.8 → 4.0.0 |
| `2026-03-07_…graalvm-jsx-poc` | B | Spring Boot + GraalVM, Java + TS | in the JVM via GraalVM polyglot | `hono/jsx` (`.tsx`) | fragments | 4.0.0 |
| `2026-03-09_hypermedia-springboot-graalvm-hono-demo` | B | Spring Boot + GraalVM, Java + TS | in the JVM via GraalVM polyglot | Hono `html``` (`.ts`) | `hx-partial` / fragments | 4.0.0 |
| `2026-03-15_hypermedia-quarkus-graalvm-hono-demo` | B | Quarkus + GraalVM, Java + TS | in the JVM via GraalVM polyglot | Hono `html``` (`.ts`) | `hx-partial` / fragments | 4.0.0 |
| `2026-09-03_hypermedia-springboot-browser-hono` | B | Spring Boot 4, plain JDK 21, Java + TS | **in the browser** (htmx `hono` extension) | Hono `html``` (`.ts`) | `/uiroute/*` returns `{route, vm}` JSON; fragment built client-side | 4.0.0 |
| `2026-09-03_hypermedia-quarkus-browser-hono` | B | Quarkus 3.32, plain JDK 21, Java + TS | **in the browser** (htmx `hono` extension) | Hono `html``` (`.ts`) | `/uiroute/*` returns `{route, vm}` JSON; fragment built client-side | 4.0.0 |
| `2026-12-23_hypermedia-quarkus-jablona-demo` | B | Quarkus 3.40, plain JDK 25, Java | in the JVM | Jablona `` html`…` `` (`.jablona`) | fragments + event-driven refresh | 4.0.0 |

The `…thymeleaf-htmx` row was built out 2026-09-06 (with Claude) as the
fragment/slot take on the same `m01/m03/m04/m05` course the Qute variant runs
(no JSX module, no "experiments" section); htmx 4 + vendored assets from the
start. Pattern write-ups live in `2026-05-02_hypermedia-htmx-patterns-docs`
(demos carry `docs:start`/`docs:end` markers), not in-app.

---

## Axis 1 — Where the HTML is generated

Four models, in the order they were first tried:

| Model | Variants | Upside | Downside |
|---|---|---|---|
| **In-JVM Java template engine** | all 2025-08 + Qute; `…quarkus-jablona-demo` | one process, one language, one build; mature tooling (not yet for Jablona) | template-engine ergonomics (path strings, tag rules, verbosity); Jablona avoids most of these, but is young and self-maintained |
| **Separate Hono process** (Browser → Java → Hono over HTTP, view model as JSON) | `springboot-hono-poc`, `dynapage-demo` | write HTML in TypeScript; keep all existing Java (security, DB); Hono used exactly like a template engine | two processes to run/deploy; a network hop; a cross-language JSON contract to keep in sync |
| **GraalVM polyglot in the JVM** (JS renderer runs inside the JVM) | the three 2026-03 projects | TypeScript templates **without** a second process; one deployable | GraalVM runtime; a Java↔JS boundary to manage — a **`Context` is not thread-safe**, so a Context pool is mandatory, plus JSON-string passing and entry-function caching; JS bundle build step |
| **In the browser** (htmx `hono` extension runs the templates client-side; `/uiroute/*` is a JSON API) | the two 2026-09 `…browser-hono` projects | plain JDK 21 — no GraalVM, no SSR process at all; server just serves JSON + a static shell; smallest server-side footprint | template code ships to and runs in the browser; first paint needs a JS round-trip; arguably crosses the line from "HTML over the wire" to "view model over the wire" |

The pure-Hono variant (`2025-12-27_…hono-htmx`) is a fifth position: no JVM at
all — simplest of all, but it abandons the Java investment.

The trajectory: HTML built **on the server in the JVM** → **in a second process**
→ **back in the JVM via GraalVM** → **in the browser**. Each step moved the
rendering further from the Java process; the last one removes server-side
rendering entirely. The Jablona variant (2026-12) goes back to the first model,
with a template style taken from Hono.

## Axis 2 — View technology as a concept

- **Java engines.** *Plain JTE* teaches page assembly (Injection vs Inclusion).
  *JTE + View Components* raises the unit of composition from "template file" to
  "server object that owns its URL and template". *Qute* is the same idea on
  Quarkus. *Thymeleaf* is the fragment/slot take — `th:fragment` / `th:replace` /
  `~{…}` fragment expressions, core Thymeleaf with no layout-dialect (built out
  2026-09-06). *Jablona* is Java with one added expression, `` html`…${…}…` ``,
  after Hono's tagged template: a template is a static Java method, composition
  is a method call, and `javac` checks it all. It escapes by HTML context, which
  is stricter than Hono.
- **TypeScript.** Two styles, evaluated head-to-head across several projects:
  - `hono/jsx` (`.tsx`) — familiar JSX, a JSX runtime, virtual-DOM-ish.
  - `html``` tagged template (`.ts`) — plain functions `(vm) => html\`…\``,
    `String(result)` is the HTML, no runtime, no vdom.
  The tagged template is the current preference: **simpler, closer to real HTML,
  and no JSX runtime or extra dependencies**. The newest projects migrated
  `.tsx` → `.ts` and JSX → `html\`\``.

## Axis 3 — The cross-language contract

| Variants | Contract | How the type sync is handled |
|---|---|---|
| pure Java (2025-08, Qute, Jablona) | none | n/a |
| pure Hono (`hono-htmx`) | none | n/a |
| Java + separate Hono | view model as **JSON over HTTP** | tried zod + OpenAPI→Java codegen, reverted; then migrated to **Java→TS** (`springboot-hono-poc`) |
| Java + GraalVM | in-process **Java↔JS** call, JSON string payload | early: generate Java view-model types from TS. Later reversed: **Java→TS** — Java owns the view models, route names and action URLs; TS consumes generated types/constants |
| Java + browser Hono | view model as **`{route, vm}` JSON to the browser** | **Java→TS** — `typescript-generator` + a gmavenplus script regenerate the `.ts` types and constants from Java on `mvn package` |

The direction of truth flipped over time: TypeScript-first → **Java-first**
(the current preference). Every project is Java-first **except
`springboot-graalvm-jsx-poc`**, which still generates Java from TS and is
**deliberately kept that way as a historical PoC** (see the audit table in
[Learnings.md](Learnings.md)).

## Axis 4 — Dynamic updates

- **Full page + fragment swaps** — the baseline everywhere.
- **Event-driven refresh** — `hx-trigger="… from:body"` on a component so it
  reloads itself when something elsewhere changes (introduced with JTE View
  Components).
- **Update-strategy bake-off** — `dynapage-demo` builds one editable table (row
  edit + bulk delete) **four ways**, as separate parts of the app: **OOB swap**,
  **`hx-partial`**, **event-driven / JSX** (action response is just a client-side
  event, an Alpine receiver reacts — no HTML) and **event-driven / HTML** (same,
  but markup comes back too). Between the two **swap mechanisms**, the user finds
  `hx-partial` more readable than **OOB**, and it is the style carried into the
  GraalVM demos; the event-driven takes are a different mechanism, not ranked
  against it.
- Nested-form avoidance — the `form=` attribute pattern for a selection table
  (from `dynapage-demo`).

## Axis 5 — Native image / deployment

- The **Quarkus** variants (`…qute-htmx`, `…quarkus-graalvm-hono-demo`,
  `…quarkus-browser-hono`, `…quarkus-jablona-demo`) carry native-image build
  files.
- The **GraalVM polyglot** demos run on a GraalVM **JDK** (so GraalJS JIT-compiles
  the hot JS) but are **not** native images.
- The two-process variants ship two runtimes (JVM + Bun/Node); Docker /
  docker-compose appears from `dynapage-demo` onward.
- The **`…browser-hono`** variants drop back to a **plain JDK 21** runtime
  (`eclipse-temurin:21-jre` in the Spring Boot Dockerfile) — no GraalVM, no second
  process; the only build-time extra is the esbuild bundle of `hx-hono.js`.
- **`…quarkus-jablona-demo`** runs on a plain JDK 25 with one process and no JS
  build at all; Node is needed only for the Playwright tests. Packaged, it is
  30 MB against 93 MB for its GraalVM counterpart `2026-03-15` (measured
  before the latter's Hono 5 upgrade, and with different Quarkus versions, 3.40
  and 3.32).

---

## Architecture trade-offs — two-process vs GraalVM polyglot vs browser-hono

These three are the live options for "Java framework + Hono `html` templates".
**The part a maintainer touches most — writing the templates — is identical in all
three:** the same hono `html` tagged-template `.ts` files, the same view models
and route/event names generated from Java. What differs is the **glue** each one
needs and **where the rendering runs**. So the comparison below is really about
the glue and its consequences.

| Dimension | Two-process (`springboot-hono-poc`, `dynapage-demo`) | GraalVM polyglot (`2026-03-09`, `2026-03-15`) | Browser-hono (`2026-09-03` pair) |
|---|---|---|---|
| **Template authoring** | hono `html` `.ts`, Java-generated types | same | same |
| **Glue you own** | a Hono HTTP service (routing, error→status, dev GET / prod POST) + a Java HTTP client + static-asset passthrough | a GraalVM bridge: `Context` pool, engine/source lifecycle, entry-function cache, Java↔JS JSON marshalling | a small htmx extension (`hx-hono.js`, ~7–12 KB) + client-side `render(route, vm)` dispatch; Java controllers just return JSON |
| **Extra tech to know** | a Node/Bun runtime in prod; otherwise mainstream | GraalVM JDK + polyglot API — **niche**, few devs know it, boundary debugging is specialised | none beyond a plain JRE; but you own some browser framework code |
| **Processes / containers** | 2 (app + render) | 1 | 1 |
| **Server image / footprint** | two images & runtimes to build, patch, deploy in step | one image, but GraalVM JDK (larger) + memory per pooled `Context` | smallest — slim `temurin:21-jre`; ships ~7–12 KB JS to each client once |
| **Where render cost lands** | the render service | the app instance (bounded by pool size) | the end user's device (server does DB + JSON only) |
| **Per-render latency** | one pod-local HTTP round-trip + JSON both ways — low-ms, fine but *not* a function call | in-process call, JIT-fast after warmup; cold `Context` / pool contention are the risks | no server render; client template call is cheap (but see first paint) |
| **First paint / no-JS / SEO** | full HTML in the first response — initial content works without JS, SEO-friendly | same | static shell, then JS parse + a JSON round-trip before content — slower first paint, **needs JS**, SEO needs care |
| **Native-image friendliness** | Java side can be native (Quarkus); render side is separate anyway | polyglot + native-image not done here — effectively rules it out | Java side is a plain JSON API — the **most** native-image-friendly |
| **Failure mode of rendering** | a network dependency: timeouts, retries, version skew, another thing to monitor & release in lockstep | shares fate with the request thread; a template error just throws in-process; no partition risk | failures happen on the client — invisible to server logs unless reported; but a struggling server blocks data, not cached template code |
| **Debugging a template bug** | two log streams, correlate across HTTP; stack traces stop at the boundary | one process, but mixed Java/JS stack traces; GraalVM tooling needed | reproduce & inspect in browser devtools (pleasant) — but needs the client's state |
| **What the client can see** | only final HTML; view-model JSON and template logic stay server-side | same | the `{route, vm}` JSON **and** the compiled templates ship to the client — VM shape and presentation logic are visible; keep secrets out of VMs (now enforced, not just good practice) |
| **Independent scaling / evolution** | render tier scales, versions, and could be reused by other clients on its own — at the cost of contract management | template bundle builds & ships with the app — always in sync, no separate scaling | same as GraalVM |
| **Testing rendering** | test the Hono service in isolation (fast); full path needs both up | invoke the renderer inside a JVM test; Playwright for end-to-end | only truly exercised through a browser (Playwright) — more end-to-end weight |

### Net

- **Two-process** shines when you already run Node comfortably and want the render
  tier decoupled — scaled, versioned, or reused independently, with app and UI
  work separable. It hurts when you don't want a second deployable, a network hop,
  or contract/version management; it adds the most operational surface.
- **GraalVM polyglot** shines when you want server-rendered HTML, TypeScript
  templates, and **exactly one deployable**, with no second process. It hurts when
  the team doesn't want to learn GraalVM polyglot, when you need native image, or
  when the bridge machinery (Context pool, marshalling) is unwelcome weight. In
  practice its niche-ness is the main cost — it is not used in many projects, so
  familiarity, examples, and debugging tooling are all thinner.
- **Browser-hono** shines when you want the slimmest server (plain JRE, JSON
  only), the best native-image story, and render cost off the server — and you are
  fine shipping template code to clients. It hurts when first paint / no-JS / SEO
  matter, when the view-model and presentation logic should not be visible
  client-side, or when you'd rather not own browser framework code.

### Low lock-in

Because the `.ts` templates and the Java view models are identical across all
three, moving between them is mostly swapping the glue — the browser-hono repos
were made *from* the GraalVM demos by deleting the rendering layer. The choice is
reversible, so it can follow the use case rather than being a one-way door.

Jablona is outside this group: the markup and the view models carry over, but
every `${…}` in a template has to be rewritten, in either direction.

---

## When each model makes sense

The Java + Hono options — **two-process**, **GraalVM polyglot**, **browser-side** —
are all valid; none supersedes the others (see the trade-off section above). Quick
picker:

| If you want… | Reach for |
|---|---|
| Simplest possible stack, no Java constraint | pure Hono (`2025-12-27_…hono-htmx`) |
| Stay entirely on the JVM, accept a Java template engine | JTE + View Components (Spring) or Qute (Quarkus) |
| Stay entirely on the JVM, but write HTML in Hono's `html``` style — and a young, self-maintained template engine is acceptable | Jablona (`2026-12-23_hypermedia-quarkus-jablona-demo`) |
| TypeScript HTML but you have a large Java codebase, and a second process is acceptable | separate Hono process (`springboot-hono-poc` pattern) |
| TypeScript HTML, one Java codebase, **one** deployable, all rendering server-side | GraalVM polyglot (`2026-03-09` / `2026-03-15`) |
| TypeScript HTML, one Java codebase, **plain JDK** (no GraalVM), server does only JSON — and shipping template code to the browser + a first-paint JS round-trip is acceptable | browser-side Hono (`2026-09-03_hypermedia-*-browser-hono`) |
| Any of the GraalVM / browser variants on Quarkus with native-image on the table | `2026-03-15_hypermedia-quarkus-graalvm-hono-demo` or `2026-09-03_hypermedia-quarkus-browser-hono` |

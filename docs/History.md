# History — how the variants evolved

The chronological story behind the [catalog](Variants.md): which concepts were
adopted or dropped from one variant to the next, and *why*. High-level only —
per-project detail lives in each project.

The constant throughout: a **Hypermedia-Driven Application** rendering roughly the
same small "people / person" domain, so each step is a change of *how the HTML is
produced*, not *what* it shows.

---

## Phase 1 — Java template engines on Spring Boot (2025-08)

Starting point: Spring Boot + htmx, HTML from a Java template engine.

- **Plain JTE** (`hypermedia-patterns-jte-htmx`). Established the two ways to assemble a
  page: *Template-Injection* (the layout receives a content block) vs
  *Template-Inclusion* (the page pulls in header/nav/footer fragments). JTE's
  refusal to parse unclosed tags forced awkward workarounds (e.g. the `<body>`
  tag has to live in the page, not the fragment), which pushed Injection forward
  as the better default. Left at that 2-page WIP for a year — **built out
  2026-09-12** (with Claude) to the full `s01/s03/s04/s05` course the other
  Java-template variants run, using JTE's own `@template` calls and `Content`
  parameters (no View Components); the original two patterns became the
  `s03d01`/`s03d03` demos.
- **JTE + View Components** (`hypermedia-patterns-jte-vc-htmx`). Moved from templates
  addressed by path string to **components as server objects** — each owns its
  URL constant and template, the controller returns the component, and an htmx
  event (`hx-trigger … from:body`) refreshes it in place. Less stringly-typed
  wiring; this became the most built-out of the trio.
- **Thymeleaf** (`hypermedia-patterns-thymeleaf-htmx`). Begun as a side-by-side
  comparison, then left at a skeleton for a year — interest had already moved on.
  **Built out 2026-09-06** (with Claude) as the fragment/slot take on the same
  `m01/m03/m04/m05` course the Qute variant runs: `th:fragment` / `th:replace` /
  `~{…}` fragment expressions, core Thymeleaf (no layout-dialect), htmx 4 +
  vendored assets. Pattern write-ups go in
  `2026-05-02_hypermedia-htmx-patterns-docs` (demo templates carry
  `docs:start`/`docs:end` markers), not in-app.

**Recurring friction:** Java template-engine ergonomics — path strings, unclosed-tag
rules, verbosity.

## Phase 2 — A different JVM stack: Quarkus / Qute (2025-12)

`hypermedia-patterns-quarkus-qute-htmx` re-ran the pattern exercise on Quarkus with the
Qute engine, restructured as a teaching course (`m00`–`m05` modules) with a live
code-snippet viewer, and native-image build files in place. Useful as a
stack comparison, but Qute is still a Java template engine, so the same class of
friction remained.

## Phase 3 — Discovering Hono (2025-12)

`hypermedia-patterns-hono-htmx` rebuilt the *entire* module course in **Hono on Bun**,
no Java. It put Hono's two HTML styles side by side — the `html``` tagged
template (`.ts`) and `hono/jsx` (`.tsx`) — and generating HTML in TypeScript
turned out to be markedly more pleasant than any Java engine. The tagged template
started to win over JSX.

**New problem:** going all-Hono throws away the existing Spring Boot investment
(security, persistence, the rest).

## Phase 4 — Bridge: Spring Boot + Hono as two processes (2025-12 → 2026-01)

`springboot-hono-poc`: **Browser → Spring Boot → Hono over HTTP**. Spring keeps
everything it already does; the Java template engine is replaced by a **separate
Hono process** that receives the view model as JSON and returns HTML — a template
engine that just happens to run out-of-process.

- Contract tooling was explored and pruned: zod validation and JSON-Schema /
  OpenAPI → Java codegen were tried and **reverted**, settling on a simpler
  "generate Java records from the TypeScript DTOs". First encounter with the
  **cross-language type-sync problem**.
- Dev ergonomics: Hono reachable directly via GET while developing, Spring POST
  in production; Spring forwards static-resource requests to Hono.

`hypermedia-dynapage-demo` forked from that PoC and used it to compare update
strategies on an editable table: **OOB swaps vs `hx-partial`** — `hx-partial`
judged more readable — plus the nested-form / `form=` attribute pattern for a
selection table.

**Cost of this phase:** two processes to run and deploy; type drift between the
two languages.

## Phase 5 — Collapse to one process with GraalVM (2026-03)

`springboot-graalvm-jsx-poc`, then `hypermedia-springboot-graalvm-hono-demo`: run the
JavaScript renderer **inside the JVM** via GraalVM Polyglot. No second server; the
templates stay TypeScript. esbuild bundles them to one `ssr.js`.

Things learned here:

- Pass Java **records**, not `Map`s, across the boundary.
- Dev loop: rebuild the JS context per request in dev only, so an esbuild
  re-bundle suffices — no app restart; dev vs prod split via
  `@ConfigurationProperties`.
- Generate Java view-model types from the TypeScript.
- Performance work in the full demo: a **pool of GraalVM Contexts** for
  concurrency, shared engine/source but per-context state, cached entry-function
  lookups, and passing **JSON strings** across the Java↔JS boundary.

## Phase 6 — Convergence and simplification (2026-03-15 onward)

`hypermedia-quarkus-graalvm-hono-demo` was built as the framework-agnostic twin of the
Spring Boot demo, then both repos were synced. The changes made along the way are
the current preferred style:

- **JSX → `html``` tagged templates**; `.tsx` → `.ts` — no JSX runtime, no
  virtual DOM, `String(result)` is the HTML.
- **Many entry functions → a single `render(route, json)`** that dispatches on the
  route.
- **Code-generation direction reversed:** TS→Java became **Java→TS** (the current
  preference). Java now owns the view models *and* the action URLs / route names;
  TypeScript consumes the generated types and constants, produced by the
  `typescript-generator` Maven plugin instead of a hand-written generator. This
  reversal reached `springboot-hono-poc`, `hypermedia-dynapage-demo` and both GraalVM
  demos, but **not `springboot-graalvm-jsx-poc`**, which still generates Java
  from TS — see the audit in [Learnings.md](Learnings.md).
- **htmx 2 → htmx 4**.
- **WebSockets → SSE** for automatic browser reload ("much cleaner").

The Quarkus repo's `VARIANT-COMPARISON.md` pins what legitimately differs between
the twins (framework idioms — JAX-RS vs Spring MVC, `@Scheduled` styles, H2 vs
HSQLDB) versus what is deliberately kept aligned.

## Phase 7 — A documentation site (2026-05)

`springboot-hono-docs` was a short spike to check whether Astro + Starlight was a
workable documentation tool for these variants. It was, so it was thrown away and
`hypermedia-htmx-patterns-docs` was started as the real documentation site: prose
by hand, but every code sample **extracted from the real variant source** by tag
markers, so the docs can't drift from the code. It already covers the JTE-VC and
Hono variants. Intended to grow into per-variant code-docs; this umbrella project
is the higher-level companion to it.

## Phase 8 — Rendering moves to the browser (2026-09)

`hypermedia-springboot-browser-hono` and `hypermedia-quarkus-browser-hono`, forked from the
March GraalVM demos, then the **GraalVM rendering layer was deleted**:

- `/uiroute/*` becomes a plain **JSON API** returning a `{ route, vm }` envelope
  instead of HTML.
- A small **htmx 4 extension** (`hono`, esbuild-bundled to `hx-hono.js`)
  intercepts each response and runs the matching hono `html` template
  **client-side** to produce the fragment htmx then swaps in.
- First paint is a static `index.html` shell that bootstraps itself with
  `hx-trigger="load"`.
- Runs on a **plain JDK 21** — no GraalVM, no second process. Java stays the
  source of truth; `typescript-generator` + a gmavenplus script regenerate the
  `.ts` types/constants on `mvn package`.

This keeps htmx-driven swaps and the same `html``` templates, but the server no
longer renders HTML at all — it crosses from "HTML over the wire" toward "view
model over the wire". Still built as Spring Boot / Quarkus twins with a
per-repo `VARIANT-COMPARISON.md`.

## Phase 9 — Back to Java templates, in Hono's style (2026-12)

`hypermedia-quarkus-jablona-demo` asks whether the `html``` style needs
TypeScript at all. It is the person app of `hypermedia-quarkus-graalvm-hono-demo`
with its templates in [Jablona](https://github.com/svene/jablona): Java plus one
expression, `` html`…${…}…` ``, translated to a Java class in the build.

- The markup moved over unchanged; only the `${…}` had to be rewritten. The app
  sent the same HTML as its Hono counterpart.
- **Gone:** the GraalVM Context pool, the JSON between Java and JS, the generated
  TypeScript and the JS bundle. `javac` now checks the templates too, which
  esbuild never did.
- **The price:** a young template engine that is maintained by its author, with
  its own build plugin and editor support. The templates cannot move to the
  browser or to a Hono process without a rewrite.

It returns to the model of Phase 1, one process and one language, without the
path strings and tag rules that led away from it.

---

## Where this stands (December 2026)

The Java + Hono work shares a common core — **Java as the source of truth** (view
models, route names, action URLs generated Java→TS), **Hono `html` tagged
templates in `.ts`**, **htmx 4**, **SSE** live reload in dev — but there is **no
single "final" architecture**. Three are considered valid, chosen per use case:

1. **Two processes** (`springboot-hono-poc` / `dynapage-demo` pattern) — Java
   calls a separate Hono process over HTTP for the HTML.
2. **Server-side via GraalVM polyglot** (`2026-03-09` / `2026-03-15`) — one
   process, HTML rendered in the JVM, GraalVM JDK at runtime.
3. **Browser-side rendering** (`2026-09-03` pair) — plain JDK 21, server serves
   JSON + a static shell, the templates run in the browser.

Beside them, **Jablona** (`2026-12-23`) covers the case where the templates may be
Java: one process on a plain JDK, HTML rendered in the JVM.

Which fits which use case: see "Architecture trade-offs" in
[Variant-Comparison.md](Variant-Comparison.md).

## Throughlines

- **Template-engine ergonomics** drove the whole journey — from JTE's tag rules,
  through Qute, to "just write TypeScript" — and, with Jablona, that style back
  in Java.
- **Cross-language type sync** was the persistent tax of leaving the JVM: zod /
  OpenAPI codegen → TS→Java records → finally Java→TS generation with Java as the
  single source of truth. Jablona avoids it by not leaving the JVM.
- **The dev loop** (no-restart reload) was a first-class concern at every phase;
  the answer converged on esbuild re-bundle + SSE.
- **Same domain everywhere** keeps the variants honest and comparable.
- **Swap strategy** (full page vs OOB vs `hx-partial`) was explored explicitly in
  the dynapage demo and settled toward partials.
- **Process count**: two processes (Phase 4) was a real cost that GraalVM
  (Phase 5) removed without giving up TypeScript templates — though the
  two-process setup remains a valid option, not a dead end.
- **Where rendering runs** kept moving away from the Java process: server JVM →
  second process → back in the JVM (GraalVM) → the browser (Phase 8), which
  removes server-side HTML rendering — and the GraalVM dependency — entirely.
  Phase 9 renders in the server JVM again, without GraalVM.
  These are alternatives, not a strict upgrade path: each still suits some use
  cases.
- **GraalVM `Context` is not thread-safe** — so the Context pool in the Phase 5/6
  demos is a correctness requirement, not a performance tweak.

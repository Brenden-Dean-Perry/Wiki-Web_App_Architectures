# Web application architectures wiki

Dec 14, 2026 @DeepSigma

Web application architectures differ mainly in one decision: where, and when, the HTML the user sees gets produced. Every other trade-off (speed, SEO, cost, complexity, offline support) follows from that choice.

## Overview

A browser ultimately needs HTML, CSS and JavaScript (or WebAssembly) to show a page. The approaches below answer the same question differently:

- **At request time on the server** (SSR, HTML-over-the-wire).
- **At build time** (static sites, SSG).
- **In the browser** (client-side rendering, SPAs).
- **In the browser, but from compiled code** (WebAssembly).
- **A mix** (hybrid frameworks that choose per page or per component).

These are not mutually exclusive. Most production apps combine several: a statically generated marketing site, a server-rendered account area, and a client-rendered dashboard.

### Vocabulary used throughout

| Term | Meaning |
| --- | --- |
| MPA | Multi-page app: every navigation is a full page load from the server |
| SPA | Single-page app: one HTML shell, JavaScript swaps views without full reloads |
| SSR | Server-side rendering: the server builds HTML per request |
| CSR | Client-side rendering: the browser builds the DOM from JavaScript and API data |
| SSG | Static site generation: HTML built once at deploy time |
| ISR | Incremental static regeneration: static pages rebuilt on a schedule or on demand |
| Hydration | Attaching JavaScript behavior to server-rendered HTML |
| TTFB | Time to first byte |
| FCP / LCP | First / largest contentful paint: when users first see content |
| INP | Interaction to next paint: how quickly the page responds to input |

### Rules of thumb

- Content that is the same for everyone and changes rarely belongs at build time.
- Content that is personalized or changes constantly belongs on the server per request, or in the client.
- Highly interactive tools (editors, dashboards, design apps) benefit most from client-side logic.
- CPU-heavy or code-reuse-heavy work in the browser is where WebAssembly earns its place.

## Static sites and plain HTML/CSS/JS

The simplest model: the server hands over files that already exist, and the browser displays them. Any interactivity is added with small JavaScript snippets ("sprinkles") or, increasingly, with native browser features.

**How it works:** HTML files are written by hand or generated ahead of time and served from a web server or CDN. Each link click loads a new document. CSS handles layout and styling; JavaScript (or TypeScript compiled to JavaScript) adds behavior.

**Pros**

- Fastest possible delivery: files on a CDN, no server computation per request.
- Cheapest and most secure to host; there is no application server to attack.
- Excellent SEO and accessibility by default; works without JavaScript.
- No build step required (though one is common).
- Browser features have matured: CSS grid, container queries, custom properties, native modules, Web Components, the `<dialog>` element and View Transitions cover much of what once needed libraries.

**Cons**

- No per-user content without extra pieces (JavaScript calling APIs, or a server).
- Duplicated markup across pages unless templating or a generator is added.
- Hand-written DOM manipulation gets messy as interactivity grows.
- Large sites need a generator (see SSG) to stay maintainable.

**Typical technologies**

- HTML, CSS (plus Sass or PostCSS optionally), vanilla JavaScript or TypeScript.
- Bundlers and tooling: Vite, esbuild, Rollup, Parcel; TypeScript compiler (`tsc`).
- Light libraries: Alpine.js, Stimulus, Lit and other Web Component helpers, htmx (see its own section).
- Hosting: Netlify, Cloudflare Pages, GitHub Pages, S3 plus a CDN, or any web server such as nginx.

**Best for:** marketing sites, documentation, portfolios, blogs, landing pages, prototypes, and apps whose interactivity is modest.

## Server-side rendering (SSR)

The server runs application code on every request, merges data with a template, and returns finished HTML. This is how the web worked from its early days through PHP, Rails, Django and ASP.NET, and it remains the most productive model for many teams.

**How it works:** A request arrives, the server routes it to a handler, queries a database, renders a template, and sends HTML. Form posts and link clicks produce new full-page responses. Optional JavaScript enhances the page.

**Pros**

- Fast first paint: the browser receives ready-to-show HTML.
- Strong SEO and link previews, since crawlers see real content.
- Works on slow devices and poor networks; little JavaScript is needed.
- Secrets, business logic and database access never leave the server.
- One codebase and one language for the whole app in many stacks.
- Mature patterns: sessions, cookie auth, CSRF protection, form handling.

**Cons**

- Every navigation is a network round trip and a server render, so latency depends on server and distance.
- Server load and hosting cost scale with traffic unless caching is added.
- Rich interactions (drag and drop, live updates, instant feedback) need extra JavaScript, which can create two mental models.
- Full-page reloads feel less app-like unless softened by progressive enhancement, Turbo or htmx.
- Offline use is difficult.

**Typical technologies**

- Python: Django templates, Jinja2 with Flask or FastAPI, Mako.
- .NET: ASP.NET Core Razor Pages and MVC with Razor views.
- Go: `html/template` with net/http, chi, Gin or Echo; templ for type-safe templates.
- Other ecosystems: Rails (Ruby), Laravel (PHP), Spring with Thymeleaf (Java), Phoenix (Elixir).
- JavaScript SSR frameworks that also render on the server: Next.js, Nuxt, SvelteKit, Remix / React Router, Astro (see the hybrid section).

**Best for:** content-heavy sites, e-commerce, admin tools and line-of-business apps, internal portals, and anything where SEO and simple operations matter.

## Client-side rendering and single-page apps (CSR / SPA)

The server sends a nearly empty HTML shell plus a JavaScript bundle. The browser runs that code, fetches data from APIs (usually JSON), and builds the interface itself. Navigation happens in JavaScript without full page loads.

**How it works:** The initial response contains a root element and script tags. After the bundle downloads and executes, the app renders, fetches data, and updates the DOM. A client-side router changes the URL and swaps views. The backend becomes a pure API (REST, GraphQL, gRPC-Web, or WebSockets).

**Pros**

- App-like feel: instant transitions, rich state, optimistic updates, drag and drop.
- Clean separation: the backend exposes an API that mobile apps and third parties can reuse too.
- Static hosting of the front end is cheap and scales easily.
- Large ecosystem of components, state libraries and tooling.
- Can be made installable and offline-capable as a progressive web app (PWA) with service workers.

**Cons**

- Slower first load: users wait for the bundle, then for data, before seeing content (a "waterfall").
- SEO and link previews need extra work (prerendering or SSR) since crawlers may see an empty shell.
- Heavy on low-end devices; large bundles hurt INP and battery.
- Complexity: build tooling, state management, routing, auth tokens, API versioning, and duplicated validation.
- Accessibility and browser behavior (back button, focus, scroll position) must be rebuilt by hand.
- Security: all client code is public, so authorization must live on the API.

**Typical technologies**

- Frameworks and libraries: React, Vue, Angular, Svelte, Solid, Preact, Lit.
- Build tools: Vite, webpack, esbuild, Rspack; TypeScript almost universally.
- State and data: Redux, Zustand, Pinia, TanStack Query, RxJS, Apollo.
- Back ends serving the JSON API: FastAPI or Django REST framework (Python), ASP.NET Core minimal APIs or controllers (.NET), net/http with chi, Gin, Echo or Fiber (Go).

**Best for:** dashboards, editors, internal tools behind a login, collaboration and real-time apps, and products that need a shared API for web plus mobile. Less suited to public content that must rank in search.

## Static generation, incremental regeneration and hybrid rendering

Modern frameworks let one app mix rendering strategies per route or even per component, trying to keep the strengths of each model.

### Static site generation (SSG)

Pages are rendered once at build time into HTML files and deployed to a CDN. Data is fetched during the build.

- **Pros:** CDN-speed delivery, low cost, strong SEO, minimal attack surface.
- **Cons:** Rebuilds are needed for content changes; build times grow with page count; personalization requires client-side JavaScript or edge logic.
- **Technologies:** Hugo (Go), Eleventy, Jekyll, Astro, Next.js, Nuxt, Gatsby, MkDocs and Pelican (Python), Statiq (.NET).

### Incremental static regeneration (ISR) and caching

Static pages are regenerated in the background after a time window, or on demand when content changes, so sites avoid full rebuilds. The same idea appears in classic stacks as full-page caching, CDN edge caching, or `stale-while-revalidate` headers.

### Hydration and streaming SSR

The server renders HTML for fast first paint, then the browser downloads JavaScript and "hydrates" the page so it becomes interactive. Streaming SSR sends HTML in chunks as data resolves, so users see the shell early.

- **Pros:** Good SEO and first paint plus rich interactivity; one component model on server and client.
- **Cons:** Pages are doubled up in cost (rendered twice); hydration can block interaction; mismatches between server and client output cause bugs; needs a Node-class runtime on the server.
- **Technologies:** Next.js and Remix / React Router (React), Nuxt (Vue), SvelteKit, SolidStart, Angular SSR, TanStack Start.

### Islands and partial hydration

Most of the page is static or server-rendered HTML; only small interactive "islands" ship JavaScript. Resumable approaches go further by avoiding replay of work on load.

- **Pros:** Very little JavaScript for content-focused sites; framework-agnostic islands are possible.
- **Cons:** Sharing state between islands is harder; less suited to app-like products with a lot of cross-page state.
- **Technologies:** Astro, Fresh (Deno), Qwik, Eleventy with islands plugins, and Blazor and Razor Components in .NET, which mix server pages with interactive components.

### React Server Components and similar models

Components run only on the server and send a serialized result to the client, while selected components run in the browser. This trims client bundles and lets components read data directly, at the price of a more intricate mental model and tooling that is still evolving.

### Edge rendering

SSR runs in lightweight runtimes close to users (Cloudflare Workers, Deno Deploy, Vercel and Netlify edge functions) to cut latency. Trade-offs include limited runtime APIs and the distance between edge code and a central database.

**Best for hybrids:** products that mix public content with interactive areas, such as a commerce site with a static catalog, server-rendered checkout, and a client-driven account dashboard.

## HTML-over-the-wire (htmx, Hotwire, LiveView)

The server stays in charge of rendering, but instead of reloading the whole page, small HTML fragments are fetched and swapped into the current page. The browser gets SPA-like smoothness while the logic remains on the server.

**How it works:** Attributes on HTML elements (for example `hx-get`, `hx-post`, `hx-target` in htmx) trigger requests. The server returns an HTML snippet, and the library replaces part of the DOM. Some variants keep a persistent WebSocket or SignalR connection and push UI diffs to the browser.

**Pros**

- One language and one rendering model; no JSON API and no client-side state store to maintain.
- Tiny JavaScript footprint (htmx is a single small file).
- Works with existing server templates and keeps SEO and progressive enhancement.
- Business logic and validation exist once, on the server.

**Cons**

- Every interaction needs a server round trip; poor connectivity feels sluggish.
- Highly interactive, offline, or local-first features are awkward.
- Persistent-connection variants (Blazor Server, LiveView, Livewire) keep per-user state on the server, which affects memory and scaling, and break when the connection drops.
- Fewer ready-made component libraries than the React and Vue worlds.

**Typical technologies**

- htmx and Alpine.js with any back end; Hotwire (Turbo and Stimulus) with Rails.
- Python: Django or Flask or FastAPI with htmx, plus django-htmx and Jinja2 or Django templates.
- .NET: Razor Pages with htmx, ASP.NET Core with htmx packages, and Blazor Server (a related model that streams UI diffs over SignalR).
- Go: net/http with templ or `html/template` and htmx, a popular pairing; Datastar is a similar newer option.
- Elsewhere: Phoenix LiveView, Laravel Livewire.

**Best for:** CRUD apps, dashboards with moderate interactivity, internal tools, and teams that want to avoid a separate front-end codebase.

## WebAssembly (Wasm)

WebAssembly is a compact binary format that browsers execute at near-native speed in a sandbox. It does not replace JavaScript: Wasm modules are loaded and called by JavaScript, and they reach the DOM and browser APIs through JavaScript glue code (or generated bindings). It is a compilation target for languages such as Rust, C and C++, Go, C#, and Python (via an interpreter compiled to Wasm).

**How it works:** Source code is compiled to a `.wasm` file. The page downloads it, the browser compiles and runs it, and the module exchanges data with JavaScript. Some frameworks ship an entire language runtime (the .NET runtime, a Python interpreter) in Wasm, which makes downloads larger.

**Pros**

- Run existing or non-JavaScript code in the browser: C# components, Go logic, Rust libraries, codecs, game engines, CAD kernels.
- Strong, predictable performance for CPU-heavy work such as image and video processing, simulations, parsing, cryptography.
- Share code (validation, business rules, algorithms) between server and client in one language.
- Sandboxed and portable; Wasm also runs outside browsers (WASI, edge runtimes, plugins).

**Cons**

- Larger downloads and slower startup when a language runtime must be shipped (Blazor WebAssembly and Pyodide are notable examples).
- DOM access goes through JavaScript interop, so UI-heavy work is not faster than JavaScript and can be slower.
- Debugging and tooling are less mature than JavaScript's.
- SEO and first paint are the same problems as any SPA unless combined with prerendering.
- Garbage-collected languages historically needed to bundle their own GC; support for Wasm GC is improving but varies by toolchain.

**Typical technologies by language**

| Language | Wasm options | Notes |
| --- | --- | --- |
| C# / .NET | Blazor WebAssembly, Blazor Web App (WebAssembly render mode), Uno Platform, Avalonia | Ships the .NET runtime; Razor components run in the browser; AOT compilation shrinks work at runtime but grows download size |
| Go | `GOOS=js GOARCH=wasm` with the standard toolchain, TinyGo for small modules; frameworks such as Vugu and Go-app | Standard Go output is multi-megabyte; TinyGo output is much smaller |
| Python | Pyodide, PyScript | Full CPython and scientific stack in the browser; large first download; good for notebooks, teaching, data tools |
| Rust | wasm-bindgen, wasm-pack, Yew, Leptos, Dioxus, Sycamore | Smallest and fastest output; steeper learning curve |
| C / C++ | Emscripten | Used for ports of desktop software, games and codecs |
| TypeScript-like | AssemblyScript | TypeScript-flavored syntax compiled to Wasm |

**Best for:** compute-heavy or specialized browser tools (editors, CAD, audio and video, data analysis), porting existing native code to the web, and teams that want to build a rich client in C#, Rust or Python instead of JavaScript. For ordinary forms and content pages it is usually unnecessary.

## Language and ecosystem guides

Each ecosystem has a natural path for every approach. Pick based on team skills first, then on the app's needs.

### Python

Python is a back-end language: browsers do not run it natively, so it renders HTML on the server, serves APIs, or (rarely) runs in Wasm.

| Approach | Common choices |
| --- | --- |
| SSR | Django (batteries included: ORM, admin, auth, templates), Flask with Jinja2, FastAPI with Jinja2 |
| HTML-over-the-wire | Django, Flask or FastAPI plus htmx; Django Unicorn; Reflex and NiceGUI render UI from Python |
| API for an SPA | FastAPI (typed, async, OpenAPI docs), Django REST framework, Flask, Litestar |
| Static generation | MkDocs, Pelican, Sphinx |
| Wasm | Pyodide, PyScript |
| Servers | Gunicorn or Uvicorn behind nginx; ASGI for async and WebSockets |

**Strengths:** fast development, huge library ecosystem (data, ML), Django's built-in admin and security defaults. **Watch for:** per-process performance is lower than Go or .NET, the GIL limits CPU-bound threading, and async code needs an ASGI-aware stack end to end.

### .NET (C#)

.NET offers the widest range of rendering models from one framework, ASP.NET Core, on Windows, Linux and macOS.

| Approach | Common choices |
| --- | --- |
| SSR | ASP.NET Core MVC with Razor views; Razor Pages (page-focused model) |
| HTML-over-the-wire | Razor Pages or MVC with htmx; Blazor Server (UI diffs over SignalR) |
| Interactive components | Blazor Web App with per-component render modes: static SSR, Interactive Server, Interactive WebAssembly, or Auto |
| API for an SPA | Minimal APIs or controllers, with React, Angular or Vue front ends (project templates and SPA proxy exist) |
| Wasm | Blazor WebAssembly, Uno Platform, Avalonia |
| Servers | Kestrel, usually behind IIS, nginx or a cloud load balancer |

**Strengths:** strong typing across server and client with Blazor, excellent performance, first-class tooling, mature auth (ASP.NET Core Identity, Entra ID), and enterprise support. **Watch for:** Blazor WebAssembly has a heavier first download, Blazor Server needs a persistent connection per user, and the Blazor ecosystem is smaller than React's.

### Go

Go compiles to a single static binary with a built-in production-grade HTTP server, so it suits small, fast services and simple deployments.

| Approach | Common choices |
| --- | --- |
| SSR | `net/http` with `html/template`, or templ (compiled, type-safe templates); routers such as chi, Gin, Echo, Fiber |
| HTML-over-the-wire | The Go plus templ plus htmx combination is widely used |
| API for an SPA | `net/http` (the standard mux supports method and path patterns), chi, Gin, Echo, Fiber; gRPC and Connect for typed APIs |
| Static generation | Hugo |
| Wasm | Standard `GOOS=js GOARCH=wasm`, TinyGo, Go-app, Vugu |
| Servers | The built-in server, often behind a reverse proxy or in a small container |

**Strengths:** low memory use, easy concurrency, fast startup, trivial deployment (one binary, embed static assets with `go:embed`), and a strong standard library. **Watch for:** fewer full-stack batteries than Django or ASP.NET (you assemble auth, sessions, migrations and an ORM or query builder yourself), and a lean template language.

### Standard HTML, CSS, JavaScript and TypeScript

These are the native languages of the browser, so they appear in every approach above, as the whole app or as the client-side layer.

| Layer | Common choices |
| --- | --- |
| Markup and styling | Semantic HTML, CSS (Flexbox, Grid, custom properties, container queries), Tailwind CSS, CSS Modules, Sass |
| Behavior | Vanilla JavaScript or TypeScript, Web Components, Alpine.js, Stimulus |
| UI frameworks | React, Vue, Angular, Svelte, Solid |
| Meta-frameworks (SSR, SSG, hybrid) | Next.js, Nuxt, SvelteKit, Remix / React Router, Astro, Angular SSR, SolidStart |
| Tooling | Vite, esbuild, Rollup, webpack, TypeScript, ESLint, Prettier, Vitest, Playwright |
| Runtimes for server code | Node.js, Deno, Bun |

**Strengths:** the largest ecosystem, one language across client and server if desired, the only way to run code natively in the browser, and best-in-class front-end tooling. **Watch for:** rapid ecosystem churn, large dependency trees, build-tool complexity, and the performance cost of over-sending JavaScript.

### Mixing languages

A common and healthy pattern is a back end in Python, .NET or Go exposing HTML pages or JSON, paired with a thin layer of TypeScript on the front end. Choosing a single-language stack (Node plus TypeScript, or C# plus Blazor) reduces context switching at the cost of locking in that ecosystem.

## Comparison matrix

General tendencies, not guarantees: implementation quality changes every rating below.

| Approach | Where HTML is built | First load | SEO | Interactivity | Server cost | Offline | Complexity |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Static HTML/CSS/JS | Authoring time | Fastest | Excellent | Low (sprinkles) | Lowest | Possible with a service worker | Low |
| SSG | Build time | Very fast | Excellent | Low to medium | Very low | Possible | Low to medium |
| SSR (templates) | Server, per request | Fast | Excellent | Low to medium | Medium | Hard | Low to medium |
| HTML-over-the-wire | Server, per interaction | Fast | Excellent | Medium | Medium | Hard | Low to medium |
| CSR / SPA | Browser | Slower (bundle plus data) | Needs extra work | High | Low (static host plus API) | Good with a PWA | Medium to high |
| Hybrid SSR plus hydration | Server first, then browser | Fast first paint, delayed interactivity | Excellent | High | Medium to high | Possible | High |
| WebAssembly app | Browser (compiled code) | Slowest when a runtime ships | Needs prerendering | High, strong for compute | Low | Good | High |

## Choosing an approach

Start with the simplest model that meets the requirements, and add complexity only where a concrete need appears.

1. **Is the content the same for everyone and rarely changing?** Use static HTML or SSG.
2. **Does it need SEO, fast first paint, and per-user data, with modest interactivity?** Use SSR in your team's language (Django, ASP.NET Core Razor, Go templates), optionally with htmx.
3. **Is it a logged-in, highly interactive product (editor, dashboard, real-time collaboration)?** Use an SPA, or a hybrid framework if public pages also matter.
4. **Does it mix public content and rich app areas?** Use a hybrid framework (Next.js, Nuxt, SvelteKit, Astro) or combine a server-rendered site with an SPA mounted on specific routes.
5. **Do you need heavy computation, existing native code, or a rich client in C#, Rust or Python?** Consider WebAssembly for that part, not necessarily the whole app.
6. **Does the team already know one language well?** Favor the stack that language supports natively; the productivity gain usually outweighs small technical advantages.

### Common pitfalls

- Choosing an SPA for a content site and then spending effort to recover SEO and load speed.
- Shipping a full Wasm runtime for a form-based app.
- Duplicating validation and authorization on the client only; the server must always enforce rules.
- Treating hydration as free: server-rendered pages can still be slow to respond to input.
- Adopting a hybrid framework's full feature set when plain SSR or static output would do.

### Scope note

This page describes general patterns and common tools as of December 2026, written from general knowledge rather than a fresh survey of each project. Framework features, render modes and bundle sizes change quickly, so check current documentation for exact versions and capabilities before committing to a stack.

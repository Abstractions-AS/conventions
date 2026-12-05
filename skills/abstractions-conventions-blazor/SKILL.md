---
name: abstractions-conventions-blazor
description: The conventions of Blazor in an Abstractions repository, a component library or an application alike - render modes (Server, WebAssembly, Auto, prerendering) and trying a change in each, WebAssembly compatibility and trimming in a published app (DynamicallyAccessedMembers on a type that reaches OpenComponent, DynamicDependency, a generated JsonSerializerContext, the trim analyzer), JavaScript as TypeScript modules, styles in Sass compiled by Abstractions.Sass.CIBuild with scoped CSS, the documentation site of a component library, bUnit tests and JavaScript interop tests, and checking a change in a browser with a screenshot tool and a browser-check tool on Playwright with Edge. Use when writing or changing a Razor component, a page, a layout, its styles or scripts, a JavaScript interop, or when something works in one render mode, in Debug or locally and not in another, or in a published app.
---

# Blazor in an Abstractions repository

What a repository with Blazor UI adds to `abstractions-conventions`, whether it is a library of components (with `abstractions-conventions-library`) or an application (with `abstractions-conventions-application`).

## Render modes

- **A component works in every render mode it can run in**: Server, WebAssembly, and Auto, with and without prerendering. A library's components are meant for all of them; an application's in the modes it uses.
- **Prerendering renders a page on the server first**, then again when it becomes interactive. Nothing should change when it does: state that the prerender worked out is given to the browser (`[PersistentState]`), not worked out again, and nothing depends on JavaScript or the browser before the first interactive render (`OnAfterRenderAsync`).
- **Try a change in each render mode it affects** before calling it done, in the documentation site or the application (a switch of render modes, or the host's settings). Server is the one to debug with breakpoints.
- **A circuit or a module can be gone** when a call comes in (a page navigated away, the circuit closed): an interop call that can come late catches `JSDisconnectedException` and `ObjectDisposedException`, and does nothing.
- **And the other way round**: a component's JavaScript module tolerates a call for an instance it has already disposed (it does nothing), and the component's disposal releases its `DotNetObjectReference` in a `finally`, also when the call to the module fails.

## WebAssembly and trimming

- **Code that runs in WebAssembly** uses only what the browser supports: a library declares `<SupportedPlatform Include="browser" />`, and guards an API the browser does not support.
- **A published WebAssembly app is trimmed**, which a Debug build and a local run are not, so code that the trimmer can not follow fails only there: a component whose parameters' setters were trimmed is refused ("declares a parameter … that is not public"), a type looked up by name is gone, JSON loses properties.
- **Keep what is reached dynamically**:
  - a type parameter or a `Type` that reaches `OpenComponent` (or `DynamicComponent`) is annotated as Blazor annotates it: `[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.All)]`, and so is every type parameter that passes it on;
  - a type made with `MakeGenericType` is kept with `[DynamicDependency(DynamicallyAccessedMemberTypes.All, typeof(…<,>))]` where it is made;
  - JSON uses a generated `JsonSerializerContext`, not reflection;
  - the arguments of an interop call are serialized by Blazor, with its own options, not a context of yours: annotate the types passed (`[DynamicallyAccessedMembers(DynamicallyAccessedMemberTypes.PublicProperties)]` on the type, or on the parameter that takes it), or pass JSON already serialized with your context;
  - a registration of a service by a type parameter keeps its constructors (`DynamicallyAccessedMemberTypes.PublicConstructors`).
- **The trim analyzer is on** (`EnableTrimAnalyzer`) for a library's packages and an application's client, and its warnings (IL2xxx) are fixed, not ignored. One that does not apply is suppressed where it is, with `UnconditionalSuppressMessage` and the reason.
- **Something that fails only in a published app** is looked for in a trimmed publish: `dotnet publish -c Release` of the client, and the browser's console.

## Scripts

- **JavaScript is written as TypeScript** in a source folder (`scripts/`), compiled into `wwwroot` by the build with `Microsoft.TypeScript.MSBuild`, without Node, as set by the project's `tsconfig.json` (`rootDir`, `outDir`, `"newLine": "lf"`, source maps with the sources inside). The compiled `.js` is committed (see Generated files in `abstractions-conventions`). Node and a bundler only for npm packages that need bundling, and then the output is built in the pipeline, not committed, with `Abstractions.Build.Npm`: it runs the npm build in `dotnet build` once per build and packs what it wrote, with Node and every npm package pinned and the lock file committed, which its analyzer checks (its skill `abstractions-build-npm` has the settings). Do not write npm targets of your own.
- **A component's script is a module of its own**, collocated (`Component.razor.js`) or in `wwwroot`, that the component imports through `IJSRuntime` (`import`), loads once, and disposes with the component. A library needs no script tag or service registration from the app that uses it.
- **A script does not replace or move what Blazor renders**: Blazor owns its DOM nodes, and a script that changes them breaks the next render. A script changes what is its own (an element it created, an attribute Blazor does not set).

## Styles

- **Styles are Sass**, all of them: compiled by `Abstractions.Sass.CIBuild` (a private reference) from the files that `sassconfig.json` names. No hand-written `.css`, scoped or not, and no `style` attribute where a class can do it. Never edit a compiled `.css`: edit the `.scss` and build.
- **A component's own styles** are scoped CSS: `Component.razor.scss`, compiled to `Component.razor.css`, which the Razor SDK bundles. A library's styles that are not scoped (for its non-Razor components, or its Sass for apps) are its own bundle or Sass files, which its build files give the app.
- **A partial is named without an underscore** (`layout.scss`), and only the files in `sassconfig.json` are compiled.
- **With Bulma**: its elements, helpers and variables first (as `container is-max-desktop`, not a width of our own); a deviation by configuring Bulma's variables, not by overriding its rules; a rule of our own only for what Bulma has no helper for, with a comment saying why. The skills of the Bulma packages (`herreruud-framework-bulma-sass-0-9`, `-1-0`) have Bulma's variables and classes.
- **A site or an application eats its own dog food**: it uses the packages' Sass and build files as any app that installs them does.
- **`wwwroot` holds generated assets** and a few static files (logos); the sources are in `styles/` and `scripts/`, and a generated file is not nested under its source.
- **Client libraries** (CSS, fonts, scripts that are not npm-bundled) are listed in the project's `libman.json`, with their version and files.

## Tests

- **Components are rendered with bUnit 2** (`BunitContext`): their markup, their parameters, their events. bUnit still ships an obsolete `Bunit.TestContext`, so a file that uses MSTest's `TestContext` too needs an alias for it.
- **Pure logic is tested without rendering**: class builders, parsing, the state of a component that can be computed.
- **JavaScript interop is tested by the calls** a component makes on a module stand-in in bUnit's strict mode (`JSInterop.Mode = JSRuntimeMode.Strict`, with `SetupModule`), which is the contract between the component and its script.
- **What only a browser shows** (the keyboard and the focus, Escape, a click outside, CSS that only applies in a browser, interactivity after a prerender) is checked in a browser (below).

## The documentation site of a component library

- **A repository of Blazor components has a documentation site of its own**, besides its documentation library: where the live examples run, where a change is tried in each render mode, and where the browser tools below look. Create it with the repository, or in its restructuring, not when it is first asked for. An application has itself for that, and a repository without Blazor UI only its documentation library, which the shared documentation sites show.
- **What it is**: a host and its WebAssembly client in `site/` (`site/<Product>.Documentation.Host` and `.Host.Client`), on the frame of the documentation system (`Abstractions.Documentation.Host`), registering the repository's documentation library, with the render modes, the variants its components have (themes, versions of a CSS framework, dark mode) and its examples. It is not packed and not deployed: the shared sites show the library.
- **It references the projects**, not the packages, so that a change shows without a release; where the frame depends on the repository's own packages, the repository has a local version (`abstractions-conventions-library`).
- **The frame's browser checks run on it in the pipeline** (`documentation-checks`, the tool `Abstractions.Documentation.Checks`, with `--project` and the host), and its own tools below run on it before a change is handed over.

## Checking a change in a browser

A repository with Blazor UI has two tools in `tools/`, file-based C# apps (`dotnet run tools/<Tool>.cs -- <options>`) on Playwright with the machine's Edge (no browser download):

- **A capture tool** (`Capture-<Site>.cs`): it starts the site (building it, on a port of its own) or uses one by `--url`, takes a screenshot of each page or of the pages it is given, in each variant the site has (themes, versions of a CSS framework, dark mode; each example on its own with `--examples`), into a folder of the temp folder, and lists the browser console's errors and the failed requests, with exit code 1 when there are any. Look at the screenshots: an image shows what a test does not.
- **A check tool** (`Check-<Site>.cs`): scripted checks of what a unit test can not see, run in a browser, as a user does it, in each render mode (and variant) the checks name (`--checks <prefixes>`, `--list`). Each check is something that was seen to work, often a fixed finding, so that it can not come back unnoticed; a fix that a user sees in the browser gets a check.

Rules:

- **Check a change to a page, a component or its styles with the capture tool**, in each variant it affects, before handing it over; run the check tool after a change to what its checks cover.
- **Visual Studio locks the build of a site it runs**: stop it first, or point the tools at it with `--url`.
- **A finding that no page of the site can show gets a test page**: a page in the site's host that is not in its menu, reached by its address.
- **Run the site as it runs**: in Development a local run serves static web assets from the projects; a run of a build output outside Development does not (its CSS comes back empty), so run it in Development, or publish it.

# Component Demo Platform Design

Date: 2026-06-17

## Purpose

Build `web_make` as a component feature demo platform. The project should organize feature demos by category, support mixed technology stacks, and deploy as one static site.

The platform is intended to be a runnable feature lab, not a normal documentation site. Each demo should be easy to find, easy to run, and easy to maintain independently.

## Confirmed Direction

Use a React main platform with multiple isolated demo apps.

- React owns the shell, navigation, routing, search, filters, and common layout.
- React demos render directly inside the shell.
- Vue demos run as independent Vite apps and are embedded through iframe.
- All apps build into one static output for deployment.

This keeps mixed React and Vue dependencies isolated while still giving users one unified website.

## Project Structure

Recommended structure:

```txt
web_make/
  apps/
    shell/
      src/
        app/
        layouts/
        pages/
        features/
          native/
          table/
          form/
    vue-fantable-demo/
      src/
        App.vue
        examples/
    element-plus-demo/
      src/
        App.vue
        examples/
  packages/
    demo-registry/
      src/
        demos.ts
        types.ts
    shared/
      src/
        index.ts
  docs/
    vision.md
    superpowers/
      specs/
```

The first implementation can start small, but the structure should already support multiple demo apps.

## Main Platform Layout

The React shell should use a practical internal-tool layout:

- Header: project name, search, and technology stack filter.
- Sidebar: grouped feature directory.
- Main area: selected demo content.

The shell should prioritize fast navigation and clear categorization. It should feel like a component lab, not a marketing page.

## Demo Categories

Initial category groups:

- Basic capabilities: native browser APIs, upload, drag and drop, clipboard.
- Table capabilities: Vue Fantable, React table demos, virtualized large tables.
- Form capabilities: Element Plus Form, React Hook Form, dynamic forms.
- Business components: dialog flows, step forms, permission-aware buttons.

Categories can evolve, but each demo must belong to one clear group.

## Demo Registry

All menu, route, search, and rendering behavior should come from a registry rather than scattered manual route edits.

Example shape:

```ts
export type DemoKind = 'react' | 'iframe'

export interface DemoMeta {
  id: string
  title: string
  group: string
  category: string
  tech: string[]
  kind: DemoKind
  path?: string
  component?: React.ComponentType
  description: string
}
```

Example entries:

```ts
export const demos = [
  {
    id: 'vue-fantable-basic',
    title: 'Vue Fantable Basic Table',
    group: 'Table Capabilities',
    category: 'table',
    tech: ['Vue', 'Vite', 'vue-fantable'],
    kind: 'iframe',
    path: '/demos/vue-fantable/',
    description: 'Shows basic table configuration, pagination, and interactions.',
  },
  {
    id: 'native-clipboard',
    title: 'Clipboard API',
    group: 'Basic Capabilities',
    category: 'native',
    tech: ['React', 'Native API'],
    kind: 'react',
    component: NativeClipboardDemo,
    description: 'Shows copy, read, and error handling for the browser Clipboard API.',
  },
]
```

The shell uses this registry to generate:

- Sidebar navigation
- Routes
- Search index
- Technology filters
- Demo title, description, and tags
- React vs iframe rendering behavior

## Demo Rendering Rules

React demos:

- Live under `apps/shell/src/features/<category>/<demo>/`.
- Export a `demo.tsx` component.
- Register the component in the demo registry.
- Render directly in the shell main area.

Vue demos:

- Live under `apps/<name>-demo/`.
- Build as independent Vite Vue apps.
- Output to a static route such as `/demos/vue-fantable/`.
- Register an iframe path in the demo registry.
- Render inside a shared iframe wrapper with loading, refresh, and error states.

## Deployment

Development may run multiple dev servers:

```txt
React shell: http://localhost:5173
Vue demo:    http://localhost:5174
```

Production should be one static deployment:

```txt
dist/
  index.html
  assets/
  demos/
    vue-fantable/
      index.html
      assets/
    element-plus/
      index.html
      assets/
```

The React shell iframe paths should point at same-origin static routes:

```tsx
<iframe src="/demos/vue-fantable/" />
```

This gives one deployment, one domain, and isolated demo implementations.

## Maintainability Rules

When adding a React demo:

1. Create a feature folder under `apps/shell/src/features`.
2. Add the demo component and any local data or helper files.
3. Add one entry to the demo registry.
4. Confirm it appears in navigation and routing.

When adding a Vue demo:

1. Create or extend an app under `apps/`.
2. Build it to a stable `/demos/<name>/` path.
3. Add one iframe entry to the demo registry.
4. Confirm it loads correctly inside the shell.

Avoid hardcoding menu items or route lists outside the registry.

## Error Handling

The shell should handle:

- Missing demo entries
- Unknown route
- iframe loading state
- iframe load failure or blocked content
- Empty search results

Each state should be visible and recoverable, with a simple path back to the demo directory.

## Testing

Initial verification should include:

- Type checking
- Build for all apps
- Registry shape validation
- Shell navigation smoke test
- iframe demo load smoke test

As the platform grows, add focused tests around registry routing and demo rendering.

## First Implementation Scope

The first build should include:

- React shell app
- Shared demo registry package
- Sidebar grouped by registry data
- Demo route rendering
- One React native API starter demo
- One Vue iframe starter demo
- Static build layout that supports `/demos/<name>/`

This is enough to prove the architecture without overbuilding.

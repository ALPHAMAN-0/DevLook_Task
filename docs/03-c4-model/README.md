# C4 model: architecture diagrams

The C4 model shows a software architecture as maps at different zoom levels, from the whole system down to its code. These pages are the single source for the diagrams. The [arc42 pages](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The deployable parts (here: one static single-page app) and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the single-page app | Developers |
| 4 | [Code](04-code.md) | Classes or entities of one component. Not applicable to this app. | Developers |
| + | [Deployment](05-deployment.md) | Where the app is built and hosted | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

The app has no data store. Its content is held in constants inside the component files ([ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md)).

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram holds about 15 to 20 elements at most.
5. The names are the same on every level, in arc42, in the ADRs and in the RTM. The names list is in the [container page](02-container.md).
6. Only what exists in the code or config is drawn. An arrow that is platform behaviour (for example the browser loading the bundle) is marked `(inferred)` in its page's table.

**Evidence:** `mobile version/src/App.jsx`, `mobile version/src/main.jsx`, `mobile version/src/components/`, `.github/workflows/deploy.yml`

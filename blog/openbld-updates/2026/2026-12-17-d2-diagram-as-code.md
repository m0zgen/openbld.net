---
slug: d2-diagrams-as-code
title: "↗ D2: Diagrams as Code - Creating Architecture Diagrams from the Terminal"
date: 2026-12-17
authors: [sysadminkz]
keywords: [d2, diagrams, architecture, devops, cli, diagrams-as-code]
tags: [d2, devops, sysadmin, architecture, 2026]
description: "A practical guide to creating, styling, versioning, and exporting architecture diagrams using D2 directly from the terminal."
image: images/d2-diagram-as-code.webp
---

![D2 Diagrams as Code](images/d2-diagram-as-code.webp)

Architecture diagrams are an important part of software engineering, infrastructure management, and technical documentation.

However, manually maintaining diagrams can become time-consuming, especially when the underlying architecture is constantly evolving.

D2 provides a different approach: describe your architecture in code and let the rendering engine generate the diagram.

{/* truncate */}

## What is D2?

[D2](https://d2lang.com/) is an open-source declarative diagramming language written in Go.

Instead of manually positioning blocks and drawing connections, you describe components, relationships, containers, and styles in a text file.

D2 takes care of rendering the diagram.

This approach is commonly known as **Diagrams as Code**.

## Why Diagrams as Code?

For software engineers and infrastructure administrators, text-based diagrams offer several advantages:

- Architecture diagrams can be stored in Git.
- Changes can be reviewed alongside source code.
- Diagrams can be generated automatically.
- Styling can be reused across multiple diagrams.
- Documentation can evolve together with the software.
- Diagrams can be exported into different formats.

Instead of maintaining separate graphical project files, architecture becomes another version-controlled part of the project.

## Installing D2

On macOS, D2 can be installed using Homebrew:

```bash
brew install d2
```

Check the installed version:

```bash
d2 --version
```

For other operating systems, follow the official installation instructions:

https://d2lang.com/

## Creating your first diagram

Create a file named `architecture.d2`:

```d2
direction: down

client: "DNS Client"
resolver: "DNS Resolver"
upstream: "Upstream DNS"

client -> resolver
resolver -> upstream
```

Generate an SVG image:

```bash
d2 architecture.d2 architecture.svg
```

Or export the diagram as PNG:

```bash
d2 architecture.d2 architecture.png
```

The diagram source remains a simple text file that can be edited with any text editor.

## Containers and relationships

D2 allows related components to be grouped into containers.

```d2
direction: down

client: "DoH / DoT Client"

engine: "DNS Engine" {
  router: "Policy Router"
  filter: "DNS Filtering"
  cache: "DNS Cache"

  router -> filter
  filter -> cache
}

upstream: "Upstream DNS"

client -> engine.router
engine.cache -> upstream
```

Containers are especially useful when describing applications, microservices, network infrastructure, and internal software architecture.

## Adding styles

Individual components can be customized using colors, borders, fonts, and dimensions.

```d2
engine: "DNS Security Engine" {
  width: 320
  height: 100

  style: {
    fill: "#071614"
    stroke: "#0D9488"
    stroke-width: 2
    font-color: "#F1F5F9"
    font-size: 24
    border-radius: 12
  }
}
```

Styles can also be organized into reusable classes.

```d2
classes: {
  component: {
    style: {
      fill: "#111827"
      stroke: "#64748B"
      font-color: "#FFFFFF"
      border-radius: 12
    }
  }
}

resolver: "DNS Resolver" {
  class: component
}

cache: "DNS Cache" {
  class: component
}
```

This helps maintain consistent visual styling across complex diagrams.

## Creating dark diagrams

D2 provides built-in themes, including dark themes.

```bash
d2 --theme 200 architecture.d2 architecture.svg
```

A custom black canvas can also be defined directly in the diagram:

```d2
style.fill: "#000000"
```

Dark backgrounds work particularly well for technical presentations, architecture illustrations, and engineering blog posts.

## Grid Layout

Not every diagram needs explicit connections between components.

Grid Layout is useful for creating symmetrical architecture diagrams, comparison layouts, and visual summaries.

```d2
grid-columns: 4
grid-gap: 20

ric: "RIC"
hagezi: "HaGeZi"
oisd: "OISD"
usern: "userN"
```

This creates a row of four components without requiring individual connections.

Nested grids can be used to construct more complex visual layouts.

## Adding a diagram title

A title can be positioned above the diagram using a text shape:

```d2
title: "DNS Architecture" {
  shape: text
  near: top-center

  style: {
    font-size: 42
    bold: true
    font-color: "#FFFFFF"
  }
}
```

For grid-based layouts, transparent rectangles with centered labels are another useful approach.

```d2
heading: "DNS Architecture" {
  shape: rectangle
  label.near: center-center
  height: 65

  style: {
    fill: transparent
    stroke-width: 0
    font-size: 42
    bold: true
  }
}
```

## Watch Mode

D2 provides a watch mode for interactive development.

```bash
d2 --watch architecture.d2 architecture.svg
```

The diagram is automatically regenerated whenever the source file changes.

This makes experimenting with architecture, colors, and layouts much more convenient.

## Exporting diagrams for documentation

SVG is a good choice for technical documentation because vector graphics remain sharp at different display sizes.

```bash
d2 --theme 200 --pad 40 architecture.d2 architecture.svg
```

For presentations and social media, PNG is also useful:

```bash
d2 --theme 200 --pad 40 --scale 2 architecture.d2 architecture.png
```

## Exporting to WebP

WebP is a convenient format for websites and blogs.

Install the WebP command-line tools:

```bash
brew install webp
```

Convert the generated PNG to lossless WebP:

```bash
cwebp -lossless -z 9 architecture.png -o architecture.webp
```

For technical diagrams, lossless compression helps preserve small text, thin lines, and sharp edges.

## Real-world example: zBLD MPE

I recently used D2 to visualize the architectural evolution of zBLD, the DNS security engine behind OpenBLD.net.

The diagram illustrates the transition from multiple independent DNS engine instances to a single Multi-Policy Engine (MPE).

![zBLD Multi-Policy Engine Architecture](images/openbld-mpe.webp)

The architecture includes:

- Multiple independent DNS policies.
- SNI-based policy routing.
- Isolated cache namespaces.
- Shared DNS infrastructure.

The diagram source can evolve together with the architecture without requiring manual graphical redesign.

Learn more about the experiment:

* [OpenBLD.net - Experiments](/docs/category/experiments/)

## Keeping architecture in Git

A simple project structure might look like this:

```text
docs/
└── architecture/
    ├── dns-engine.d2
    ├── dns-engine.svg
    ├── mpe.d2
    └── mpe.svg
```

The `.d2` files become the source of truth for the diagrams.

Generated images can be published with the documentation or regenerated as part of a CI/CD workflow.

## Conclusion

D2 makes architecture documentation part of the engineering workflow.

Describe the system, commit the source, render the diagram, and update it as the architecture evolves.

For infrastructure engineers, system administrators, DevOps specialists, and software developers, this is a practical alternative to manually maintaining graphical diagrams.

**Describe. Version. Render. Repeat.**

## Useful links

- [D2 Official Website](https://d2lang.com/)
- [D2 GitHub Repository](https://github.com/terrastruct/d2)
- [D2 Documentation](https://d2lang.com/tour/)
- [D2 Playground](https://play.d2lang.com/)
- [OpenBLD.net](https://openbld.net/)

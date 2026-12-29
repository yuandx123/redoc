<div align="center">

  **[What's new in Redoc 3.x](https://redocly.com/redoc-ce) · [Migration guide](https://redocly.com/docs/redoc/config-migration)**

# Redoc

### Generate beautiful API reference documentation from OpenAPI, AsyncAPI, GraphQL, and gRPC definitions.

[![npm](https://img.shields.io/npm/v/redoc.svg)](https://www.npmjs.com/package/redoc)
[![npm downloads](https://img.shields.io/npm/dm/redoc.svg)](https://www.npmjs.com/package/redoc)
[![License](https://img.shields.io/npm/l/redoc.svg)](./LICENSE)
[![jsDelivr](https://data.jsdelivr.com/v1/package/npm/redoc/badge)](https://www.jsdelivr.com/package/npm/redoc)

</div>

Redoc is an open-source documentation renderer for API definitions. It turns your API description into a responsive, navigable reference that can be embedded in an existing website or generated as a standalone HTML file.

<img alt="Redoc three-panel documentation layout" src="./images/redoc-layouts.gif">

## Contents

- [Why Redoc](#why-redoc)
- [Live demo](#live-demo)
- [Get started](#get-started)
  - [Generate a static HTML file](#1-generate-a-static-html-file)
  - [Embed Redoc in an HTML page](#2-embed-redoc-in-an-html-page)
  - [Use Redoc with React](#3-use-redoc-with-react)
- [Features](#features)
- [Configuration and extensions](#configuration-and-extensions)
- [Examples](#examples)
- [Documentation and resources](#documentation-and-resources)
- [Redoc Community Edition and hosted Redoc](#redoc-community-edition-and-hosted-redoc)
- [Showcase](#showcase)
- [Releases](#releases)
- [Telemetry](#telemetry)
- [Development](#development)

## Why Redoc

Redoc presents API reference material in a three-panel layout:

- **Navigation:** searchable table of contents and API navigation.
- **Documentation:** descriptions, schemas, parameters, and operations.
- **Examples:** request and response payload examples.

The responsive layout keeps navigation and content synchronized as readers explore an API.

## Live demo

Try Redoc in the [online demo](https://redocly.github.io/redoc/). It loads the Redocly Cafe API by default. To preview your own definition, enter its URL and select **TRY IT**.

## Get started

Choose the integration that best fits your project. For more deployment options, see the [deployment documentation](https://redocly.com/docs/redoc/v3.x/deployment/intro).

### 1. Generate a static HTML file

The quickest way to create a shareable documentation page is with the [Redocly CLI](https://github.com/Redocly/redocly-cli/):

```bash
npx @redocly/cli build-docs openapi.yaml
```

By default, the command writes `redoc-static.html` to the current directory. Open that file in a browser or publish it with your static site.

Redocly CLI also provides API linting, bundling, and other tools for an API development workflow. See the [CLI documentation](https://redocly.com/docs/cli).

### 2. Embed Redoc in an HTML page

Add the custom element and the Redoc standalone bundle to your page:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>API reference</title>
  </head>
  <body>
    <redoc spec-url="https://example.com/openapi.yaml"></redoc>
    <script
      type="module"
      src="https://cdn.redoc.ly/redoc/v3.x/bundles/redoc.standalone.js"
    ></script>
  </body>
</html>
```

Replace `spec-url` with the URL of your API definition. Depending on the definition format and hosting setup, it can point to an OpenAPI document, an AsyncAPI document, a GraphQL schema, or a gRPC proto file.

For a locally installed bundle, custom configuration, and deployment details, see the [HTML deployment guide](https://redocly.com/docs/redoc/v3.x/deployment/html).

### 3. Use Redoc with React

Install Redoc and its peer dependencies in your React application, then render the standalone component:

```tsx
import { RedocStandalone } from 'redoc';

export function ApiReference() {
  return <RedocStandalone specUrl="https://example.com/openapi.yaml" />;
}
```

See the [React deployment guide](https://redocly.com/docs/redoc/v3.x/deployment/react) for configuration and integration details.

## Features

- Responsive three-panel layout with synchronized menu and content scrolling.
- OpenAPI 3.2, 3.1, 3.0, and Swagger 2.0 support.
- AsyncAPI 3.x and GraphQL SDL support, with format detection.
- gRPC proto2 and proto3 support.
- MCP (Model Context Protocol) server documentation through the [`x-mcp` extension](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-mcp).
- Built-in search.
- **Copy**, **Open in ChatGPT**, and **Open in Claude** actions on documentation pages.
- Dark mode and theming through [CSS variables](https://redocly.com/docs/platform/branding/css-variables).
- API introduction content in the side menu.
- High-level navigation groups through the [`x-tagGroups` extension](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-tag-groups).
- React integration.
- Code samples through the `x-codeSamples` extension.

## Configuration and extensions

Redoc can be customized to fit your API and documentation site. Browse the [configuration reference](https://redocly.com/docs/redoc/v3.x/config) for the available options.

Redoc also recognizes OpenAPI specification extensions for additional documentation behavior:

| Extension | Purpose |
| --- | --- |
| [`x-logo`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions) | Specify the API logo. |
| [`x-traitTag`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-trait-tag) | Mark tags that describe shared traits such as pagination or rate limits. |
| [`x-codeSamples`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-code-samples) | Add code samples to operations. |
| [`x-badges`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-badges) | Add badges to operations. |
| [`x-enumDescriptions`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-enum-descriptions) | Document individual enum values. |
| [`x-examples`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-examples) | Provide JSON request examples. |
| [`x-nullable`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-nullable) | Mark a schema parameter as nullable. |
| [`x-displayName`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-display-name) | Set a human-friendly menu category name. |
| [`x-tagGroups`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-tag-groups) | Group tags in the side menu. |
| [`x-mcp`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-mcp) | Document MCP servers, tools, and capabilities. |
| [`x-servers`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions) | Specify alternative API servers. |
| [`x-additionalPropertiesName`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions/x-additional-properties-name) | Give additional property keys a descriptive name. |
| [`x-summary`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions) | Customize the summary text shown for a response. |
| [`x-explicitMappingOnly`](https://redocly.com/docs/platform/content/api-docs/openapi-extensions) | Show descriptive property names for mapped objects. |

For extension syntax and compatibility details, follow the linked reference pages.

## Examples

The [`examples/` directory](./examples/) contains runnable, copy-ready projects for common integrations, including plain HTML, React, Next.js, Vue, Svelte, Angular, Express, NestJS, FastAPI, ASP.NET Core, Spring Boot, Laravel, Java, Go, Rust, PHP, and Python.

Each example includes its own instructions. The examples are built and smoke-tested against the local Redoc build on pull requests. See the [examples guide](./examples/README.md) for the full matrix, test contract, and instructions for adding an example.

Two integrations are documented rather than copied as standalone projects:

- [Docker](./examples/docker/) — use the official `redocly/redoc` image.
- [CLI](./examples/cli/) — generate a self-contained HTML file with `redocly build-docs`.

## Documentation and resources

- [Redoc documentation](https://redocly.com/docs/redoc/v3.x) — detailed reference for the Community Edition.
- [Deployment overview](https://redocly.com/docs/redoc/v3.x/deployment/intro) — choose an integration method.
- [Configuration reference](https://redocly.com/docs/redoc/v3.x/config) — customize the renderer.
- [Redocly CLI](https://redocly.com/docs/cli) — lint, bundle, and build API documentation.
- [Build docs command](https://redocly.com/docs/cli/commands/build-docs/) — generate static HTML.
- [Realm and Reunite](https://redocly.com/docs/platform) — hosted documentation platform.

## Redoc Community Edition and hosted Redoc

This repository contains **Redoc Community Edition**, the open-source documentation renderer.

Redocly also offers a hosted Redoc product with additional capabilities, including support for specifications such as SOAP, a Try-it panel (Replay), automated code samples, a mock server, feedback widgets, role-based access control, full customization, and linting. Learn more on the [Redocly website](https://redocly.com/redoc).

## Showcase

A selection of API documentation sites built with Redocly tools:

- [Rebilly](https://www.rebilly.com/catalog/all)
- [Docker Engine](https://docs.docker.com/reference/api/engine/version/v1.56/)
- [Zuora](https://developer.zuora.com/v1-api-reference/api)
- [Discourse](https://docs.discourse.org)
- [APIs.guru](https://apis.guru/api-doc/)
- [BoxKnight](https://www.docs.boxknight.com/)
- [Quaderno API](https://developers.quaderno.io/api)

Pull requests adding other public examples are welcome.

## Releases

The README and documentation for older major versions are maintained on their respective branches:

- [Redoc 1.x](https://github.com/Redocly/redoc/tree/v1.x)
- [Redoc 2.x](https://github.com/Redocly/redoc/tree/v2.x)

Redoc 2.x and 3.x releases are published to npm and available from the Redocly CDN:

- **Pinned release:** use a version-specific URL, for example:
  - Redoc 2.0.0: `https://cdn.redoc.ly/redoc/v2.0.0/bundles/redoc.standalone.js`
  - Redoc 3.0.0: `https://cdn.redoc.ly/redoc/v3.0.0/bundles/redoc.standalone.js`
- **Latest 3.x release:** `https://cdn.redoc.ly/redoc/v3.x/bundles/redoc.standalone.js`
- **Latest release:** `https://cdn.redoc.ly/redoc/latest/bundles/redoc.standalone.js`

The legacy 1.x GitHub Pages CDN is deprecated:

- Pinned release: `https://rebilly.github.io/ReDoc/releases/v1.2.0/redoc.min.js`
- 1.x release line: `https://rebilly.github.io/ReDoc/releases/v1.x.x/redoc.min.js`
- Latest 1.x: `https://rebilly.github.io/ReDoc/releases/latest/redoc.min.js`

## Telemetry

Redoc collects anonymous usage and performance data to help prioritize development. It does not send API definition content or personal information.

To opt out, set `disable-telemetry="true"` on the `<redoc>` element or `disableTelemetry: true` in the configuration options. See the [telemetry documentation](https://redocly.com/docs/redoc/v3.x/telemetry) for details.

## Development

Contributions are welcome. Before making changes, read the repository's [contribution guidelines](./.github/CONTRIBUTING.md) and use the scripts in `package.json` to run checks and tests.

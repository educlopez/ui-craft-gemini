# UI Craft for Gemini CLI

![UI Craft](assets/icon.svg)

29 UI design skills and local MCP tools for layout, typography, accessibility, motion, and anti-slop review.

Requires Node.js 20+ and npm/npx for the local MCP server. No API key is required by ui-craft. Gemini authentication and usage are separate.

## Install

From the dedicated public distribution repository:

```sh
gemini extensions install https://github.com/educlopez/ui-craft-gemini
```

For a local package check, use `gemini extensions install /absolute/path/to/this/directory` instead. Review Gemini's consent prompt. Do not install alongside another ui-craft skills/MCP installation without resolving duplicates first.

Includes 29 native skills and an exact-version local stdio MCP launcher. MCP skill export is disabled to avoid duplicate native skills. No hooks, agents, policy overrides, or credentials are bundled. Nothing is installed by the builder.

## Update

`gemini extensions update ui-craft` updates this Git-backed extension. Source-repository commits are not distributed until this dedicated repository is rebuilt and updated. Review any renewed consent prompt.

Source: https://github.com/educlopez/ui-craft
Website: https://ui-craft.smoothui.dev
Privacy: [PRIVACY.md](PRIVACY.md)
License: [MIT](LICENSE)

This package is generated. Make changes in the source repository and rebuild; do not hand-edit a distribution copy.

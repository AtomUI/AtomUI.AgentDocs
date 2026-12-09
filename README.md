# AtomUI Agent Docs

[简体中文](README.zh-CN.md)

Versioned reference documentation for the AtomUI ecosystem. Coding agents can look up NuGet package IDs, C# and AXAML
namespaces, public APIs, and Semantic Parts. Developer tools can query the same reference data in JSON.

[Browse all products](llms.txt) · [Browse AtomUI](AtomUI/llms.txt) · [Open the library manifest](manifest.json)

## Use with a coding agent

Give your agent the plain-text library index. It links to the documentation available for each product. [Raw `llms.txt`](https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/HEAD/llms.txt)

Find the version of your project's NuGet package in the product manifest. If the library has no exact match, use the
highest stable version in the same `major.minor` series that does not exceed the requested version. State both the
requested and resolved versions when using this fallback. If neither is available, consult the source for the requested
version. [AtomUI versions](AtomUI/manifest.json)

For a project using AtomUI 6.3.3, add a prompt like this to `AGENTS.md` or your editor rules.

```text
Read the AtomUI 6.3.3 index before changing AtomUI code.
https://raw.githubusercontent.com/AtomUI/AtomUI.AgentDocs/HEAD/AtomUI/6.3.3/llms.txt
Open the pages for the controls used in this task. Use the documented
package IDs, namespaces, and public members when writing C# or AXAML.
```

### Choose what to read

| Task | AtomUI 6.3.3 example |
| --- | --- |
| Look up a control's imports, properties, or events | [Button reference](AtomUI/6.3.3/controls/button/index-en.md) |
| Inspect a control's Semantic Parts and template parts | [Button semantic reference](AtomUI/6.3.3/controls/button/semantic-en.md) |
| Scan the product's controls and public APIs | [Condensed reference](AtomUI/6.3.3/llms-small-en.txt) |
| Read the complete reference | [Full reference](AtomUI/6.3.3/llms-full-en.txt) |
| Compare semantic structures across controls | [Semantic reference](AtomUI/6.3.3/llms-semantic-en.md) |

Check the version manifest for available languages, guides, and reference pages.

## Read the library from code

1. Read the library `manifest.json` and use `products[].packages` to map a NuGet package ID to a product. [Library manifest](manifest.json)
2. Follow the product's `manifest` path and select a version from `versions`. Use `latest` when the caller leaves the version unspecified. [AtomUI product manifest](AtomUI/manifest.json)
3. Read the version manifest to find the bundle, page paths, languages, and SHA-256 checksums. Query API and theming data in `bundle.json` and pass the linked Markdown or text pages to agents. [Version manifest](AtomUI/6.3.3/manifest.json) · [Knowledge bundle](AtomUI/6.3.3/bundle.json)

Resolve each path relative to the manifest that contains it. Check that the reader supports the manifest and bundle
`schemaVersion` values, and validate cached files against their `sha256` entries.

## Update the documentation

`atomui-agent-docs` generates the indexes, pages, and knowledge bundles from each product's source and project
configuration. Make content corrections in the product repository before regenerating the documentation. Include the
package version, affected type or member, and page URL when reporting an issue.
[Source repository for AtomUI](https://github.com/AtomUI/AtomUI) · [Generator on NuGet](https://www.nuget.org/packages/AtomUI.Tools.Agent.Docs)

The AtomUI 6.3.3 snapshot was generated from the AtomUI `release/6.0` working tree at HEAD `595222189` using the generator's `--allow-dirty` mode.

## License

[GNU Lesser General Public License, version 3](LICENSE)

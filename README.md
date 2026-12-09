# Design System to Markdown

**A tool for turning design-system information into structured, readable, versionable Markdown documentation.**

Design-system knowledge is often distributed across design files, component libraries, token definitions, and written guidelines. This project aims to make that information easier to inspect, search, review, version, and reuse by generating Markdown from supported design-system sources.

The goal is not merely to export a list of colors. It is to preserve hierarchy, naming, relationships, and meaning as faithfully as the source data allows.

## Intended capabilities

- Document tokens such as color, typography, spacing, sizing, radius, elevation, and breakpoints.
- Describe component families, variants, properties, states, and usage guidance.
- Capture naming conventions, semantic roles, and theme relationships.
- Generate Markdown suitable for Git repositories, documentation sites, code review, and AI-assisted workflows.
- Compare generated documentation across revisions.
- Support repeatable exports rather than manual copy-and-paste.

## Workflow

1. **Connect or import:** choose a supported source and grant only the required access.
2. **Inspect:** identify tokens, components, variants, relationships, and metadata.
3. **Normalize:** map source information into a documented intermediate representation.
4. **Generate:** produce readable Markdown with stable headings, tables, links, and examples where supported.
5. **Review:** let users inspect and correct generated output.
6. **Update:** regenerate documentation and make meaningful changes easy to compare.

## Principles

- **Fidelity:** never silently invent missing token values or component behavior.
- **Traceability:** preserve source names and references where available.
- **Readable output:** generated files should work in ordinary GitHub repositories.
- **Determinism:** equivalent input should produce stable output where possible.
- **Extensibility:** support additional source adapters and output profiles without coupling the whole tool to one provider.
- **Human review:** generated documentation is inspectable output, not unquestionable truth.

## Scope boundaries

The tool can document information available from supported inputs. It cannot reliably infer undocumented design intent, hidden interaction behavior, or implementation details from a screenshot alone. Each connector must state which fields it can read and what may be omitted.

## Current status

**Concept and technical planning.** Supported sources, Figma integration details, output schema, and implementation language will be established through prototypes.

## Initial roadmap

1. Define a canonical documentation model.
2. Specify and prototype the first input source and its permission model.
3. Implement token extraction and Markdown generation.
4. Add component and variant documentation.
5. Add deterministic output, diff-friendly formatting, and validation.
6. Expand source adapters and export profiles.

## Contributing

Useful early contributions include source-format research, Markdown information architecture, schema design, test fixtures, and adapter prototypes.

## License

See [LICENSE](LICENSE).

# Changelog

## [v0.1.2](https://github.com/runapi-ai/vidu-mcp/releases/tag/v0.1.2) - 2026-11-30

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.
- Withhold unreleased Vidu generation metadata until a callable contract is published.


## [v0.1.1](https://github.com/runapi-ai/vidu-mcp/releases/tag/v0.1.1) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.1.0](https://github.com/runapi-ai/vidu-mcp/releases/tag/v0.1.0) - 2026-10-15

### Added
- Add Vidu Q4 image-to-video and reference-to-video creation and task retrieval.

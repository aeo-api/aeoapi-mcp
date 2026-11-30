---
name: aeoapi-visibility
description: Compare brand visibility and citations in recorded AI search answers.
---

# Visibility

Use a connected AEO API MCP client with a Bearer API key. Discover the tools available to that key with `tools/list`.

Resolve the brand with `list_brands`. Use `query_visibility` with `brand_id`, `start_at` and `end_at`. Compare like periods and sources. To explain gaps, read `get_citation_gaps` for the same brand. Label missing measurements and report the period alongside each result.

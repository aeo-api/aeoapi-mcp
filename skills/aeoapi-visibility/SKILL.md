---
name: aeoapi-visibility
description: Compare brand visibility and citations in recorded AI search answers.
---

# Visibility

Connect to AEO API with OAuth or a Bearer API key. Use `tools/list` to see which tools your connection can use.

Resolve the brand with `list_brands`. Use `query_visibility` with `brand_id`, `start_at` and `end_at`. Compare like periods and sources. To explain gaps, read `get_citation_gaps` for the same brand. Label missing measurements and report the period alongside each result.

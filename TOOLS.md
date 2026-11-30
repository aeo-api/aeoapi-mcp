# Hosted tools

The catalog contains 4 documentation tools and 57 account and brand reads. Use `tools/list` on your connection for the available tools, optional filters and exact input types.

| Tool | Purpose | Required arguments |
| --- | --- | --- |
| `list_endpoints` | List public AEO API v2 operations with optional resource tag and keyword filters. Scopes and plans are listed across variants. Use get_endpoint for exact requirements. | None |
| `get_endpoint` | Read a public AEO API v2 operation with schemas, variants, errors and a curl example. Pass an operation ID or the method and templated path. | `operationId` or both `method` and `path` |
| `search_docs` | Search AEO API integration guides and endpoint documentation by keyword. Use get_doc for guide hits or get_endpoint for endpoint hits. | `query` |
| `get_doc` | Read a customer guide by doc id. Use next_offset to continue reading the Markdown. | `id` |
| `list_brands` | List brands or discover categories. | None |
| `list_prompts` | List prompt library or private prompts. | None |
| `get_job` | Read collection or common asynchronous job. | `id` |
| `query_visibility` | Read comparable visibility metrics. | `brand_id`, `end_at`, `start_at` |
| `query_prompts` | Read prompt metrics and answer evidence. | `brand_id`, `end_at`, `start_at` |
| `get_audit` | Read audit job and findings. | `id` |
| `get_recommendations` | Read diagnosis and recommended actions. | `brand_id` |
| `get_optimization` | Read optimization review and execution state. | `id` |
| `query_attribution` | Read observed or modeled revenue attribution. | `brand_id`, `end_at`, `start_at` |
| `get_account` | Read account, limits and source availability. | None |
| `get_usage` | Read metering and remaining quotas. | None |
| `get_brand_profile` | Read the brand profile. | `brand_id` |
| `suggest_brand_profile` | Read suggested brand profile details. | `brand_id` |
| `suggest_buyer_questions` | Find suggested buyer questions for a brand. | `brand_id` |
| `get_brand_prompt_coverage` | Read prompt coverage for a brand. | `brand_id` |
| `export_brand_prompts` | Read a brand’s prompt export. | `brand_id` |
| `get_brand_prompt_metadata` | Read details for one brand prompt. | `brand_id`, `prompt_id` |
| `get_content_generation` | Read a saved generation for a draft. | `brand_id`, `draft_id`, `generation_id` |
| `lookup_brand_keywords` | Look up keywords by brand, market and dataset. | `brand_id`, `country`, `dataset_id`, `keywords`, `language` |
| `get_brand_content_voice` | Read a brand’s writing preferences. | `brand_id` |
| `list_brand_content_drafts` | List a brand’s content drafts. | `brand_id` |
| `get_brand_content_draft` | Read one content draft. | `brand_id`, `draft_id` |
| `list_brand_content_events` | List content activity for a brand. | `brand_id` |
| `get_analytics_dashboard` | Read a brand’s analytics dashboard. | `brand_id` |
| `get_citation_analytics` | Read a section of citation analytics. | `brand_id`, `section` |
| `get_page_experience` | Read page experience measurements for a URL. | `brand_id`, `url` |
| `get_url_impact` | Read URL impact for a brand. | `brand_id` |
| `get_recommendation_board` | Read the brand’s recommendation board. | `brand_id` |
| `get_managed_prompt_set` | Read the brand’s managed prompt set. | `brand_id` |
| `get_managed_estimate` | Read a saved estimate by its fingerprint. | `fingerprint` |
| `list_managed_runs` | List managed runs for a brand. | `brand_id` |
| `get_managed_run` | Read a managed run by ID. | `run_id` |
| `get_managed_schedule` | Read the brand’s managed run schedule. | `brand_id` |
| `get_analyst_action` | Read a saved action for a brand. | `action_id`, `brand_id` |
| `get_analyst_run` | Read an existing analyst run by ID. | `run_id` |
| `list_topics` | List topics for a brand. | `brand_id` |
| `suggest_topic_prompts` | Find prompt suggestions for a topic. | `brand_id`, `query` |
| `get_report` | Read a brand report. | `brand_id` |
| `compare_reports` | Compare reports for two months. | `brand_id`, `from_month`, `to_month` |
| `get_report_rollup` | Read the workspace report summary. | None |
| `get_brand_perception` | Read how answers describe a brand. | `brand_id` |
| `get_citation_inventory` | List cited sources for a brand. | `brand_id` |
| `get_citation_gaps` | Read citation gaps for a brand. | `brand_id` |
| `get_missing_brand_sources` | Read cited sources in saved answers that omit a brand. | `brand_id` |
| `get_analyst_outcome_report` | Read the baseline and measured follow-up for a client action. | `action_id`, `brand_id` |
| `get_topic_fields` | Read the fields configured for topics. | `brand_id` |
| `get_citation_fields` | Read the fields configured for citations. | `brand_id` |
| `get_prompt_fields` | Read the fields configured for prompts. | `brand_id` |
| `list_prompt_checks` | List saved prompt checks. | `brand_id` |
| `get_prompt_check` | Read a saved prompt check. | `brand_id`, `check_id` |
| `get_tracked_prompt_history` | Read the history of a tracked prompt. | `brand_id`, `prompt_id` |
| `get_bing_connection` | Read the brand’s Bing connection status. | `brand_id` |
| `get_bing_insights` | Read Bing insights for a brand. | `brand_id` |
| `get_search_performance` | Read search performance for a brand and date range. | `brand_id`, `end`, `start` |
| `get_simulation_run` | Read a simulation run and its saved results. | `run_id` |
| `get_answer_accuracy` | Read an answer accuracy check. | `run_id` |
| `get_draft_accuracy` | Read a draft accuracy check. | `run_id` |

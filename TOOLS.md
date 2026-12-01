# Hosted tools

Use `tools/list` to see the tools on your connection, their required fields and optional filters.

## Free public audit

Connect to `https://api.aeoapi.dev/mcp/public` without an account or key to see these two tools. Both are also available with OAuth or an API key. They use no account credits.

| Tool | Required fields | What you get |
| --- | --- | --- |
| `start_public_audit` | `domain` (a public website domain, such as `example.com`) | The audit status, `id`, `access_token` and `poll_after_seconds`. Keep the ID and token together. |
| `get_public_audit` | `id` and `access_token` from the start call | The current status and, when the status is `completed`, the report in `structuredContent.data.report`. |

- Each internet address can start 3 new audits per rolling hour. IPv6 addresses on the same /64 network share this limit.
- If a domain has a completed report from the last 30 days, you get the saved report for free, even when a limit blocks new audits.
- The website, API and MCP share a daily cap on new paid audits.
- Anyone with the ID and token can read the report for 24 hours from submission. Wait at least 3 seconds between reads with the same token. Follow the delay in `poll_after_seconds`.

## OAuth connections

OAuth connections have the same tools as API keys with the same permissions, except for the 32 write tools below. These include tools that delete, archive, cancel or revoke, create report share links, import data or change many records at once.

| Action | Tools unavailable with OAuth |
| --- | --- |
| Archive, cancel or delete | `archive_draft`, `archive_prompt`, `cancel_audit`, `cancel_collection`, `cancel_managed_run`, `delete_topic`, `request_prompt_deletion` |
| Share reports | `create_report_share_link`, `revoke_report_share_link` |
| Import or update groups of records | `estimate_managed_batch`, `import_prompts`, `ingest_attribution`, `review_competitor_suggestions`, `save_prompt_set`, `start_managed_batch`, `update_prompt_batch` |
| Save evidence | `save_access_logs_evidence`, `save_accuracy_facts_evidence`, `save_keyword_dataset_evidence`, `save_prepublish_competitors_evidence`, `save_prepublish_prompts_evidence`, `save_traffic_evidence`, `save_verified_facts_evidence` |
| Remove evidence | `remove_asset_document_evidence`, `remove_citation_review_evidence`, `remove_impact_target_evidence`, `remove_keyword_dataset_evidence`, `remove_passage_document_evidence`, `remove_prepublish_snapshot_evidence` |
| Manage draft artifacts or a connection | `claim_draft_artifact`, `record_draft_artifact`, `refresh_bing_connection` |

## Documentation and data tools

The account catalog contains 4 documentation tools and 57 data tools. Your plan, role and permissions determine which data tools you can use.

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

## Write tools

Keys with write permissions can use up to 115 account write tools. OAuth connections can use up to 83. Each account write tool needs `confirm`. Send `confirm: false` first: the reply describes the target, the fields and, for paid work, the cost, and nothing changes. Send the same fields with `confirm: true` to apply the change. Give each change an `idempotency_key` so a retry is never applied twice. Tools marked destructive archive, cancel, delete, revoke or replace something.

| Tool | What it does | Required fields | Spends credits | Destructive |
| --- | --- | --- | --- | --- |
| `act_on_optimization` | Act on optimization. | `body.brand_id`, `body.max_units`, `body.recommendation_ids`, `body.target_url` | Yes | No |
| `approve_analyst_action` | Approve analyst action. | `body.action_id`, `body.brand_id`, `body.decision`, `body.max_credits` | Yes | No |
| `approve_draft` | Approve draft. | `body.content_sha256`, `body.expected_revision`, `brand_id`, `draft_id` | No | No |
| `archive_draft` | Archive draft. | `body.expected_revision`, `brand_id`, `draft_id` | No | Yes |
| `archive_prompt` | Archive prompt. | `body.prompt_id`, `if_match` | No | Yes |
| `build_prompts` | Build prompts. | `body.category_ids`, `body.count`, `body.intent`, `body.market`, `body.max_units`, `body.template_id` | Yes | No |
| `cancel_audit` | Cancel audit. | `run_id` | No | Yes |
| `cancel_collection` | Cancel collection. | `run_id` | No | Yes |
| `cancel_managed_run` | Cancel managed run. | `run_id` | No | Yes |
| `claim_draft_artifact` | Claim draft artifact. | `body.expected_destination_revision`, `body.expected_destination_sha256`, `body.expected_revision`, `body.operation`, `body.target_id`, `brand_id`, `draft_id` | No | Yes |
| `claim_draft_delivery` | Claim draft delivery. | `body.claim_id`, `body.expected_revision`, `body.handoff_id`, `brand_id`, `draft_id` | No | No |
| `create_analyst_action` | Create analyst action. | `body.analyst_run_id`, `body.brand_id`, `body.finding_id`, `body.kind` | No | No |
| `create_brand` | Create brand. | `body.name`, `body.domains`, `body.category_ids`, `body.markets` | No | No |
| `create_draft` | Create draft. | `brand_id`, `draft_id` | No | No |
| `create_prompt` | Create prompt. | `body.category_ids`, `body.intent`, `body.market`, `body.text` | Yes | No |
| `create_report_share_link` | Create report share link. | `body.brand_id`, `body.month` | No | No |
| `decide_optimization` | Decide optimization. | None | Yes | No |
| `delete_topic` | Delete topic. | `body.brand_id`, `body.expected_revision`, `body.topic_id` | No | Yes |
| `estimate_ai_search_topics` | Estimate ai search topics. | `body.brand_id`, `body.category_id`, `body.market`, `body.period` | No | No |
| `estimate_audit` | Estimate audit. | `body.brand_id`, `body.max_pages`, `body.max_units`, `body.types`, `body.urls` | No | No |
| `estimate_check_answer_accuracy` | Estimate check answer accuracy. | `body.brand_id`, `body.observation_ids` | No | No |
| `estimate_check_draft_accuracy` | Estimate check draft accuracy. | `body.brand_id`, `body.draft_id`, `body.draft_revision` | No | No |
| `estimate_cited_page_labelling` | Estimate cited page labelling. | `body.brand_id`, `body.max_credits_per_run` | No | No |
| `estimate_cited_page_sweep` | Estimate cited page sweep. | `body.brand_id`, `body.max_credits_per_run` | No | No |
| `estimate_collect` | Estimate collect. | `body.brand_id`, `body.market`, `body.prompt_ids`, `body.sources` | Yes | No |
| `estimate_editorial_generation` | Estimate editorial generation. | `body.brand_id`, `body.draft_id` | No | No |
| `estimate_managed` | Estimate managed. | `body.brand_id`, `body.market` | No | No |
| `estimate_managed_batch` | Estimate managed batch. | `body.items` | No | No |
| `estimate_passage_overlap` | Estimate passage overlap. | `body.brand_id`, `body.content_items`, `body.questions`, `body.simulation_options` | No | No |
| `estimate_prepublish_review` | Estimate prepublish review. | `body.brand_id`, `body.draft_revision`, `body.prompt_set_revision`, `body.simulation_options` | No | No |
| `estimate_prompt_suggestions` | Estimate prompt suggestions. | `body.brand_id`, `body.category_ids`, `body.intents`, `body.market` | No | No |
| `estimate_query_fanout_coverage` | Estimate query fanout coverage. | `body.brand_id`, `body.prompt_id`, `body.prompt_set_revision`, `body.simulation_options` | No | No |
| `estimate_retrieval_benchmark` | Estimate retrieval benchmark. | `body.brand_id`, `body.draft_revision`, `body.prompt_ids`, `body.prompt_set_revision`, `body.simulation_options` | No | No |
| `estimate_retrieval_regression` | Estimate retrieval regression. | `body.brand_id`, `body.production_revision`, `body.prompt_ids`, `body.prompt_set_revision`, `body.simulation_options`, `body.staging_revision` | No | No |
| `estimate_retrieval_win_rate` | Estimate retrieval win rate. | `body.brand_id`, `body.competitor_corpus_revision`, `body.draft_revision`, `body.prompt_ids`, `body.prompt_set_revision` | No | No |
| `estimate_verify_answer_claims` | Estimate verify answer claims. | `body.brand_id`, `body.observation_id`, `body.simulation_options` | No | No |
| `generate_prompts` | Generate prompts. | `body.category_ids`, `body.count`, `body.intents`, `body.market`, `body.max_units` | Yes | No |
| `hand_off_draft` | Hand off draft. | `body.content_sha256`, `body.destination`, `body.expected_revision`, `brand_id`, `draft_id` | No | No |
| `import_prompts` | Import prompts. | `body.brand_id`, `body.format` | No | No |
| `ingest_attribution` | Ingest attribution. | `body.events`, `body.max_units` | Yes | No |
| `pause_draft_artifacts` | Pause draft artifacts. | `body.expected_revision`, `body.reason`, `brand_id`, `draft_id` | No | No |
| `preview_conversation_prompts` | Preview conversation prompts. | `body.brand_id`, `body.conversations` | No | No |
| `preview_editorial_action` | Preview editorial action. | `body.brand_id`, `body.item_id`, `body.sections`, `body.title` | No | No |
| `preview_local_prompts` | Preview local prompts. | `body.category_ids`, `body.count`, `body.intent`, `body.location_id`, `body.market`, `body.max_units`, `body.template_id` | Yes | No |
| `record_draft_artifact` | Record draft artifact. | `body.claim_id`, `body.content_sha256`, `body.destination_revision`, `body.expected_revision`, `body.target_id`, `brand_id`, `draft_id` | No | Yes |
| `record_draft_failure` | Record draft failure. | `body.expected_revision`, `body.handoff_id`, `body.reason`, `brand_id`, `draft_id` | No | No |
| `record_draft_publication` | Record draft publication. | `body.expected_revision`, `body.handoff_id`, `body.published_at`, `body.published_url`, `body.publisher_reference`, `brand_id`, `draft_id` | No | No |
| `refresh_bing_connection` | Refresh bing connection. | `body.action`, `brand_id` | No | No |
| `remove_asset_document_evidence` | Remove asset document evidence. | `brand_id`, `evidence_key`, `expected_revision` | No | Yes |
| `remove_citation_review_evidence` | Remove citation review evidence. | `brand_id`, `evidence_key` | No | Yes |
| `remove_impact_target_evidence` | Remove impact target evidence. | `brand_id`, `evidence_key` | No | Yes |
| `remove_keyword_dataset_evidence` | Remove keyword dataset evidence. | `brand_id`, `evidence_key`, `source_revision` | No | Yes |
| `remove_passage_document_evidence` | Remove passage document evidence. | `brand_id`, `evidence_key`, `expected_revision` | No | Yes |
| `remove_prepublish_snapshot_evidence` | Remove prepublish snapshot evidence. | `brand_id`, `evidence_key` | No | Yes |
| `request_draft_changes` | Request draft changes. | `body.expected_revision`, `body.note`, `brand_id`, `draft_id` | No | No |
| `request_prompt_deletion` | Request prompt deletion. | `body.prompt_id`, `body.reason`, `if_match` | No | Yes |
| `review_competitor_suggestions` | Review competitor suggestions. | `body.action`, `body.suggestion_ids`, `brand_id` | No | Yes |
| `revoke_report_share_link` | Revoke report share link. | `body.brand_id`, `body.share_id` | No | Yes |
| `save_access_logs_evidence` | Save access logs evidence. | `body.url`, `body.day`, `body.kind`, `body.source_revision`, `body.permission`, `body.permission_expires_at`, `body.coverage`, `body.rows`, `brand_id`, `evidence_key` | No | No |
| `save_accuracy_facts_evidence` | Save accuracy facts evidence. | `body.facts`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `body.text`, `body.url`, `brand_id`, `evidence_key` | No | No |
| `save_asset_document_evidence` | Save asset document evidence. | `body.allow_display`, `body.allow_index`, `body.asset_type`, `body.mime_type`, `body.origin`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `body.sha256`, `body.url`, `brand_id`, `evidence_key` | No | No |
| `save_citation_review_evidence` | Save citation review evidence. | `body.checked_at`, `body.evidence_reference`, `body.expires_at`, `brand_id`, `evidence_key` | No | No |
| `save_impact_target_evidence` | Save impact target evidence. | `body.label`, `body.started_on`, `brand_id`, `evidence_key` | No | No |
| `save_keyword_dataset_evidence` | Save keyword dataset evidence. | `body.source_revision`, `body.rights_basis`, `body.rights_reference`, `body.rights_expires_at`, `brand_id`, `evidence_key` | No | No |
| `save_page_experience_evidence` | Save page experience evidence. | `body.url`, `body.period_start`, `body.period_end`, `body.p75`, `brand_id`, `evidence_key` | No | No |
| `save_passage_document_evidence` | Save passage document evidence. | `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `body.text`, `body.url`, `brand_id`, `evidence_key` | No | No |
| `save_prepublish_capture_evidence` | Save prepublish capture evidence. | `body.capture`, `body.captured_at`, `body.consent`, `body.draft_revision`, `body.language`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `body.url`, `body.variant`, `body.viewport`, `brand_id`, `evidence_key` | No | No |
| `save_prepublish_competitors_evidence` | Save prepublish competitors evidence. | `body.pages`, `body.permitted_uses`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `brand_id`, `evidence_key` | No | No |
| `save_prepublish_draft_evidence` | Save prepublish draft evidence. | `body.page`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `brand_id`, `evidence_key` | No | No |
| `save_prepublish_prompts_evidence` | Save prepublish prompts evidence. | `body.questions`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `brand_id`, `evidence_key` | No | No |
| `save_prompt_set` | Save prompt set. | `body.prompts`, `brand_id` | No | Yes |
| `save_topic` | Save topic. | `body.brand_id`, `body.name`, `body.prompt_ids`, `body.topic_id` | No | No |
| `save_traffic_evidence` | Save traffic evidence. | `body.rows`, `brand_id`, `evidence_key` | No | No |
| `save_verified_facts_evidence` | Save verified facts evidence. | `body.facts`, `body.rights_basis`, `body.rights_expire_at`, `body.rights_reference`, `body.text`, `body.url`, `brand_id`, `evidence_key` | No | No |
| `start_ai_search_topics` | Start ai search topics. | `body.brand_id`, `body.estimate_id`, `body.max_units` | Yes | No |
| `start_asset_readability` | Start asset readability. | `body.assets`, `body.brand_id`, `body.questions` | No | No |
| `start_audit` | Start audit. | `body.brand_id`, `body.max_pages`, `body.max_units`, `body.types`, `body.urls` | Yes | No |
| `start_brave_submit` | Start brave submit. | `body.brand_id`, `body.url` | No | No |
| `start_check_answer_accuracy` | Start check answer accuracy. | `body.brand_id`, `body.estimate_id`, `body.max_units` | Yes | No |
| `start_check_draft_accuracy` | Start check draft accuracy. | `body.brand_id`, `body.estimate_id`, `body.max_units` | Yes | No |
| `start_citation_check` | Start citation check. | `body.brand_id`, `body.max_pages`, `body.max_units`, `body.types`, `body.urls` | Yes | No |
| `start_cited_page_labelling` | Start cited page labelling. | `body.brand_id`, `body.estimate_id`, `body.max_units` | Yes | No |
| `start_cited_page_sweep` | Start cited page sweep. | `body.brand_id`, `body.estimate_id`, `body.max_units` | Yes | No |
| `start_collect` | Start collect. | `body.brand_id`, `body.market`, `body.max_units`, `body.prompt_ids`, `body.sources` | Yes | No |
| `start_comparison_evidence_gaps` | Start comparison evidence gaps. | `body.as_of`, `body.brand_id`, `body.claims`, `body.competitor_corpus_revision`, `body.competitor_id`, `body.draft_revision`, `body.prompt_set_revision`, `body.question_id` | No | No |
| `start_context_position_test` | Start context position test. | `body.brand_id`, `body.review_run_id`, `body.subquery_id`, `body.target_fact`, `body.target_passage_id`, `body.token_budget` | No | No |
| `start_editorial_generation` | Start editorial generation. | `body.brand_id`, `body.draft_id`, `body.expected_revision`, `body.max_units`, `body.quote_id` | Yes | No |
| `start_explain_visibility_change` | Start explain visibility change. | `body.brand_id`, `body.from_month`, `body.to_month` | No | No |
| `start_managed` | Start managed. | `body.brand_id`, `body.estimate_fingerprint`, `body.prompt_set_revision` | Yes | No |
| `start_managed_batch` | Start managed batch. | `body.items`, `body.max_total_credits` | Yes | No |
| `start_page_refresh` | Start page refresh. | `body.brand_id`, `body.url` | No | No |
| `start_passage_overlap` | Start passage overlap. | None | No | No |
| `start_persona_geo_divergence` | Start persona geo divergence. | `body.brand_id`, `body.draft_revision`, `body.markets`, `body.personas`, `body.prompt_set_revision`, `body.subquery_id` | No | No |
| `start_prepublish_review` | Start prepublish review. | None | No | No |
| `start_query_fanout_coverage` | Start query fanout coverage. | None | No | No |
| `start_retrieval_benchmark` | Start retrieval benchmark. | None | No | No |
| `start_retrieval_regression` | Start retrieval regression. | None | No | No |
| `start_retrieval_win_rate` | Start retrieval win rate. | `body.brand_id`, `body.competitor_corpus_revision`, `body.draft_revision`, `body.estimate_id`, `body.max_units`, `body.prompt_ids`, `body.prompt_set_revision` | Yes | No |
| `start_verify_answer_claims` | Start verify answer claims. | None | No | No |
| `submit_draft` | Submit draft. | `body.expected_revision`, `brand_id`, `draft_id` | No | No |
| `update_answer_accuracy_schedule` | Update answer accuracy schedule. | `brand_id` | No | No |
| `update_brand` | Update brand. | `brand_id`, `if_match` | No | Yes |
| `update_brand_profile` | Update brand profile. | `brand_id`, `if_match` | No | No |
| `update_brand_voice` | Update brand voice. | `body.audience`, `body.expected_revision`, `body.language`, `body.tone`, `brand_id` | No | No |
| `update_citation_fields` | Update citation fields. | `body.brand_id`, `body.command`, `body.mutation_id` | No | Yes |
| `update_cited_page_sweep_schedule` | Update cited page sweep schedule. | `body.max_credits_per_run`, `brand_id` | Yes | No |
| `update_collection_schedule` | Update collection schedule. | `body.schedules`, `brand_id` | No | No |
| `update_draft` | Update draft. | `body.expected_revision`, `body.title`, `body.body`, `brand_id`, `draft_id` | No | No |
| `update_managed_schedule` | Update managed schedule. | `brand_id` | No | No |
| `update_prompt` | Update prompt. | `body.prompt_id`, `if_match` | No | Yes |
| `update_prompt_batch` | Update prompt batch. | `body.brand_id`, `body.edits` | No | Yes |
| `update_prompt_fields` | Update prompt fields. | `body.brand_id`, `body.command`, `body.mutation_id` | No | Yes |
| `update_prompt_metadata` | Update prompt metadata. | `body.brand_id`, `body.prompt_id`, `if_match` | No | No |
| `update_recommendation_board` | Update recommendation board. | `body.brand_id`, `body.edits` | No | Yes |
| `update_topic_fields` | Update topic fields. | `body.brand_id`, `body.command`, `body.mutation_id` | No | Yes |

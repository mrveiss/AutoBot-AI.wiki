> **Generated** from [`autobot-frontend/src/types/generated/api.ts`](https://github.com/mrveiss/AutoBot-AI/blob/5f0dafb881e2573087d9e17ba129006636a2617b/autobot-frontend/src/types/generated/api.ts) at `5f0dafb881e2`. Edit the source, not this page -- the next merge to main overwrites any change here.

# API
2363 paths, generated from the backend's OpenAPI schema.

## /api/a2a

- `/api/a2a/agent-card`
- `/api/a2a/agent-card/signed`
- `/api/a2a/capabilities`
- `/api/a2a/capabilities/verify`
- `/api/a2a/stats`
- `/api/a2a/tasks`
- `/api/a2a/tasks/{task_id}`
- `/api/a2a/tasks/{task_id}/stream`
- `/api/a2a/tasks/{task_id}/trace`
- `/api/a2a/trust`
- `/api/a2a/trust-legacy`
- `/api/a2a/trust/grant`
- `/api/a2a/trust/{peer_id}`
- `/api/a2a/trust/{peer_id}/audit`

## /api/adapters

- `/api/adapters/`
- `/api/adapters/agent/{agent_id}/override`
- `/api/adapters/ollama/pull`
- `/api/adapters/{adapter_type}/models`
- `/api/adapters/{adapter_type}/test`

## /api/admin

- `/api/admin/access-control/cleanup`
- `/api/admin/access-control/endpoint/{endpoint}`
- `/api/admin/access-control/metrics`
- `/api/admin/access-control/user/{username}`
- `/api/admin/env-copies-cleanup`
- `/api/admin/env-copies-cleanup/requests`
- `/api/admin/event-logs`
- `/api/admin/feature-flags/endpoint/{endpoint}`
- `/api/admin/feature-flags/enforcement-mode`
- `/api/admin/feature-flags/status`
- `/api/admin/field-seal/reseal-requests`
- `/api/admin/field-seal/sites`
- `/api/admin/knowledge-wipe`
- `/api/admin/knowledge-wipe/requests`
- `/api/admin/log-env-override-purge/requests`
- `/api/admin/log-env-override-purge/scan`
- `/api/admin/oauth-bundle-strip`
- `/api/admin/oauth-bundle-strip/requests`
- `/api/admin/org-tier-column`
- `/api/admin/org-tier-column/requests`
- `/api/admin/orphan-storage`
- `/api/admin/orphan-storage/deletion-requests`
- `/api/admin/orphans`
- `/api/admin/orphans/repair`
- `/api/admin/ownerless-chat-sessions`
- `/api/admin/ownerless-chat-sessions/requests`
- `/api/admin/person-links/push-failures`
- `/api/admin/pricing/refresh`
- `/api/admin/pricing/status`
- `/api/admin/pricing/{provider}/{model}`
- `/api/admin/provider-keys/env-keys`
- `/api/admin/provider-keys/migration-requests`
- `/api/admin/retention-policies`
- `/api/admin/retention-policies/{policy_type}`
- `/api/admin/retention-settings`
- `/api/admin/schedulers`
- `/api/admin/schedulers/{name}`
- `/api/admin/secret-duplicates`
- `/api/admin/secret-duplicates/requests`
- `/api/admin/voice/bundle/{user_id}`

## /api/advanced

- `/api/advanced/dashboard`
- `/api/advanced/insights`
- `/api/advanced/maintenance`
- `/api/advanced/maintenance/category/{category}`
- `/api/advanced/maintenance/summary`
- `/api/advanced/optimization`
- `/api/advanced/optimization/quick-wins`
- `/api/advanced/optimization/type/{resource_type}`
- `/api/advanced/report`
- `/api/advanced/report/executive`
- `/api/advanced/trends`

## /api/advanced-control

- `/api/advanced-control/`
- `/api/advanced-control/streaming/capabilities`
- `/api/advanced-control/streaming/create`
- `/api/advanced-control/streaming/sessions`
- `/api/advanced-control/streaming/{session_id}`
- `/api/advanced-control/system/emergency-stop`
- `/api/advanced-control/system/health`
- `/api/advanced-control/system/status`
- `/api/advanced-control/takeover/active`
- `/api/advanced-control/takeover/pending`
- `/api/advanced-control/takeover/request`
- `/api/advanced-control/takeover/sessions/{session_id}/action`
- `/api/advanced-control/takeover/sessions/{session_id}/complete`
- `/api/advanced-control/takeover/sessions/{session_id}/pause`
- `/api/advanced-control/takeover/sessions/{session_id}/resume`
- `/api/advanced-control/takeover/status`
- `/api/advanced-control/takeover/{request_id}/approve`

## /api/advanced-workflow

- `/api/advanced-workflow/analytics`
- `/api/advanced-workflow/generate_intelligent`
- `/api/advanced-workflow/intelligence/{workflow_id}`
- `/api/advanced-workflow/templates`
- `/api/advanced-workflow/templates/{template_id}/execute`

## /api/agent

- `/api/agent/agents/available`
- `/api/agent/agents/status`
- `/api/agent/command_approval`
- `/api/agent/development/analyze`
- `/api/agent/execute_command`
- `/api/agent/goal`
- `/api/agent/goal/orchestrated`
- `/api/agent/health/detailed`
- `/api/agent/multi-agent/coordinate`
- `/api/agent/pause`
- `/api/agent/research/comprehensive`
- `/api/agent/resume`

## /api/agent-diary

- `/api/agent-diary/summary`
- `/api/agent-diary/{agent_name}/entries`
- `/api/agent-diary/{agent_name}/search`

## /api/agent-terminal

- `/api/agent-terminal/`
- `/api/agent-terminal/commands/{command_id}`
- `/api/agent-terminal/execute`
- `/api/agent-terminal/host-selection`
- `/api/agent-terminal/host-selection/request`
- `/api/agent-terminal/host-selection/{request_id}`
- `/api/agent-terminal/host-selection/{request_id}/cancel`
- `/api/agent-terminal/host-selection/{request_id}/select`
- `/api/agent-terminal/sessions`
- `/api/agent-terminal/sessions/{session_id}`
- `/api/agent-terminal/sessions/{session_id}/approve`
- `/api/agent-terminal/sessions/{session_id}/interrupt`
- `/api/agent-terminal/sessions/{session_id}/resume`
- `/api/agent-terminal/tasks/{task_id}/answer`
- `/api/agent-terminal/tasks/{task_id}/steer`
- `/api/agent-terminal/tools/approve/{approval_id}`

## /api/agent_config

- `/api/agent_config/agents`
- `/api/agent_config/agents/all`
- `/api/agent_config/agents/specialized`
- `/api/agent_config/agents/specialized/{agent_id}`
- `/api/agent_config/agents/usage`
- `/api/agent_config/agents/{agent_id}`
- `/api/agent_config/agents/{agent_id}/disable`
- `/api/agent_config/agents/{agent_id}/enable`
- `/api/agent_config/agents/{agent_id}/health`
- `/api/agent_config/agents/{agent_id}/model`
- `/api/agent_config/status/overview`

## /api/agents

- `/api/agents/delegations/{delegation_id}/escalate`
- `/api/agents/delegations/{delegation_id}/status`
- `/api/agents/org`
- `/api/agents/presence`
- `/api/agents/status`
- `/api/agents/{agent_id}/activity`
- `/api/agents/{agent_id}/chain`
- `/api/agents/{agent_id}/delegations`
- `/api/agents/{agent_id}/knowledge-export`
- `/api/agents/{agent_id}/knowledge-import`
- `/api/agents/{agent_id}/learned-strategies`
- `/api/agents/{agent_id}/org`
- `/api/agents/{agent_id}/org/role-defaults`
- `/api/agents/{agent_id}/outcomes`
- `/api/agents/{agent_id}/processes`
- `/api/agents/{agent_id}/reports`
- `/api/agents/{agent_id}/reset-learning`
- `/api/agents/{agent_id}/rollback-strategy`
- `/api/agents/{manager_id}/delegate`

## /api/ai-stack

- `/api/ai-stack`
- `/api/ai-stack/agents`
- `/api/ai-stack/chat`
- `/api/ai-stack/classification/classify`
- `/api/ai-stack/development/analyze-speedup`
- `/api/ai-stack/development/search-code`
- `/api/ai-stack/knowledge/extract`
- `/api/ai-stack/knowledge/search`
- `/api/ai-stack/knowledge/system`
- `/api/ai-stack/legacy/rag-search`
- `/api/ai-stack/orchestrate/multi-agent-query`
- `/api/ai-stack/rag/analyze-documents`
- `/api/ai-stack/rag/query`
- `/api/ai-stack/rag/reformulate`
- `/api/ai-stack/research/comprehensive`
- `/api/ai-stack/research/web`

## /api/analytics

- `/api/analytics/agents/agents/comparison`
- `/api/analytics/agents/agents/performance`
- `/api/analytics/agents/agents/performance/{agent_id}`
- `/api/analytics/agents/agents/recommendations`
- `/api/analytics/agents/agents/tasks/complete`
- `/api/analytics/agents/agents/tasks/recent`
- `/api/analytics/agents/agents/tasks/start`
- `/api/analytics/agents/agents/trends`
- `/api/analytics/agents/agents/types`
- `/api/analytics/agents/agents/{agent_id}/history`
- `/api/analytics/agents/comparison`
- `/api/analytics/agents/performance`
- `/api/analytics/agents/performance/{agent_id}`
- `/api/analytics/agents/recommendations`
- `/api/analytics/agents/tasks/complete`
- `/api/analytics/agents/tasks/recent`
- `/api/analytics/agents/tasks/start`
- `/api/analytics/agents/trends`
- `/api/analytics/agents/types`
- `/api/analytics/agents/{agent_id}/history`
- `/api/analytics/behavior/behavior/engagement`
- `/api/analytics/behavior/behavior/events/recent`
- `/api/analytics/behavior/behavior/features`
- `/api/analytics/behavior/behavior/features/comparison`
- `/api/analytics/behavior/behavior/journey/{session_id}`
- `/api/analytics/behavior/behavior/stats/daily`
- `/api/analytics/behavior/behavior/stats/heatmap`
- `/api/analytics/behavior/behavior/stats/peak`
- `/api/analytics/behavior/behavior/summary`
- `/api/analytics/behavior/behavior/track`
- `/api/analytics/behavior/engagement`
- `/api/analytics/behavior/events/recent`
- `/api/analytics/behavior/features`
- `/api/analytics/behavior/features/comparison`
- `/api/analytics/behavior/journey/{session_id}`
- `/api/analytics/behavior/stats/daily`
- `/api/analytics/behavior/stats/heatmap`
- `/api/analytics/behavior/stats/peak`
- `/api/analytics/behavior/summary`
- `/api/analytics/behavior/track`
- `/api/analytics/bug-prediction/analyze`
- `/api/analytics/bug-prediction/cached`
- `/api/analytics/bug-prediction/factors`
- `/api/analytics/bug-prediction/file/{file_path}`
- `/api/analytics/bug-prediction/heatmap`
- `/api/analytics/bug-prediction/high-risk`
- `/api/analytics/bug-prediction/record-bug`
- `/api/analytics/bug-prediction/status/{task_id}`
- `/api/analytics/bug-prediction/summary`
- `/api/analytics/bug-prediction/tasks/clear-stuck`
- `/api/analytics/bug-prediction/trends`
- `/api/analytics/code/analyze/communication-chains`
- `/api/analytics/code/communication-chains`
- `/api/analytics/code/index`
- `/api/analytics/code/metrics/quality-score`
- `/api/analytics/code/quality-metrics`
- `/api/analytics/code/status`
- `/api/analytics/codebase/analytics/call-graph`
- `/api/analytics/codebase/analytics/charts`
- `/api/analytics/codebase/analytics/dependencies`
- `/api/analytics/codebase/analytics/dependencies/analyze`
- `/api/analytics/codebase/analytics/dependencies/cached`
- `/api/analytics/codebase/analytics/dependencies/status/{task_id}`
- `/api/analytics/codebase/analytics/dependencies/tasks/clear-stuck`
- `/api/analytics/codebase/analytics/import-tree`
- `/api/analytics/codebase/analytics/import-tree/analyze`
- `/api/analytics/codebase/analytics/import-tree/cached`
- `/api/analytics/codebase/analytics/import-tree/status/{task_id}`
- `/api/analytics/codebase/analytics/import-tree/tasks/clear-stuck`
- `/api/analytics/codebase/api-calls`
- `/api/analytics/codebase/api-endpoints`
- `/api/analytics/codebase/cache`
- `/api/analytics/codebase/config-duplicates`
- `/api/analytics/codebase/cross-language/analyze`
- `/api/analytics/codebase/cross-language/api-mismatches`
- `/api/analytics/codebase/cross-language/clear-cache`
- `/api/analytics/codebase/cross-language/dto-mismatches`
- `/api/analytics/codebase/cross-language/patterns`
- `/api/analytics/codebase/cross-language/semantic-matches`
- `/api/analytics/codebase/cross-language/summary`
- `/api/analytics/codebase/cross-language/validation-duplications`
- `/api/analytics/codebase/declarations`
- `/api/analytics/codebase/duplicates`
- `/api/analytics/codebase/duplicates/analyze`
- `/api/analytics/codebase/duplicates/cached`
- `/api/analytics/codebase/duplicates/status/{task_id}`
- `/api/analytics/codebase/duplicates/tasks/clear-stuck`
- `/api/analytics/codebase/embedding-stats`
- `/api/analytics/codebase/embedding-stats/reset`
- `/api/analytics/codebase/endpoint-analysis`
- `/api/analytics/codebase/endpoint-coverage`
- `/api/analytics/codebase/env-analysis`
- `/api/analytics/codebase/env-analysis/default-model`
- `/api/analytics/codebase/env-analysis/export`
- `/api/analytics/codebase/env-recommendations`
- `/api/analytics/codebase/hardcodes`
- `/api/analytics/codebase/impact`
- `/api/analytics/codebase/index`
- `/api/analytics/codebase/index/cancel`
- `/api/analytics/codebase/index/current`
- `/api/analytics/codebase/index/queue`
- `/api/analytics/codebase/index/queue/{source_id}`
- `/api/analytics/codebase/index/run-state`
- `/api/analytics/codebase/index/status/{task_id}`
- `/api/analytics/codebase/missing-endpoints`
- `/api/analytics/codebase/orphaned-endpoints`
- `/api/analytics/codebase/ownership/analysis`
- `/api/analytics/codebase/ownership/expertise`
- `/api/analytics/codebase/ownership/knowledge-gaps`
- `/api/analytics/codebase/patterns/analyze`
- `/api/analytics/codebase/patterns/cached-patterns`
- `/api/analytics/codebase/patterns/cached-summary`
- `/api/analytics/codebase/patterns/complexity-hotspots`
- `/api/analytics/codebase/patterns/duplicates`
- `/api/analytics/codebase/patterns/refactoring-suggestions`
- `/api/analytics/codebase/patterns/regex-opportunities`
- `/api/analytics/codebase/patterns/report`
- `/api/analytics/codebase/patterns/result/{task_id}`
- `/api/analytics/codebase/patterns/similar`
- `/api/analytics/codebase/patterns/status/{task_id}`
- `/api/analytics/codebase/patterns/storage/clear`
- `/api/analytics/codebase/patterns/storage/stats`
- `/api/analytics/codebase/patterns/summary`
- `/api/analytics/codebase/patterns/summary/analyze`
- `/api/analytics/codebase/patterns/summary/status/{task_id}`
- `/api/analytics/codebase/patterns/summary/tasks/clear-stuck`
- `/api/analytics/codebase/patterns/task/{task_id}`
- `/api/analytics/codebase/patterns/tasks`
- `/api/analytics/codebase/patterns/tasks/clear-all`
- `/api/analytics/codebase/patterns/tasks/clear-stuck`
- `/api/analytics/codebase/problems`
- `/api/analytics/codebase/refresh-endpoint-cache`
- `/api/analytics/codebase/report`
- `/api/analytics/codebase/sources`
- `/api/analytics/codebase/sources/summary`
- `/api/analytics/codebase/sources/{source_id}`
- `/api/analytics/codebase/sources/{source_id}/share`
- `/api/analytics/codebase/sources/{source_id}/summary`
- `/api/analytics/codebase/sources/{source_id}/sync`
- `/api/analytics/codebase/stats`
- `/api/analytics/codebase/used-endpoints`
- `/api/analytics/collection/start`
- `/api/analytics/collection/stop`
- `/api/analytics/communication/patterns`
- `/api/analytics/cost/budget-alert`
- `/api/analytics/cost/budget-alerts`
- `/api/analytics/cost/budget-status`
- `/api/analytics/cost/by-agent`
- `/api/analytics/cost/by-agent/{agent_id}`
- `/api/analytics/cost/by-agent/{agent_id}/budget`
- `/api/analytics/cost/by-model`
- `/api/analytics/cost/by-session/{session_id}`
- `/api/analytics/cost/cost/budget-alert`
- `/api/analytics/cost/cost/budget-alerts`
- `/api/analytics/cost/cost/budget-status`
- `/api/analytics/cost/cost/by-agent`
- `/api/analytics/cost/cost/by-agent/{agent_id}`
- `/api/analytics/cost/cost/by-agent/{agent_id}/budget`
- `/api/analytics/cost/cost/by-model`
- `/api/analytics/cost/cost/by-session/{session_id}`
- `/api/analytics/cost/cost/estimate`
- `/api/analytics/cost/cost/forecast`
- `/api/analytics/cost/cost/pricing`
- `/api/analytics/cost/cost/summary`
- `/api/analytics/cost/cost/trends`
- `/api/analytics/cost/cost/usage/recent`
- `/api/analytics/cost/estimate`
- `/api/analytics/cost/forecast`
- `/api/analytics/cost/pricing`
- `/api/analytics/cost/summary`
- `/api/analytics/cost/trends`
- `/api/analytics/cost/usage/recent`
- `/api/analytics/dashboard/overview`
- `/api/analytics/dashboard/overview/analyze`
- `/api/analytics/dashboard/overview/status/{task_id}`
- `/api/analytics/dashboard/overview/tasks/clear-stuck`
- `/api/analytics/events/track`
- `/api/analytics/export/csv/agents`
- `/api/analytics/export/csv/costs`
- `/api/analytics/export/csv/usage`
- `/api/analytics/export/export/csv/agents`
- `/api/analytics/export/export/csv/costs`
- `/api/analytics/export/export/csv/usage`
- `/api/analytics/export/export/formats`
- `/api/analytics/export/export/grafana-dashboard`
- `/api/analytics/export/export/json/full`
- `/api/analytics/export/export/prometheus`
- `/api/analytics/export/formats`
- `/api/analytics/export/grafana-dashboard`
- `/api/analytics/export/json/full`
- `/api/analytics/export/prometheus`
- `/api/analytics/performance/metrics`
- `/api/analytics/quality/assessment`
- `/api/analytics/realtime/metrics`
- `/api/analytics/root-cause/{task_id}`
- `/api/analytics/status`
- `/api/analytics/system/health-detailed`
- `/api/analytics/trends/historical`
- `/api/analytics/usage/statistics`

## /api/anti-pattern

- `/api/anti-pattern/analyze`
- `/api/anti-pattern/cached`
- `/api/anti-pattern/circular-dependencies`
- `/api/anti-pattern/code-smells`
- `/api/anti-pattern/dead-code`
- `/api/anti-pattern/feature-envy`
- `/api/anti-pattern/god-classes`
- `/api/anti-pattern/health-score`
- `/api/anti-pattern/types`

## /api/approval-gates

- `/api/approval-gates`
- `/api/approval-gates/pending`
- `/api/approval-gates/{approval_id}`
- `/api/approval-gates/{approval_id}/approve`
- `/api/approval-gates/{approval_id}/comments`
- `/api/approval-gates/{approval_id}/reject`
- `/api/approval-gates/{approval_id}/request-revision`
- `/api/approval-gates/{approval_id}/resubmit`
- `/api/approval-gates/{approval_id}/tasks`
- `/api/approval-gates/{approval_id}/tasks/{task_id}`

## /api/architecture

- `/api/architecture/analyze`
- `/api/architecture/consistency`
- `/api/architecture/diagram`
- `/api/architecture/layers`
- `/api/architecture/patterns`
- `/api/architecture/quick-scan`

## /api/audit

- `/api/audit/cleanup`
- `/api/audit/failures`
- `/api/audit/integrity`
- `/api/audit/integrity/verify`
- `/api/audit/logs`
- `/api/audit/operations`
- `/api/audit/session/{session_id}`
- `/api/audit/statistics`
- `/api/audit/user/{user_id}`

## /api/auth

- `/api/auth/all-permissions`
- `/api/auth/change-password`
- `/api/auth/check`
- `/api/auth/jwks`
- `/api/auth/login`
- `/api/auth/logout`
- `/api/auth/me`
- `/api/auth/permissions/{operation}`
- `/api/auth/refresh`
- `/api/auth/revoke-rs256-token`
- `/api/auth/roles`
- `/api/auth/roles/{role}/permissions`
- `/api/auth/signup`
- `/api/auth/validate`

## /api/autoresearch

- `/api/autoresearch/approvals/pending`
- `/api/autoresearch/approvals/{session_id}/{experiment_id}`
- `/api/autoresearch/cancel`
- `/api/autoresearch/experiments`
- `/api/autoresearch/experiments/baseline`
- `/api/autoresearch/experiments/stats`
- `/api/autoresearch/experiments/{experiment_id}`
- `/api/autoresearch/insights`
- `/api/autoresearch/insights/search`
- `/api/autoresearch/insights/synthesize`
- `/api/autoresearch/prompt-optimizer/cancel`
- `/api/autoresearch/prompt-optimizer/register`
- `/api/autoresearch/prompt-optimizer/start`
- `/api/autoresearch/prompt-optimizer/status`
- `/api/autoresearch/prompt-optimizer/targets`
- `/api/autoresearch/prompt-optimizer/variants/{session_id}`
- `/api/autoresearch/prompt-optimizer/variants/{variant_id}/score`
- `/api/autoresearch/status`

## /api/batch-jobs

- `/api/batch-jobs`
- `/api/batch-jobs/chat-init`
- `/api/batch-jobs/load`
- `/api/batch-jobs/schedules/`
- `/api/batch-jobs/schedules/{schedule_id}`
- `/api/batch-jobs/status`
- `/api/batch-jobs/templates/`
- `/api/batch-jobs/templates/{template_id}`
- `/api/batch-jobs/{job_id}`
- `/api/batch-jobs/{job_id}/cancel`
- `/api/batch-jobs/{job_id}/logs`
- `/api/batch-jobs/{job_id}/run`

## /api/benchmarks

- `/api/benchmarks/prompt-sets`
- `/api/benchmarks/runs`
- `/api/benchmarks/runs/{run_id}`

## /api/bi

- `/api/bi/reports/save`
- `/api/bi/reports/saved`
- `/api/bi/reports/saved/{report_id}`
- `/api/bi/reports/saved/{report_id}/run`

## /api/branch-health

- `/api/branch-health/all`
- `/api/branch-health/diverged`
- `/api/branch-health/stale`
- `/api/branch-health/unhealthy`

## /api/browser

- `/api/browser/mcp/click`
- `/api/browser/mcp/click_index`
- `/api/browser/mcp/evaluate`
- `/api/browser/mcp/fill`
- `/api/browser/mcp/fill_index`
- `/api/browser/mcp/get_attribute`
- `/api/browser/mcp/get_text`
- `/api/browser/mcp/hover`
- `/api/browser/mcp/hover_index`
- `/api/browser/mcp/intercept_api`
- `/api/browser/mcp/navigate`
- `/api/browser/mcp/page_snapshot`
- `/api/browser/mcp/screenshot`
- `/api/browser/mcp/select`
- `/api/browser/mcp/select_index`
- `/api/browser/mcp/state`
- `/api/browser/mcp/status`
- `/api/browser/mcp/tools`
- `/api/browser/mcp/wait_for_selector`

## /api/budget-policies

- `/api/budget-policies`
- `/api/budget-policies/{agent_id}/resume`
- `/api/budget-policies/{agent_id}/status`
- `/api/budget-policies/{policy_id}`

## /api/cache

- `/api/cache/advanced-stats`
- `/api/cache/clear-all`
- `/api/cache/clear/{cache_type}`
- `/api/cache/config`
- `/api/cache/context-sufficiency/config`
- `/api/cache/context-sufficiency/stats`
- `/api/cache/invalidate/{data_type}`
- `/api/cache/redis/clear/{database}`
- `/api/cache/semantic-cache/clear`
- `/api/cache/semantic-cache/config`
- `/api/cache/semantic-cache/stats`
- `/api/cache/stats`
- `/api/cache/topic-cache/config`
- `/api/cache/topic-cache/stats`
- `/api/cache/warm`
- `/api/cache/warmup`

## /api/canvas

- `/api/canvas/{canvas_id}`
- `/api/canvas/{canvas_id}/cells`
- `/api/canvas/{canvas_id}/cells/{cell_id}`
- `/api/canvas/{canvas_id}/export`

## /api/capabilities

- `/api/capabilities`

## /api/capability-audit

- `/api/capability-audit`

## /api/captcha

- `/api/captcha/pending`
- `/api/captcha/{captcha_id}/resolve`
- `/api/captcha/{captcha_id}/skip`

## /api/cfg-analytics

- `/api/cfg-analytics/cfg/analyze`
- `/api/cfg-analytics/cfg/analyze-file`
- `/api/cfg-analytics/cfg/complexity`
- `/api/cfg-analytics/cfg/export/dot`
- `/api/cfg-analytics/cfg/infinite-loops`
- `/api/cfg-analytics/cfg/unreachable`

## /api/chat

- `/api/chat`
- `/api/chat/chats`
- `/api/chat/compare`
- `/api/chat/direct`
- `/api/chat/folders`
- `/api/chat/folders/{folder_id}`
- `/api/chat/health`
- `/api/chat/message`
- `/api/chat/presets`
- `/api/chat/presets/{preset_id}`
- `/api/chat/remote-approval/accounts`
- `/api/chat/reset`
- `/api/chat/sessions`
- `/api/chat/sessions/{session_id}`
- `/api/chat/sessions/{session_id}/activities`
- `/api/chat/sessions/{session_id}/activities/batch`
- `/api/chat/sessions/{session_id}/approval-categories`
- `/api/chat/sessions/{session_id}/company`
- `/api/chat/sessions/{session_id}/export`
- `/api/chat/sessions/{session_id}/folder`
- `/api/chat/sessions/{session_id}/remote-approval`
- `/api/chat/sessions/{session_id}/role`
- `/api/chat/sessions/{session_id}/share`
- `/api/chat/sessions/{session_id}/share-link`
- `/api/chat/sessions/{session_id}/share-link/{token}`
- `/api/chat/sessions/{session_id}/share-links`
- `/api/chat/sessions/{session_id}/share/preview`
- `/api/chat/sessions/{session_id}/share/{user_id}`
- `/api/chat/sessions/{session_id}/trace`
- `/api/chat/sessions/{session_id}/turn/cancel`
- `/api/chat/sessions/{session_id}/work-item`
- `/api/chat/shared-links/admin`
- `/api/chat/shared/{token}`
- `/api/chat/shared/{token}/access`
- `/api/chat/stats`
- `/api/chat/stream`
- `/api/chat/summarize`

## /api/chat-company-proposals

- `/api/chat-company-proposals/propose`

## /api/chat-knowledge

- `/api/chat-knowledge/chat/sessions/{session_id}/facts`
- `/api/chat-knowledge/chat/sessions/{session_id}/facts/preserve`
- `/api/chat-knowledge/compile`
- `/api/chat-knowledge/context-orphans`
- `/api/chat-knowledge/context/create`
- `/api/chat-knowledge/context/{chat_id}`
- `/api/chat-knowledge/files/associate`
- `/api/chat-knowledge/files/upload/{chat_id}`
- `/api/chat-knowledge/knowledge/add_temporary`
- `/api/chat-knowledge/knowledge/decide`
- `/api/chat-knowledge/knowledge/pending/{chat_id}`
- `/api/chat-knowledge/search`

## /api/chats

- `/api/chats`
- `/api/chats/embed/message`
- `/api/chats/{chat_id}`
- `/api/chats/{chat_id}/message`
- `/api/chats/{chat_id}/resume`
- `/api/chats/{chat_id}/save`

## /api/check-tool

- `/api/check-tool`

## /api/code-completion

- `/api/code-completion/context/analyze`
- `/api/code-completion/context/{context_id}`
- `/api/code-completion/extract`
- `/api/code-completion/feedback/`
- `/api/code-completion/feedback/metrics`
- `/api/code-completion/feedback/recent`
- `/api/code-completion/feedback/retrain`
- `/api/code-completion/feedback/statistics`
- `/api/code-completion/model/evaluate`
- `/api/code-completion/model/models`
- `/api/code-completion/model/models/{version}`
- `/api/code-completion/model/models/{version}/activate`
- `/api/code-completion/model/predict`
- `/api/code-completion/model/train`
- `/api/code-completion/patterns`
- `/api/code-completion/patterns/search`
- `/api/code-completion/patterns/{category}`
- `/api/code-completion/statistics`

## /api/code-generation

- `/api/code-generation/generate`
- `/api/code-generation/refactor`
- `/api/code-generation/refactoring-types`
- `/api/code-generation/rollback`
- `/api/code-generation/stats`
- `/api/code-generation/validate`
- `/api/code-generation/versions/{file_path}`

## /api/code-intelligence

- `/api/code-intelligence/analysis/{analysis_id}`
- `/api/code-intelligence/analyze`
- `/api/code-intelligence/compare`
- `/api/code-intelligence/evolution/analyze`
- `/api/code-intelligence/evolution/patterns`
- `/api/code-intelligence/evolution/refactorings`
- `/api/code-intelligence/evolution/report`
- `/api/code-intelligence/evolution/timeline`
- `/api/code-intelligence/health-score`
- `/api/code-intelligence/history`
- `/api/code-intelligence/merge-conflicts/analyze`
- `/api/code-intelligence/merge-conflicts/analyze-repository`
- `/api/code-intelligence/merge-conflicts/apply`
- `/api/code-intelligence/merge-conflicts/check`
- `/api/code-intelligence/merge-conflicts/resolve`
- `/api/code-intelligence/merge-conflicts/strategies`
- `/api/code-intelligence/pattern-types`
- `/api/code-intelligence/performance/analyze`
- `/api/code-intelligence/performance/findings`
- `/api/code-intelligence/performance/issue-types`
- `/api/code-intelligence/performance/report`
- `/api/code-intelligence/performance/scan-file`
- `/api/code-intelligence/performance/score`
- `/api/code-intelligence/redis/analyze`
- `/api/code-intelligence/redis/findings`
- `/api/code-intelligence/redis/health-score`
- `/api/code-intelligence/redis/optimization-types`
- `/api/code-intelligence/redis/scan-file`
- `/api/code-intelligence/scan-file`
- `/api/code-intelligence/security/analyze`
- `/api/code-intelligence/security/findings`
- `/api/code-intelligence/security/report`
- `/api/code-intelligence/security/scan-file`
- `/api/code-intelligence/security/score`
- `/api/code-intelligence/security/score/analyze`
- `/api/code-intelligence/security/score/cached`
- `/api/code-intelligence/security/score/status/{task_id}`
- `/api/code-intelligence/security/score/tasks/clear-stuck`
- `/api/code-intelligence/security/vulnerability-types`
- `/api/code-intelligence/suggestions`
- `/api/code-intelligence/trends`

## /api/code-review

- `/api/code-review/analyze`
- `/api/code-review/categories`
- `/api/code-review/feedback`
- `/api/code-review/history`
- `/api/code-review/metrics`
- `/api/code-review/patterns`
- `/api/code-review/patterns/preferences`
- `/api/code-review/patterns/toggle`
- `/api/code-review/review-file`
- `/api/code-review/review/{review_id}`
- `/api/code-review/summary`

## /api/code-search

- `/api/code-search/analytics/declarations`
- `/api/code-search/analytics/duplicates`
- `/api/code-search/analytics/refactor-suggestions`
- `/api/code-search/analytics/stats`
- `/api/code-search/cache`
- `/api/code-search/examples`
- `/api/code-search/index`
- `/api/code-search/search`
- `/api/code-search/status`

## /api/config-revisions

- `/api/config-revisions/{entity_type}/{entity_id}`
- `/api/config-revisions/{entity_type}/{entity_id}/{revision_id}`
- `/api/config-revisions/{entity_type}/{entity_id}/{revision_id}/rollback`

## /api/continuous-learning

- `/api/continuous-learning/config`
- `/api/continuous-learning/feedback`
- `/api/continuous-learning/insights`
- `/api/continuous-learning/insights/generate`
- `/api/continuous-learning/metrics`
- `/api/continuous-learning/monitoring`
- `/api/continuous-learning/retrain`
- `/api/continuous-learning/start`
- `/api/continuous-learning/status`
- `/api/continuous-learning/stop`

## /api/conversation-files

- `/api/conversation-files/cleanup/status`
- `/api/conversation-files/cleanup/{file_id}/reset`
- `/api/conversation-files/conversation/{session_id}/download/{file_id}`
- `/api/conversation-files/conversation/{session_id}/files/create`
- `/api/conversation-files/conversation/{session_id}/files/search`
- `/api/conversation-files/conversation/{session_id}/files/{file_id}`
- `/api/conversation-files/conversation/{session_id}/files/{file_id}/content`
- `/api/conversation-files/conversation/{session_id}/files/{file_id}/copy`
- `/api/conversation-files/conversation/{session_id}/files/{file_id}/rename`
- `/api/conversation-files/conversation/{session_id}/generate`
- `/api/conversation-files/conversation/{session_id}/list`
- `/api/conversation-files/conversation/{session_id}/mcp/call`
- `/api/conversation-files/conversation/{session_id}/mcp/tools`
- `/api/conversation-files/conversation/{session_id}/preview/{file_id}`
- `/api/conversation-files/conversation/{session_id}/transfer`
- `/api/conversation-files/conversation/{session_id}/upload`

## /api/conversation-flow

- `/api/conversation-flow/analyze`
- `/api/conversation-flow/bottlenecks`
- `/api/conversation-flow/detect-intent`
- `/api/conversation-flow/distribution`
- `/api/conversation-flow/flows`
- `/api/conversation-flow/intents`

## /api/conversations

- `/api/conversations/conversations/export-all`
- `/api/conversations/conversations/import`
- `/api/conversations/conversations/{session_id}/export`

## /api/coordination

- `/api/coordination/claims`
- `/api/coordination/issue-claims`
- `/api/coordination/issue-claims/credentials`
- `/api/coordination/issue-claims/{number}`
- `/api/coordination/ledger/activity`
- `/api/coordination/ledger/claims`
- `/api/coordination/ledger/claims/yield-request`
- `/api/coordination/ledger/conflicts`
- `/api/coordination/ledger/idle-subscribers`
- `/api/coordination/ledger/peer-messages`
- `/api/coordination/ledger/presence`
- `/api/coordination/ledger/waitlists`

## /api/data-storage

- `/api/data-storage/category/{category_path}`
- `/api/data-storage/cleanup`
- `/api/data-storage/cleanup/old-backups`
- `/api/data-storage/conversations/summary`
- `/api/data-storage/conversations/{conversation_id}`
- `/api/data-storage/databases`
- `/api/data-storage/stats`

## /api/database

- `/api/database/mcp/describe_schema`
- `/api/database/mcp/execute`
- `/api/database/mcp/list_databases`
- `/api/database/mcp/list_tables`
- `/api/database/mcp/query`
- `/api/database/mcp/statistics`
- `/api/database/mcp/status`
- `/api/database/mcp/tools`

## /api/debt

- `/api/debt/by-category/{category}`
- `/api/debt/calculate`
- `/api/debt/report`
- `/api/debt/roi-priorities`
- `/api/debt/summary`
- `/api/debt/trends`

## /api/detect-language

- `/api/detect-language`

## /api/dev-speedup

- `/api/dev-speedup/analyze`
- `/api/dev-speedup/dead-code`
- `/api/dev-speedup/duplicates`
- `/api/dev-speedup/examples`
- `/api/dev-speedup/history`
- `/api/dev-speedup/imports`
- `/api/dev-speedup/patterns`
- `/api/dev-speedup/quality`
- `/api/dev-speedup/recommendations`
- `/api/dev-speedup/refactoring`
- `/api/dev-speedup/status`
- `/api/dev-speedup/templates`

## /api/developer

- `/api/developer/config`
- `/api/developer/endpoints`
- `/api/developer/system-info`

## /api/devices

- `/api/devices`
- `/api/devices/me`
- `/api/devices/pair`
- `/api/devices/pair-qr`
- `/api/devices/{device_id}`
- `/api/devices/{device_id}/revoke`

## /api/dfa-analytics

- `/api/dfa-analytics/dfa/analyze`
- `/api/dfa-analytics/dfa/analyze-file`
- `/api/dfa-analytics/dfa/sanitizers`
- `/api/dfa-analytics/dfa/sinks`
- `/api/dfa-analytics/dfa/sources`
- `/api/dfa-analytics/dfa/taint-summary`
- `/api/dfa-analytics/dfa/vulnerabilities`

## /api/diagnostics

- `/api/diagnostics/analyze-failure`

## /api/documents

- `/api/documents`
- `/api/documents/{doc_id}`
- `/api/documents/{doc_id}/refine`

## /api/elevation

- `/api/elevation/authorize`
- `/api/elevation/execute/{session_token}`
- `/api/elevation/pending`
- `/api/elevation/request`
- `/api/elevation/session/{session_token}`
- `/api/elevation/status/{request_id}`

## /api/embedding-analytics

- `/api/embedding-analytics/model-comparison`
- `/api/embedding-analytics/optimization-recommendations`
- `/api/embedding-analytics/record`
- `/api/embedding-analytics/stats`

## /api/embeddings

- `/api/embeddings/models`
- `/api/embeddings/providers/{provider_name}/refresh-models`
- `/api/embeddings/settings`
- `/api/embeddings/status`
- `/api/embeddings/switch`
- `/api/embeddings/switch/status`

## /api/enterprise

- `/api/enterprise/deployment/zero-downtime`
- `/api/enterprise/features`
- `/api/enterprise/features/bulk-enable`
- `/api/enterprise/features/enable`
- `/api/enterprise/features/enable-all`
- `/api/enterprise/infrastructure`
- `/api/enterprise/performance/optimize`
- `/api/enterprise/phase4/validation`
- `/api/enterprise/status`

## /api/entities

- `/api/entities/extract`
- `/api/entities/extract-batch`
- `/api/entities/extract/health`

## /api/errors

- `/api/errors/categories`
- `/api/errors/clear`
- `/api/errors/components`
- `/api/errors/metrics/alert-threshold`
- `/api/errors/metrics/cleanup`
- `/api/errors/metrics/resolve/{trace_id}`
- `/api/errors/metrics/summary`
- `/api/errors/metrics/timeline`
- `/api/errors/metrics/top-errors`
- `/api/errors/recent`
- `/api/errors/statistics`
- `/api/errors/test-error`

## /api/evolution

- `/api/evolution/analyze`
- `/api/evolution/export`
- `/api/evolution/pattern-snapshot`
- `/api/evolution/patterns`
- `/api/evolution/snapshot`
- `/api/evolution/summary`
- `/api/evolution/timeline`
- `/api/evolution/trends`

## /api/execution

- `/api/execution/snapshots`
- `/api/execution/snapshots/{snapshot_id}`
- `/api/execution/snapshots/{snapshot_id}/restore`

## /api/files

- `/api/files`
- `/api/files/create_directory`
- `/api/files/delete`
- `/api/files/download/{path}`
- `/api/files/list`
- `/api/files/preview`
- `/api/files/raw`
- `/api/files/read`
- `/api/files/rename`
- `/api/files/roots`
- `/api/files/stats`
- `/api/files/tree`
- `/api/files/upload`
- `/api/files/view/{path}`

## /api/filesystem

- `/api/filesystem/mcp/create_directory`
- `/api/filesystem/mcp/directory_tree`
- `/api/filesystem/mcp/edit_file`
- `/api/filesystem/mcp/get_file_info`
- `/api/filesystem/mcp/list_allowed_directories`
- `/api/filesystem/mcp/list_directory`
- `/api/filesystem/mcp/list_directory_with_sizes`
- `/api/filesystem/mcp/move_file`
- `/api/filesystem/mcp/prompts`
- `/api/filesystem/mcp/prompts/get`
- `/api/filesystem/mcp/read_media_file`
- `/api/filesystem/mcp/read_multiple_files`
- `/api/filesystem/mcp/read_text_file`
- `/api/filesystem/mcp/resources`
- `/api/filesystem/mcp/resources/read`
- `/api/filesystem/mcp/resources/subscribe`
- `/api/filesystem/mcp/resources/unsubscribe`
- `/api/filesystem/mcp/search_files`
- `/api/filesystem/mcp/tools`
- `/api/filesystem/mcp/write_file`

## /api/frontend-config

- `/api/frontend-config`

## /api/git

- `/api/git/mcp/blame`
- `/api/git/mcp/branch`
- `/api/git/mcp/diff`
- `/api/git/mcp/info`
- `/api/git/mcp/log`
- `/api/git/mcp/prompts`
- `/api/git/mcp/prompts/get`
- `/api/git/mcp/resources`
- `/api/git/mcp/resources/read`
- `/api/git/mcp/resources/subscribe`
- `/api/git/mcp/resources/unsubscribe`
- `/api/git/mcp/service_status`
- `/api/git/mcp/show`
- `/api/git/mcp/status`
- `/api/git/mcp/tools`

## /api/graph-rag

- `/api/graph-rag/collections/{collection_id}/graph`
- `/api/graph-rag/health`
- `/api/graph-rag/metrics`
- `/api/graph-rag/path`
- `/api/graph-rag/search`

## /api/health

- `/api/health`
- `/api/health/ai-stack`
- `/api/health/celery-dead-letter`
- `/api/health/circuit-breakers`
- `/api/health/feature-routers`

## /api/health-ai-stack

- `/api/health-ai-stack`

## /api/heartbeat

- `/api/heartbeat/{agent_id}/config`
- `/api/heartbeat/{agent_id}/error`
- `/api/heartbeat/{agent_id}/pause`
- `/api/heartbeat/{agent_id}/recover`
- `/api/heartbeat/{agent_id}/resume`
- `/api/heartbeat/{agent_id}/runs`
- `/api/heartbeat/{agent_id}/runs/{run_id}`
- `/api/heartbeat/{agent_id}/session`
- `/api/heartbeat/{agent_id}/terminate`
- `/api/heartbeat/{agent_id}/trigger`
- `/api/heartbeat/{agent_id}/wakeup`

## /api/hello

- `/api/hello`

## /api/hot-reload

- `/api/hot-reload/chat-workflow`
- `/api/hot-reload/module`
- `/api/hot-reload/start`
- `/api/hot-reload/status`
- `/api/hot-reload/stop`

## /api/http_client

- `/api/http_client/mcp/delete`
- `/api/http_client/mcp/get`
- `/api/http_client/mcp/head`
- `/api/http_client/mcp/patch`
- `/api/http_client/mcp/post`
- `/api/http_client/mcp/put`
- `/api/http_client/mcp/status`
- `/api/http_client/mcp/tools`

## /api/ide

- `/api/ide/analyze`
- `/api/ide/batch-analyze`
- `/api/ide/categories`
- `/api/ide/completion`
- `/api/ide/config`
- `/api/ide/hover`
- `/api/ide/quickfix`
- `/api/ide/rules`
- `/api/ide/severities`

## /api/image-generation

- `/api/image-generation/generate`
- `/api/image-generation/providers`

## /api/infrastructure

- `/api/infrastructure/hosts`
- `/api/infrastructure/hosts/{host_id}`

## /api/install-tool

- `/api/install-tool`

## /api/integrations

- `/api/integrations/cicd/providers`
- `/api/integrations/cicd/test-connection`
- `/api/integrations/cicd/{provider}/pipelines`
- `/api/integrations/cicd/{provider}/pipelines/{pipeline_id}/logs`
- `/api/integrations/cicd/{provider}/pipelines/{pipeline_id}/status`
- `/api/integrations/cicd/{provider}/pipelines/{pipeline_id}/trigger`
- `/api/integrations/cloud/providers`
- `/api/integrations/cloud/test-connection`
- `/api/integrations/cloud/{provider}/account`
- `/api/integrations/cloud/{provider}/resources`
- `/api/integrations/cloud/{provider}/storage`
- `/api/integrations/communication/providers`
- `/api/integrations/communication/test-connection`
- `/api/integrations/communication/{provider}/channels`
- `/api/integrations/communication/{provider}/channels/{channel_id}/history`
- `/api/integrations/communication/{provider}/messages`
- `/api/integrations/communication/{provider}/webhooks`
- `/api/integrations/database/mongodb/query-collection`
- `/api/integrations/database/providers`
- `/api/integrations/database/test-connection`
- `/api/integrations/database/{provider}/databases`
- `/api/integrations/database/{provider}/query`
- `/api/integrations/database/{provider}/tables`
- `/api/integrations/github/providers`
- `/api/integrations/github/test-connection`
- `/api/integrations/github/{owner}/{repo}`
- `/api/integrations/github/{owner}/{repo}/commits`
- `/api/integrations/github/{owner}/{repo}/commits/{ref}`
- `/api/integrations/github/{owner}/{repo}/contents/{path}`
- `/api/integrations/github/{owner}/{repo}/issues`
- `/api/integrations/github/{owner}/{repo}/issues/{issue_number}`
- `/api/integrations/github/{owner}/{repo}/pull-requests`
- `/api/integrations/github/{owner}/{repo}/pull-requests/{pull_number}`
- `/api/integrations/github/{owner}/{repo}/pull-requests/{pull_number}/comments`
- `/api/integrations/github/{owner}/{repo}/pull-requests/{pull_number}/diff`
- `/api/integrations/github/{owner}/{repo}/pull-requests/{pull_number}/reviews`
- `/api/integrations/github/{owner}/{repo}/tree/{tree_sha}`
- `/api/integrations/microsoft365/folders`
- `/api/integrations/microsoft365/messages`
- `/api/integrations/microsoft365/messages/search`
- `/api/integrations/microsoft365/test-connection`
- `/api/integrations/monitoring/providers`
- `/api/integrations/monitoring/test-connection`
- `/api/integrations/monitoring/{provider}/alerts`
- `/api/integrations/monitoring/{provider}/events`
- `/api/integrations/monitoring/{provider}/hosts`
- `/api/integrations/monitoring/{provider}/metrics`
- `/api/integrations/project-management/providers`
- `/api/integrations/project-management/test-connection`
- `/api/integrations/project-management/{provider}/issues`
- `/api/integrations/project-management/{provider}/issues/{issue_id}`
- `/api/integrations/project-management/{provider}/projects`
- `/api/integrations/project-management/{provider}/search`
- `/api/integrations/version-control/providers`
- `/api/integrations/version-control/test-connection`
- `/api/integrations/version-control/{provider}/repositories`
- `/api/integrations/version-control/{provider}/repositories/{repo_id}/branches`
- `/api/integrations/version-control/{provider}/repositories/{repo_id}/commits`
- `/api/integrations/version-control/{provider}/repositories/{repo_id}/pull-requests`

## /api/intelligent_agent

- `/api/intelligent_agent/process`
- `/api/intelligent_agent/reload`
- `/api/intelligent_agent/system-info`

## /api/internal

- `/api/internal/slm/credential-approvals/{approval_id}/claim`
- `/api/internal/slm/credential-approvals/{approval_id}/outcome`
- `/api/internal/slm/credential-proposals`
- `/api/internal/slm/legacy-email-approvals/{approval_id}`
- `/api/internal/slm/legacy-email-approvals/{approval_id}/claim`
- `/api/internal/slm/stale-file-approvals/{approval_id}/claim`
- `/api/internal/slm/stale-file-proposals`

## /api/kb-librarian

- `/api/kb-librarian/configure`
- `/api/kb-librarian/query`
- `/api/kb-librarian/status`

## /api/knowledge

- `/api/knowledge/audit/compliance-report`
- `/api/knowledge/audit/compliance-summary`
- `/api/knowledge/audit/fact/{fact_id}/access-log`
- `/api/knowledge/audit/organization/audit-log`
- `/api/knowledge/audit/permission-changes`
- `/api/knowledge/audit/user-activity`
- `/api/knowledge/chroma/code-graph-unscoped`
- `/api/knowledge/chroma/code-graph-unscoped/cleanup-requests`
- `/api/knowledge/chroma/collections`
- `/api/knowledge/chroma/collections/{name}`
- `/api/knowledge/chroma/collections/{name}/documents`
- `/api/knowledge/chroma/collections/{name}/search`
- `/api/knowledge/chroma/empty-collections`
- `/api/knowledge/chroma/empty-collections/cleanup-requests`
- `/api/knowledge/cognition-store/seed`
- `/api/knowledge/cognition-store/status`
- `/api/knowledge/collaboration/facts`
- `/api/knowledge/collaboration/facts/group/{group_id}`
- `/api/knowledge/collaboration/facts/organization/{organization_id}`
- `/api/knowledge/collaboration/facts/{fact_id}/access`
- `/api/knowledge/collaboration/facts/{fact_id}/permissions`
- `/api/knowledge/collaboration/facts/{fact_id}/share`
- `/api/knowledge/collaboration/facts/{fact_id}/share/{entity_id}`
- `/api/knowledge/crawl`
- `/api/knowledge/extract`
- `/api/knowledge/mcp/add_to_knowledge_base`
- `/api/knowledge/mcp/crawl_site`
- `/api/knowledge/mcp/extract_structured_data`
- `/api/knowledge/mcp/get_knowledge_stats`
- `/api/knowledge/mcp/health`
- `/api/knowledge/mcp/langchain_qa_chain`
- `/api/knowledge/mcp/map_site`
- `/api/knowledge/mcp/prompts`
- `/api/knowledge/mcp/prompts/get`
- `/api/knowledge/mcp/redis_vector_operations`
- `/api/knowledge/mcp/resources`
- `/api/knowledge/mcp/resources/read`
- `/api/knowledge/mcp/resources/subscribe`
- `/api/knowledge/mcp/resources/unsubscribe`
- `/api/knowledge/mcp/schema`
- `/api/knowledge/mcp/scrape_url`
- `/api/knowledge/mcp/search_knowledge_base`
- `/api/knowledge/mcp/summarize_knowledge_topic`
- `/api/knowledge/mcp/tools`
- `/api/knowledge/mcp/vector_similarity_search`
- `/api/knowledge/organization/cleanup`
- `/api/knowledge/organization/policy`
- `/api/knowledge/organization/stats`
- `/api/knowledge/scrape`
- `/api/knowledge/search/accessible-scopes`
- `/api/knowledge/search/rag/scoped`
- `/api/knowledge/search/scoped`
- `/api/knowledge/site-map`
- `/api/knowledge/source-liveness`
- `/api/knowledge/source-liveness/sweep`
- `/api/knowledge/sync-queue`
- `/api/knowledge/sync-queue/prune`
- `/api/knowledge/sync/daemon/start`
- `/api/knowledge/sync/daemon/stop`
- `/api/knowledge/sync/history`
- `/api/knowledge/sync/manual`
- `/api/knowledge/sync/metrics`
- `/api/knowledge/sync/status`

## /api/knowledge-graph

- `/api/knowledge-graph/documents/{document_id}/overview`
- `/api/knowledge-graph/entities`
- `/api/knowledge-graph/entities/{entity_id}/relationships`
- `/api/knowledge-graph/events`
- `/api/knowledge-graph/events/{entity_name}/timeline`
- `/api/knowledge-graph/pipeline/run`
- `/api/knowledge-graph/summaries/search`
- `/api/knowledge-graph/summaries/{summary_id}/drill-down`

## /api/knowledge-maintenance

- `/api/knowledge-maintenance/backup`
- `/api/knowledge-maintenance/backups`
- `/api/knowledge-maintenance/bulk`
- `/api/knowledge-maintenance/bulk/category`
- `/api/knowledge-maintenance/cleanup`
- `/api/knowledge-maintenance/deduplicate`
- `/api/knowledge-maintenance/deduplicate/advanced`
- `/api/knowledge-maintenance/export`
- `/api/knowledge-maintenance/fact/{fact_id}`
- `/api/knowledge-maintenance/health/dashboard`
- `/api/knowledge-maintenance/import`
- `/api/knowledge-maintenance/import/scan`
- `/api/knowledge-maintenance/lint`
- `/api/knowledge-maintenance/lint/report`
- `/api/knowledge-maintenance/orphans`
- `/api/knowledge-maintenance/quality`
- `/api/knowledge-maintenance/restore`
- `/api/knowledge-maintenance/scan_host_changes`
- `/api/knowledge-maintenance/session-orphans`
- `/api/knowledge-maintenance/synthesis/log`

## /api/knowledge-relations

- `/api/knowledge-relations/create`
- `/api/knowledge-relations/delete`
- `/api/knowledge-relations/fact/{fact_id}`
- `/api/knowledge-relations/hybrid-search`
- `/api/knowledge-relations/stats`
- `/api/knowledge-relations/traverse`
- `/api/knowledge-relations/types`

## /api/knowledge-test

- `/api/knowledge-test/test/fresh_stats`
- `/api/knowledge-test/test/rebuild_index`

## /api/knowledge_base

- `/api/knowledge_base/add_document`
- `/api/knowledge_base/add_text`
- `/api/knowledge_base/ai-stack/ai-stack/stats`
- `/api/knowledge_base/ai-stack/analyze/documents`
- `/api/knowledge_base/ai-stack/health/status`
- `/api/knowledge_base/ai-stack/query/reformulate`
- `/api/knowledge_base/ai-stack/search/rag`
- `/api/knowledge_base/ai-stack/stats`
- `/api/knowledge_base/ai-stack/system/insights`
- `/api/knowledge_base/analyze/documents`
- `/api/knowledge_base/audio`
- `/api/knowledge_base/audio/upload`
- `/api/knowledge_base/backup`
- `/api/knowledge_base/backups`
- `/api/knowledge_base/boards`
- `/api/knowledge_base/boards/{board_id}`
- `/api/knowledge_base/bulk`
- `/api/knowledge_base/bulk/category`
- `/api/knowledge_base/categories`
- `/api/knowledge_base/categories/main`
- `/api/knowledge_base/categories/path/{path}`
- `/api/knowledge_base/categories/search`
- `/api/knowledge_base/categories/tree`
- `/api/knowledge_base/categories/{category_id}`
- `/api/knowledge_base/categories/{category_id}/ancestors`
- `/api/knowledge_base/categories/{category_id}/children`
- `/api/knowledge_base/categories/{category_id}/facts`
- `/api/knowledge_base/cleanup`
- `/api/knowledge_base/clear_all`
- `/api/knowledge_base/collections`
- `/api/knowledge_base/collections/{collection_id}`
- `/api/knowledge_base/collections/{collection_id}/bulk-delete`
- `/api/knowledge_base/collections/{collection_id}/export`
- `/api/knowledge_base/collections/{collection_id}/facts`
- `/api/knowledge_base/connector_credentials/cleanup-requests`
- `/api/knowledge_base/connector_credentials/scan`
- `/api/knowledge_base/connector_credentials/vault-import-requests`
- `/api/knowledge_base/connector_types`
- `/api/knowledge_base/connectors`
- `/api/knowledge_base/connectors/health`
- `/api/knowledge_base/connectors/oauth/callback`
- `/api/knowledge_base/connectors/oauth/{provider}/authorize`
- `/api/knowledge_base/connectors/scheduler/leader`
- `/api/knowledge_base/connectors/{connector_id}`
- `/api/knowledge_base/connectors/{connector_id}/history`
- `/api/knowledge_base/connectors/{connector_id}/job`
- `/api/knowledge_base/connectors/{connector_id}/sync`
- `/api/knowledge_base/connectors/{connector_id}/test`
- `/api/knowledge_base/debug/debug_redis`
- `/api/knowledge_base/debug/fresh_stats`
- `/api/knowledge_base/debug/rebuild_index`
- `/api/knowledge_base/debug_redis`
- `/api/knowledge_base/deduplicate`
- `/api/knowledge_base/deduplicate/advanced`
- `/api/knowledge_base/detailed_stats`
- `/api/knowledge_base/docs/browse`
- `/api/knowledge_base/docs/categories`
- `/api/knowledge_base/docs/stats`
- `/api/knowledge_base/docs/watcher/control`
- `/api/knowledge_base/docs/watcher/status`
- `/api/knowledge_base/documents/{document_id}/similar`
- `/api/knowledge_base/entries`
- `/api/knowledge_base/expand_query`
- `/api/knowledge_base/export`
- `/api/knowledge_base/extract`
- `/api/knowledge_base/fact/{fact_id}`
- `/api/knowledge_base/fact/{fact_id}/tags`
- `/api/knowledge_base/fact/{fact_key}`
- `/api/knowledge_base/facts`
- `/api/knowledge_base/facts/by_category`
- `/api/knowledge_base/facts/delete-selected`
- `/api/knowledge_base/facts/mine`
- `/api/knowledge_base/facts/shared-with-me`
- `/api/knowledge_base/facts/{fact_id}/auto-apply`
- `/api/knowledge_base/facts/{fact_id}/category`
- `/api/knowledge_base/facts/{fact_id}/collections`
- `/api/knowledge_base/facts/{fact_id}/revert`
- `/api/knowledge_base/facts/{fact_id}/versions`
- `/api/knowledge_base/facts/{fact_id}/versions/compare`
- `/api/knowledge_base/facts/{fact_id}/versions/{version}`
- `/api/knowledge_base/facts/{fact_id}/visibility`
- `/api/knowledge_base/fresh_stats`
- `/api/knowledge_base/ground-response`
- `/api/knowledge_base/health/dashboard`
- `/api/knowledge_base/health/status`
- `/api/knowledge_base/import`
- `/api/knowledge_base/import/scan`
- `/api/knowledge_base/import/statistics`
- `/api/knowledge_base/import/status`
- `/api/knowledge_base/import_claude_memory`
- `/api/knowledge_base/import_claude_memory/status/{task_id}`
- `/api/knowledge_base/index/code`
- `/api/knowledge_base/index/code/status/{task_id}`
- `/api/knowledge_base/job_status/{task_id}`
- `/api/knowledge_base/kb-conflicts`
- `/api/knowledge_base/kb-conflicts/{conflict_id}/resolve`
- `/api/knowledge_base/kb-stats`
- `/api/knowledge_base/lint`
- `/api/knowledge_base/lint/report`
- `/api/knowledge_base/machine_knowledge/initialize`
- `/api/knowledge_base/machine_profile`
- `/api/knowledge_base/man_pages/integrate`
- `/api/knowledge_base/man_pages/search`
- `/api/knowledge_base/man_pages/summary`
- `/api/knowledge_base/metadata/search`
- `/api/knowledge_base/metadata/templates`
- `/api/knowledge_base/metadata/templates/{template_id}`
- `/api/knowledge_base/metadata/validate`
- `/api/knowledge_base/multi-source/context`
- `/api/knowledge_base/multi-source/documentation/search`
- `/api/knowledge_base/multi-source/documentation/stats`
- `/api/knowledge_base/multi-source/graph`
- `/api/knowledge_base/multi-source/search`
- `/api/knowledge_base/multi-source/stats`
- `/api/knowledge_base/org-config`
- `/api/knowledge_base/orphans`
- `/api/knowledge_base/populate_autobot_docs`
- `/api/knowledge_base/populate_autobot_docs/status/{task_id}`
- `/api/knowledge_base/populate_man_pages`
- `/api/knowledge_base/populate_system_commands`
- `/api/knowledge_base/quality`
- `/api/knowledge_base/query`
- `/api/knowledge_base/query/reformulate`
- `/api/knowledge_base/rag-feedback`
- `/api/knowledge_base/rag/advanced_search`
- `/api/knowledge_base/rag/benchmark/run`
- `/api/knowledge_base/rag/config/rag`
- `/api/knowledge_base/rag/context`
- `/api/knowledge_base/rag/entity/{entity_id}/history`
- `/api/knowledge_base/rag/loop/approve`
- `/api/knowledge_base/rag/loop/reject`
- `/api/knowledge_base/rag/loop/status`
- `/api/knowledge_base/rag/rerank_results`
- `/api/knowledge_base/rag/stats/rag`
- `/api/knowledge_base/rebuild_index`
- `/api/knowledge_base/record_click`
- `/api/knowledge_base/refresh_system_knowledge`
- `/api/knowledge_base/reindex_with_context`
- `/api/knowledge_base/reindex_with_context/status`
- `/api/knowledge_base/restore`
- `/api/knowledge_base/scan_host_changes`
- `/api/knowledge_base/scan_man_pages`
- `/api/knowledge_base/scan_man_pages_changes`
- `/api/knowledge_base/search`
- `/api/knowledge_base/search/rag`
- `/api/knowledge_base/search_analytics`
- `/api/knowledge_base/session-orphans`
- `/api/knowledge_base/stats`
- `/api/knowledge_base/stats/basic`
- `/api/knowledge_base/suggestions/all`
- `/api/knowledge_base/suggestions/categories`
- `/api/knowledge_base/suggestions/context`
- `/api/knowledge_base/suggestions/tags`
- `/api/knowledge_base/synthesis/log`
- `/api/knowledge_base/system-docs/categories`
- `/api/knowledge_base/system-docs/category/{category_path}`
- `/api/knowledge_base/system-docs/{doc_id}`
- `/api/knowledge_base/system/insights`
- `/api/knowledge_base/tags`
- `/api/knowledge_base/tags/bulk`
- `/api/knowledge_base/tags/merge`
- `/api/knowledge_base/tags/search`
- `/api/knowledge_base/tags/{tag_name}`
- `/api/knowledge_base/tags/{tag_name}/facts`
- `/api/knowledge_base/tags/{tag_name}/info`
- `/api/knowledge_base/tags/{tag_name}/style`
- `/api/knowledge_base/test_categories_main`
- `/api/knowledge_base/upload`
- `/api/knowledge_base/upload/limit`
- `/api/knowledge_base/uploads`
- `/api/knowledge_base/uploads/expired`
- `/api/knowledge_base/uploads/expired/{upload_id}`
- `/api/knowledge_base/uploads/limits`
- `/api/knowledge_base/uploads/{upload_id}`
- `/api/knowledge_base/uploads/{upload_id}/chunks`
- `/api/knowledge_base/uploads/{upload_id}/complete`
- `/api/knowledge_base/url`
- `/api/knowledge_base/vectorization_status`
- `/api/knowledge_base/vectorize_documents`
- `/api/knowledge_base/vectorize_fact/{fact_id}`
- `/api/knowledge_base/vectorize_facts`
- `/api/knowledge_base/vectorize_facts/background`
- `/api/knowledge_base/vectorize_facts/status`
- `/api/knowledge_base/vectorize_job/{job_id}`
- `/api/knowledge_base/vectorize_jobs/failed`
- `/api/knowledge_base/vectorize_jobs/failed/clear`
- `/api/knowledge_base/vectorize_jobs/{job_id}`
- `/api/knowledge_base/vectorize_jobs/{job_id}/retry`
- `/api/knowledge_base/verification/config`
- `/api/knowledge_base/verification/pending`
- `/api/knowledge_base/verification/{fact_id}/approve`
- `/api/knowledge_base/verification/{fact_id}/reject`
- `/api/knowledge_base/verify-claim`
- `/api/knowledge_base/watch-folders`
- `/api/knowledge_base/watch-folders/stats`
- `/api/knowledge_base/watch-folders/{folder_id}`
- `/api/knowledge_base/watch-folders/{folder_id}/control`

## /api/llc

- `/api/llc/adapters`
- `/api/llc/agent-hires`
- `/api/llc/agent/attachments`
- `/api/llc/agent/comments`
- `/api/llc/agent/context/{item_id}`
- `/api/llc/agent/cost-events`
- `/api/llc/agent/heartbeat/report`
- `/api/llc/agent/peers/search`
- `/api/llc/agent/products`
- `/api/llc/agent/wiki/entries`
- `/api/llc/agent/work-items/next`
- `/api/llc/agent/work-items/{item_id}/status`
- `/api/llc/agents`
- `/api/llc/agents/{agent_id}/api-keys`
- `/api/llc/agents/{agent_id}/api-keys/{key_id}`
- `/api/llc/agents/{agent_id}/diary`
- `/api/llc/agents/{agent_id}/heartbeat/trigger`
- `/api/llc/agents/{agent_id}/runs`
- `/api/llc/agents/{agent_id}/runs/{run_id}`
- `/api/llc/agents/{agent_id}/runs/{run_id}/cancel`
- `/api/llc/agents/{agent_id}/runs/{run_id}/diff/{other_run_id}`
- `/api/llc/agents/{agent_id}/runs/{run_id}/fixture`
- `/api/llc/agents/{agent_id}/runs/{run_id}/replay`
- `/api/llc/agents/{agent_id}/runs/{run_id}/replay-log`
- `/api/llc/agents/{agent_id}/wiki/entries`
- `/api/llc/agents/{agent_id}/wiki/entries/{entry_id}`
- `/api/llc/ai-lines/me`
- `/api/llc/ai-lines/me/changes`
- `/api/llc/ai-lines/{company_id}`
- `/api/llc/ai-lines/{company_id}/changes`
- `/api/llc/approvals`
- `/api/llc/approvals/{approval_id}/decide`
- `/api/llc/backlog`
- `/api/llc/backlog/bulk-assign-sprint`
- `/api/llc/boards`
- `/api/llc/boards/kanban`
- `/api/llc/boards/sprint`
- `/api/llc/boards/{board_id}`
- `/api/llc/boards/{board_id}/items`
- `/api/llc/boards/{board_id}/move`
- `/api/llc/budget`
- `/api/llc/budget/{agent_id}`
- `/api/llc/budget/{agent_id}/ingest`
- `/api/llc/budget/{agent_id}/limit`
- `/api/llc/companies/`
- `/api/llc/companies/{company_id}`
- `/api/llc/companies/{company_id}/activate`
- `/api/llc/companies/{company_id}/activity`
- `/api/llc/companies/{company_id}/agent-hires`
- `/api/llc/companies/{company_id}/agents/search`
- `/api/llc/companies/{company_id}/ancestry`
- `/api/llc/companies/{company_id}/approvals/pending-count`
- `/api/llc/companies/{company_id}/archive`
- `/api/llc/companies/{company_id}/backlog/reorder`
- `/api/llc/companies/{company_id}/ceo`
- `/api/llc/companies/{company_id}/controls/agents/{agent_id}/heartbeat`
- `/api/llc/companies/{company_id}/controls/agents/{agent_id}/pause`
- `/api/llc/companies/{company_id}/controls/agents/{agent_id}/resume`
- `/api/llc/companies/{company_id}/controls/agents/{agent_id}/terminate`
- `/api/llc/companies/{company_id}/controls/pause-all`
- `/api/llc/companies/{company_id}/controls/resume-all`
- `/api/llc/companies/{company_id}/controls/sprints/{sprint_id}/pause`
- `/api/llc/companies/{company_id}/controls/sprints/{sprint_id}/resume`
- `/api/llc/companies/{company_id}/costs/by-agent-model`
- `/api/llc/companies/{company_id}/decisions`
- `/api/llc/companies/{company_id}/decisions/search`
- `/api/llc/companies/{company_id}/export/snapshot`
- `/api/llc/companies/{company_id}/export/template`
- `/api/llc/companies/{company_id}/kb/ancestry-collections`
- `/api/llc/companies/{company_id}/labels`
- `/api/llc/companies/{company_id}/labels/work-items/{work_item_id}/labels`
- `/api/llc/companies/{company_id}/labels/work-items/{work_item_id}/labels/{label_id}`
- `/api/llc/companies/{company_id}/labels/{label_id}`
- `/api/llc/companies/{company_id}/members`
- `/api/llc/companies/{company_id}/members/{user_id}`
- `/api/llc/companies/{company_id}/offboard`
- `/api/llc/companies/{company_id}/org-chart`
- `/api/llc/companies/{company_id}/pm-config`
- `/api/llc/companies/{company_id}/pm-config/test`
- `/api/llc/companies/{company_id}/portfolios`
- `/api/llc/companies/{company_id}/process-nodes`
- `/api/llc/companies/{company_id}/project-backfill`
- `/api/llc/companies/{company_id}/projects`
- `/api/llc/companies/{company_id}/review-gate-policies`
- `/api/llc/companies/{company_id}/review-gate-policies/{policy_id}`
- `/api/llc/companies/{company_id}/routines`
- `/api/llc/companies/{company_id}/suspend`
- `/api/llc/companies/{company_id}/teams`
- `/api/llc/companies/{company_id}/teams/{team_id}`
- `/api/llc/companies/{company_id}/teams/{team_id}/members/{user_id}`
- `/api/llc/companies/{company_id}/tool-nodes`
- `/api/llc/companies/{company_id}/tree`
- `/api/llc/companies/{company_id}/work-items/executor-rollup`
- `/api/llc/company-os/processes`
- `/api/llc/company-os/processes/{process_key}`
- `/api/llc/company-os/roles/{role_id}/skills`
- `/api/llc/company-os/roles/{role_id}/skills/{grant_id}`
- `/api/llc/company-os/workflow-plans`
- `/api/llc/company-os/workflow-plans/{plan_key}`
- `/api/llc/company-os/workflow-plans/{plan_key}/approval-policies`
- `/api/llc/company-os/workflow-plans/{plan_key}/approve`
- `/api/llc/company-os/workflow-plans/{plan_key}/by-hand-acknowledgement`
- `/api/llc/company-os/workflow-plans/{plan_key}/convert`
- `/api/llc/company-os/workflow-plans/{plan_key}/convert/preview`
- `/api/llc/company-os/workflow-plans/{plan_key}/convert/retry-ai-line-proposals`
- `/api/llc/company-os/workflow-plans/{plan_key}/edge-cases/{edge_case_key}`
- `/api/llc/company-os/workflow-plans/{plan_key}/edges`
- `/api/llc/company-os/workflow-plans/{plan_key}/edges/{from_step}/{to_step}`
- `/api/llc/company-os/workflow-plans/{plan_key}/gate`
- `/api/llc/company-os/workflow-plans/{plan_key}/handoffs/{handoff_key}`
- `/api/llc/company-os/workflow-plans/{plan_key}/lanes`
- `/api/llc/company-os/workflow-plans/{plan_key}/lanes/{lane_key}`
- `/api/llc/company-os/workflow-plans/{plan_key}/map`
- `/api/llc/company-os/workflow-plans/{plan_key}/map/validate`
- `/api/llc/company-os/workflow-plans/{plan_key}/one-number`
- `/api/llc/company-os/workflow-plans/{plan_key}/one-number/candidates`
- `/api/llc/company-os/workflow-plans/{plan_key}/revisions/{revision}`
- `/api/llc/company-os/workflow-plans/{plan_key}/steps`
- `/api/llc/company-os/workflow-plans/{plan_key}/steps/{step_key}`
- `/api/llc/company-os/workflow-plans/{plan_key}/steps/{step_key}/breakdown`
- `/api/llc/company-os/workflow-plans/{plan_key}/steps/{step_key}/edge-cases`
- `/api/llc/company-os/workflow-plans/{plan_key}/steps/{step_key}/metric`
- `/api/llc/company-os/workflow-plans/{plan_key}/sub-steps/{sub_step_key}`
- `/api/llc/company-os/workflows`
- `/api/llc/company-os/workflows/{workflow_id}`
- `/api/llc/company-os/workflows/{workflow_id}/graph`
- `/api/llc/company-os/workflows/{workflow_id}/graph/validate`
- `/api/llc/company-os/workflows/{workflow_id}/validation`
- `/api/llc/contacts/directory`
- `/api/llc/contacts/directory/duplicates`
- `/api/llc/contacts/{company_id}`
- `/api/llc/contacts/{company_id}/directory/{contact_id}`
- `/api/llc/contacts/{company_id}/involved`
- `/api/llc/contacts/{company_id}/merge`
- `/api/llc/contacts/{company_id}/{contact_id}`
- `/api/llc/context/{item_id}`
- `/api/llc/cost-events`
- `/api/llc/costs/by-agent-model`
- `/api/llc/costs/quota-windows`
- `/api/llc/costs/step-rollup`
- `/api/llc/findings/policy`
- `/api/llc/findings/proposals/{proposal_id}/dismiss`
- `/api/llc/findings/proposals/{proposal_id}/promote`
- `/api/llc/goals`
- `/api/llc/goals/tree`
- `/api/llc/goals/{goal_id}`
- `/api/llc/goals/{goal_id}/ancestors`
- `/api/llc/goals/{goal_id}/children`
- `/api/llc/goals/{goal_id}/tasks`
- `/api/llc/health`
- `/api/llc/health/probe`
- `/api/llc/heartbeat-runs`
- `/api/llc/import/execute`
- `/api/llc/import/preview`
- `/api/llc/portfolios/{portfolio_id}`
- `/api/llc/portfolios/{portfolio_id}/programs`
- `/api/llc/programs/{program_id}`
- `/api/llc/programs/{program_id}/projects`
- `/api/llc/projects/with-repos`
- `/api/llc/projects/{project_id}`
- `/api/llc/projects/{project_id}/archive`
- `/api/llc/projects/{project_id}/dispose`
- `/api/llc/projects/{project_id}/findings/proposals`
- `/api/llc/projects/{project_id}/findings/scan`
- `/api/llc/projects/{project_id}/knowledge`
- `/api/llc/projects/{project_id}/repo`
- `/api/llc/projects/{project_id}/restore`
- `/api/llc/projects/{project_id}/sprints`
- `/api/llc/projects/{project_id}/timeline`
- `/api/llc/projects/{project_id}/velocity`
- `/api/llc/reporting-lines/{company_id}/{subject_type}/{subject_id}`
- `/api/llc/reporting-lines/{company_id}/{subject_type}/{subject_id}/reports`
- `/api/llc/roles/{company_id}`
- `/api/llc/roles/{company_id}/{role_id}`
- `/api/llc/roles/{company_id}/{role_id}/credentials`
- `/api/llc/roles/{company_id}/{role_id}/credentials/{secret_id}`
- `/api/llc/roles/{company_id}/{role_id}/holders`
- `/api/llc/roles/{company_id}/{role_id}/holders/{assignment_id}`
- `/api/llc/roles/{company_id}/{role_id}/permissions`
- `/api/llc/roles/{company_id}/{role_id}/permissions/{permission}`
- `/api/llc/roles/{company_id}/{role_id}/rate`
- `/api/llc/roles/{company_id}/{role_id}/tools`
- `/api/llc/roles/{company_id}/{role_id}/tools/{tool_name}`
- `/api/llc/roles/{company_id}/{role_id}/workflows`
- `/api/llc/roles/{company_id}/{role_id}/workflows/{workflow_id}`
- `/api/llc/roles/{company_id}/{role_id}/workflows/{workflow_id}/cost`
- `/api/llc/routines/{routine_id}`
- `/api/llc/routines/{routine_id}/runs`
- `/api/llc/routines/{routine_id}/trigger`
- `/api/llc/secrets/{company_id}`
- `/api/llc/secrets/{company_id}/{name}`
- `/api/llc/sprints/{sprint_id}`
- `/api/llc/sprints/{sprint_id}/agent-scorecard`
- `/api/llc/sprints/{sprint_id}/burndown`
- `/api/llc/sprints/{sprint_id}/capacity`
- `/api/llc/sprints/{sprint_id}/close`
- `/api/llc/sprints/{sprint_id}/summary`
- `/api/llc/templates/`
- `/api/llc/templates/built-in`
- `/api/llc/templates/built-in/{template_key}`
- `/api/llc/templates/search`
- `/api/llc/templates/{template_id}`
- `/api/llc/templates/{template_id}/import`
- `/api/llc/tools/{company_id}`
- `/api/llc/tools/{company_id}/{tool_name}`
- `/api/llc/tools/{company_id}/{tool_name}/usage`
- `/api/llc/webhooks/github`
- `/api/llc/work-items`
- `/api/llc/work-items/hierarchy-rules`
- `/api/llc/work-items/hierarchy-violations`
- `/api/llc/work-items/suggest-ac`
- `/api/llc/work-items/{work_item_id}`
- `/api/llc/work-items/{work_item_id}/activity`
- `/api/llc/work-items/{work_item_id}/attachments`
- `/api/llc/work-items/{work_item_id}/attachments/{attachment_id}`
- `/api/llc/work-items/{work_item_id}/attachments/{attachment_id}/download`
- `/api/llc/work-items/{work_item_id}/attachments/{attachment_id}/text`
- `/api/llc/work-items/{work_item_id}/checkout`
- `/api/llc/work-items/{work_item_id}/claim`
- `/api/llc/work-items/{work_item_id}/comments`
- `/api/llc/work-items/{work_item_id}/coworker`
- `/api/llc/work-items/{work_item_id}/handoff-brief`
- `/api/llc/work-items/{work_item_id}/handoff/to-agent`
- `/api/llc/work-items/{work_item_id}/handoff/to-human`
- `/api/llc/work-items/{work_item_id}/link-pr`
- `/api/llc/work-items/{work_item_id}/products`
- `/api/llc/work-items/{work_item_id}/relations`
- `/api/llc/work-items/{work_item_id}/relations/{relation_id}`
- `/api/llc/work-items/{work_item_id}/release`
- `/api/llc/work-items/{work_item_id}/review/approve`
- `/api/llc/work-items/{work_item_id}/review/request-changes`
- `/api/llc/work-items/{work_item_id}/transition`
- `/api/llc/work-items/{work_item_id}/unclaim`
- `/api/llc/workflows/{company_id}`
- `/api/llc/workflows/{company_id}/{workflow_id}`

## /api/llm

- `/api/llm/config`
- `/api/llm/current`
- `/api/llm/embedding`
- `/api/llm/embedding/models`
- `/api/llm/fallback-status`
- `/api/llm/health/providers`
- `/api/llm/health/providers/clear-cache`
- `/api/llm/health/providers/{provider_name}`
- `/api/llm/models`
- `/api/llm/provider`
- `/api/llm/providers`
- `/api/llm/providers/{provider_name}/test`
- `/api/llm/status`
- `/api/llm/status/comprehensive`
- `/api/llm/status/quick`
- `/api/llm/switch`
- `/api/llm/test_connection`
- `/api/llm/tiered-routing/config`
- `/api/llm/tiered-routing/metrics`
- `/api/llm/tiered-routing/metrics/reset`

## /api/llm-auth

- `/api/llm-auth/device/initiate`
- `/api/llm-auth/device/poll`
- `/api/llm-auth/oauth/callback`
- `/api/llm-auth/oauth/initiate`
- `/api/llm-auth/providers`
- `/api/llm-auth/status/{provider_name}`
- `/api/llm-auth/{provider_name}`
- `/api/llm-auth/{provider_name}/shared`

## /api/llm-awareness

- `/api/llm-awareness/analyze-query`
- `/api/llm-awareness/capabilities`
- `/api/llm-awareness/context`
- `/api/llm-awareness/export`
- `/api/llm-awareness/inject-context`
- `/api/llm-awareness/metrics`
- `/api/llm-awareness/phase-info`
- `/api/llm-awareness/status`
- `/api/llm-awareness/summary/text`

## /api/llm-keys

- `/api/llm-keys/issue`
- `/api/llm-keys/list`
- `/api/llm-keys/revoke`
- `/api/llm-keys/rotate`

## /api/llm-optimization

- `/api/llm-optimization/config`
- `/api/llm-optimization/inference/metrics`
- `/api/llm-optimization/inference/provider/{provider_type}/optimizations`
- `/api/llm-optimization/inference/settings`
- `/api/llm-optimization/models/available`
- `/api/llm-optimization/models/benchmark/{model_name}`
- `/api/llm-optimization/models/comparison`
- `/api/llm-optimization/models/performance/history/{model_name}`
- `/api/llm-optimization/models/performance/track`
- `/api/llm-optimization/models/select`
- `/api/llm-optimization/optimization/suggestions`
- `/api/llm-optimization/system/resources`

## /api/llm-patterns

- `/api/llm-patterns/analyze`
- `/api/llm-patterns/cache-opportunities`
- `/api/llm-patterns/category-distribution`
- `/api/llm-patterns/cost-breakdown`
- `/api/llm-patterns/model-comparison`
- `/api/llm-patterns/recommendations`
- `/api/llm-patterns/record`
- `/api/llm-patterns/stats`

## /api/log-forwarding

- `/api/log-forwarding/auto-start`
- `/api/log-forwarding/destination-types`
- `/api/log-forwarding/destinations`
- `/api/log-forwarding/destinations/{name}`
- `/api/log-forwarding/destinations/{name}/test`
- `/api/log-forwarding/known-hosts`
- `/api/log-forwarding/start`
- `/api/log-forwarding/status`
- `/api/log-forwarding/stop`
- `/api/log-forwarding/test-all`

## /api/log-patterns

- `/api/log-patterns/hotspots`
- `/api/log-patterns/mine`
- `/api/log-patterns/pattern/{pattern_id}`
- `/api/log-patterns/realtime`
- `/api/log-patterns/stats`

## /api/logs

- `/api/logs/clear/{filename}`
- `/api/logs/combined`
- `/api/logs/container/{service}`
- `/api/logs/list`
- `/api/logs/read/{filename}`
- `/api/logs/recent`
- `/api/logs/search`
- `/api/logs/sources`
- `/api/logs/stream/{filename}`

## /api/long-running

- `/api/long-running/`
- `/api/long-running/codebase/index`
- `/api/long-running/knowledge-base/populate`
- `/api/long-running/migrate/existing`
- `/api/long-running/security/scan`
- `/api/long-running/testing/comprehensive`
- `/api/long-running/{operation_id}`
- `/api/long-running/{operation_id}/cancel`
- `/api/long-running/{operation_id}/resume`

## /api/manual

- `/api/manual/mcp/get_doc_index`
- `/api/manual/mcp/lookup_man_page`
- `/api/manual/mcp/search_man_pages`
- `/api/manual/mcp/tools`

## /api/marketplace

- `/api/marketplace/catalog`
- `/api/marketplace/catalog/{plugin_name}`
- `/api/marketplace/categories`
- `/api/marketplace/install`
- `/api/marketplace/install/{plugin_name}`
- `/api/marketplace/installed`

## /api/marketplace-sources

- `/api/marketplace-sources`
- `/api/marketplace-sources/{source_id}`

## /api/mcp

- `/api/mcp/`
- `/api/mcp/bridges`
- `/api/mcp/bridges/{name}/disable`
- `/api/mcp/bridges/{name}/enable`
- `/api/mcp/bridges/{name}/reload`
- `/api/mcp/cache/invalidate`
- `/api/mcp/cache/stats`
- `/api/mcp/external_servers`
- `/api/mcp/external_servers/{server_id}`
- `/api/mcp/health`
- `/api/mcp/stats`
- `/api/mcp/tokens`
- `/api/mcp/tokens/{token_id}`
- `/api/mcp/tool`
- `/api/mcp/tools`
- `/api/mcp/tools/{bridge_name}/{tool_name}`

## /api/memory

- `/api/memory/entities`
- `/api/memory/entities/all`
- `/api/memory/entities/orphans`
- `/api/memory/entities/{entity_id}`
- `/api/memory/entities/{entity_id}/invalidate`
- `/api/memory/entities/{entity_id}/observations`
- `/api/memory/entities/{entity_id}/relations`
- `/api/memory/graph`
- `/api/memory/lifecycle`
- `/api/memory/privacy/export`
- `/api/memory/privacy/forget-everywhere/{memory_id}`
- `/api/memory/privacy/list`
- `/api/memory/privacy/{store}/{memory_id}`
- `/api/memory/relations`
- `/api/memory/relations/invalidate`
- `/api/memory/search`

## /api/metrics

- `/api/metrics/dashboard`
- `/api/metrics/export/system`
- `/api/metrics/export/workflow`
- `/api/metrics/performance/summary`
- `/api/metrics/prometheus`
- `/api/metrics/system/current`
- `/api/metrics/system/history`
- `/api/metrics/system/monitoring/start`
- `/api/metrics/system/monitoring/stop`
- `/api/metrics/system/summary`
- `/api/metrics/workflow/{workflow_id}`

## /api/models

- `/api/models/available`

## /api/monitoring

- `/api/monitoring/alerts`
- `/api/monitoring/alerts/alertmanager`
- `/api/monitoring/alerts/check`
- `/api/monitoring/claude-api/status`
- `/api/monitoring/dashboard`
- `/api/monitoring/dashboard/overview`
- `/api/monitoring/export/metrics`
- `/api/monitoring/github/status`
- `/api/monitoring/gpu/benchmark`
- `/api/monitoring/gpu/capabilities`
- `/api/monitoring/gpu/config`
- `/api/monitoring/gpu/efficiency`
- `/api/monitoring/gpu/optimize`
- `/api/monitoring/hardware/gpu`
- `/api/monitoring/hardware/npu`
- `/api/monitoring/hardware/system`
- `/api/monitoring/metrics/current`
- `/api/monitoring/metrics/history`
- `/api/monitoring/metrics/query`
- `/api/monitoring/optimization/recommendations`
- `/api/monitoring/services/health`
- `/api/monitoring/start`
- `/api/monitoring/status`
- `/api/monitoring/stop`
- `/api/monitoring/test/performance`
- `/api/monitoring/thresholds/update`

## /api/multimodal

- `/api/multimodal/embeddings/generate`
- `/api/multimodal/fusion/combine`
- `/api/multimodal/performance/batch-size`
- `/api/multimodal/performance/optimize`
- `/api/multimodal/performance/stats`
- `/api/multimodal/performance/summary`
- `/api/multimodal/process/audio`
- `/api/multimodal/process/image`
- `/api/multimodal/process/text`
- `/api/multimodal/search/cross-modal`
- `/api/multimodal/stats`

## /api/nl-database

- `/api/nl-database/history`
- `/api/nl-database/query`
- `/api/nl-database/schema`
- `/api/nl-database/train`

## /api/nl-search

- `/api/nl-search/domains`
- `/api/nl-search/explain`
- `/api/nl-search/intents`
- `/api/nl-search/parse`
- `/api/nl-search/search`
- `/api/nl-search/suggestions`

## /api/npu

- `/api/npu/assigned-unpaired-workers`
- `/api/npu/health`
- `/api/npu/load-balancing`
- `/api/npu/pool/reload`
- `/api/npu/pool/stats`
- `/api/npu/pool/workers`
- `/api/npu/status`
- `/api/npu/workers`
- `/api/npu/workers/bootstrap`
- `/api/npu/workers/heartbeat`
- `/api/npu/workers/pair`
- `/api/npu/workers/{worker_id}`
- `/api/npu/workers/{worker_id}/logging`
- `/api/npu/workers/{worker_id}/metrics`
- `/api/npu/workers/{worker_id}/repair`
- `/api/npu/workers/{worker_id}/test`
- `/api/npu/workers/{worker_id}/unpair`

## /api/npu-search

- `/api/npu-search/benchmark`
- `/api/npu-search/hardware/status`
- `/api/npu-search/optimize`
- `/api/npu-search/performance/analytics`
- `/api/npu-search/semantic`
- `/api/npu-search/test/connectivity`

## /api/onboarding

- `/api/onboarding/apply`
- `/api/onboarding/doctor`
- `/api/onboarding/presets`
- `/api/onboarding/status`

## /api/orchestrator

- `/api/orchestrator/agents/performance`
- `/api/orchestrator/agents/recommend`
- `/api/orchestrator/capabilities`
- `/api/orchestrator/examples`
- `/api/orchestrator/status`
- `/api/orchestrator/strategies`
- `/api/orchestrator/workflow/active`
- `/api/orchestrator/workflow/execute`
- `/api/orchestrator/workflow/plan`

## /api/overseer

- `/api/overseer/query/{session_id}`
- `/api/overseer/status/{session_id}`

## /api/package-managers

- `/api/package-managers`

## /api/pattern-learning

- `/api/pattern-learning/active-learning`
- `/api/pattern-learning/confidence`
- `/api/pattern-learning/feedback`
- `/api/pattern-learning/learn`
- `/api/pattern-learning/metrics`
- `/api/pattern-learning/patterns`
- `/api/pattern-learning/patterns/{pattern_id}/history`

## /api/performance

- `/api/performance/analyze`
- `/api/performance/analyze-content`
- `/api/performance/categories`
- `/api/performance/history`
- `/api/performance/hotspots`
- `/api/performance/patterns`
- `/api/performance/patterns/{pattern_id}`
- `/api/performance/patterns/{pattern_id}/toggle`
- `/api/performance/summary`

## /api/permissions

- `/api/permissions/check`
- `/api/permissions/memory`
- `/api/permissions/memory/stats`
- `/api/permissions/memory/{project_path}`
- `/api/permissions/mode`
- `/api/permissions/rules`
- `/api/permissions/status`

## /api/personality

- `/api/personality/active`
- `/api/personality/languages`
- `/api/personality/profiles`
- `/api/personality/profiles/{pid}`
- `/api/personality/profiles/{pid}/activate`
- `/api/personality/profiles/{pid}/reset`
- `/api/personality/status`
- `/api/personality/toggle`

## /api/phases

- `/api/phases/status`
- `/api/phases/validation/run`

## /api/playwright

- `/api/playwright/ai-propose-regions`
- `/api/playwright/automation/quick-test`
- `/api/playwright/back`
- `/api/playwright/capabilities`
- `/api/playwright/forward`
- `/api/playwright/interact`
- `/api/playwright/navigate`
- `/api/playwright/reload`
- `/api/playwright/screenshot`
- `/api/playwright/search`
- `/api/playwright/send-test-message`
- `/api/playwright/snapshot-with-regions`
- `/api/playwright/status`
- `/api/playwright/test-frontend`
- `/api/playwright/worker-screenshot`
- `/api/playwright/worker-status`

## /api/plugins

- `/api/plugins`
- `/api/plugins/audit`
- `/api/plugins/discover`
- `/api/plugins/install/git`
- `/api/plugins/install/upload`
- `/api/plugins/{plugin_name}`
- `/api/plugins/{plugin_name}/approve-capabilities`
- `/api/plugins/{plugin_name}/capabilities`
- `/api/plugins/{plugin_name}/config`
- `/api/plugins/{plugin_name}/disable`
- `/api/plugins/{plugin_name}/enable`
- `/api/plugins/{plugin_name}/env-status`
- `/api/plugins/{plugin_name}/load`
- `/api/plugins/{plugin_name}/reload`
- `/api/plugins/{plugin_name}/unload`

## /api/precommit

- `/api/precommit/categories`
- `/api/precommit/check`
- `/api/precommit/check-content`
- `/api/precommit/checks`
- `/api/precommit/checks/{check_id}`
- `/api/precommit/checks/{check_id}/toggle`
- `/api/precommit/config`
- `/api/precommit/history`
- `/api/precommit/install`
- `/api/precommit/status`
- `/api/precommit/summary`
- `/api/precommit/uninstall`

## /api/processes

- `/api/processes/spawn`
- `/api/processes/{process_id}`
- `/api/processes/{process_id}/logs`
- `/api/processes/{process_id}/signal`

## /api/project

- `/api/project/report`
- `/api/project/status`

## /api/project-state

- `/api/project-state/project/auto-progress`
- `/api/project-state/project/phase/{phase_id}/activate`
- `/api/project-state/project/phases`
- `/api/project-state/project/report`
- `/api/project-state/project/status`
- `/api/project-state/project/validate`

## /api/prometheus

- `/api/prometheus/mcp/tools`
- `/api/prometheus/mcp/{tool_name}`

## /api/prompts

- `/api/prompts/`
- `/api/prompts/cache/clear`
- `/api/prompts/{prompt_id}`
- `/api/prompts/{prompt_id}/revert`

## /api/push

- `/api/push/subscribe`
- `/api/push/unsubscribe`
- `/api/push/vapid-public-key`

## /api/quality

- `/api/quality/complexity`
- `/api/quality/drill-down/{category}`
- `/api/quality/export`
- `/api/quality/health-score`
- `/api/quality/metrics`
- `/api/quality/patterns`
- `/api/quality/remediation-deltas`
- `/api/quality/snapshot`
- `/api/quality/trends`

## /api/redis

- `/api/redis/config`
- `/api/redis/mcp/call`
- `/api/redis/mcp/tools`
- `/api/redis/mcp/{tool_name}`
- `/api/redis/status`
- `/api/redis/test_connection`

## /api/redis-service

- `/api/redis-service/restart`
- `/api/redis-service/start`
- `/api/redis-service/status`
- `/api/redis-service/stop`

## /api/registry

- `/api/registry/endpoints`
- `/api/registry/router/{router_name}`
- `/api/registry/routers`
- `/api/registry/tags`
- `/api/registry/tags/{tag}`
- `/api/registry/validate`

## /api/reporting

- `/api/reporting/report`
- `/api/reporting/summary`
- `/api/reporting/trends`

## /api/research

- `/api/research`

## /api/research-browser

- `/api/research-browser/browser/{session_id}`
- `/api/research-browser/chat-session`
- `/api/research-browser/chat-session/{conversation_id}`
- `/api/research-browser/session/action`
- `/api/research-browser/session/{session_id}`
- `/api/research-browser/session/{session_id}/mhtml/{filename}`
- `/api/research-browser/session/{session_id}/navigate`
- `/api/research-browser/session/{session_id}/status`
- `/api/research-browser/sessions`
- `/api/research-browser/url`

## /api/resilience

- `/api/resilience/circuit-breakers`
- `/api/resilience/circuit-breakers/{service_name}/reset`
- `/api/resilience/error-budgets`
- `/api/resilience/error-budgets/{component}/reset`

## /api/rum

- `/api/rum/clear`
- `/api/rum/config`
- `/api/rum/disable`
- `/api/rum/event`
- `/api/rum/export`
- `/api/rum/metrics`
- `/api/rum/status`

## /api/runs

- `/api/runs/{run_id}/jwt/refresh`

## /api/sandbox

- `/api/sandbox/examples`
- `/api/sandbox/execute`
- `/api/sandbox/execute/batch`
- `/api/sandbox/execute/script`
- `/api/sandbox/files/create_directory`
- `/api/sandbox/files/delete`
- `/api/sandbox/files/preview`
- `/api/sandbox/files/rename`
- `/api/sandbox/files/stats`
- `/api/sandbox/files/tree`
- `/api/sandbox/files/view/{file_path}`
- `/api/sandbox/security-levels`
- `/api/sandbox/stats`

## /api/scheduler

- `/api/scheduler/batch-schedule`
- `/api/scheduler/queue`
- `/api/scheduler/queue/control`
- `/api/scheduler/schedule`
- `/api/scheduler/start`
- `/api/scheduler/stats`
- `/api/scheduler/status`
- `/api/scheduler/stop`
- `/api/scheduler/templates/schedule/{template_id}`
- `/api/scheduler/workflows`
- `/api/scheduler/workflows/{workflow_id}`
- `/api/scheduler/workflows/{workflow_id}/reschedule`

## /api/scrape-templates

- `/api/scrape-templates/`
- `/api/scrape-templates/{template_id}`
- `/api/scrape-templates/{template_id}/run`

## /api/secrets

- `/api/secrets/`
- `/api/secrets/chat/{chat_id}`
- `/api/secrets/chat/{chat_id}/cleanup`
- `/api/secrets/stats`
- `/api/secrets/status`
- `/api/secrets/transfer`
- `/api/secrets/types`
- `/api/secrets/{secret_id}`

## /api/security

- `/api/security/approve-command`
- `/api/security/assessments`
- `/api/security/assessments/{assessment_id}`
- `/api/security/assessments/{assessment_id}/error`
- `/api/security/assessments/{assessment_id}/findings`
- `/api/security/assessments/{assessment_id}/hosts`
- `/api/security/assessments/{assessment_id}/parse`
- `/api/security/assessments/{assessment_id}/phase`
- `/api/security/assessments/{assessment_id}/ports`
- `/api/security/assessments/{assessment_id}/recover`
- `/api/security/assessments/{assessment_id}/summary`
- `/api/security/assessments/{assessment_id}/vulnerabilities`
- `/api/security/audit-log`
- `/api/security/command-history`
- `/api/security/domain-security/stats`
- `/api/security/pending-approvals`
- `/api/security/phases`
- `/api/security/status`
- `/api/security/threat-intel/check-url`
- `/api/security/threat-intel/status`

## /api/self

- `/api/self/capabilities`

## /api/sequential_thinking

- `/api/sequential_thinking/mcp/sequential_thinking`
- `/api/sequential_thinking/mcp/tools`
- `/api/sequential_thinking/sessions`
- `/api/sequential_thinking/sessions/{session_id}`

## /api/service-messages

- `/api/service-messages/chain/{correlation_id}`
- `/api/service-messages/latest`
- `/api/service-messages/{msg_id}`

## /api/service-monitor

- `/api/service-monitor/services`
- `/api/service-monitor/vms/status`

## /api/services

- `/api/services/services`
- `/api/services/services/health`
- `/api/services/version`
- `/api/services/vms/status`

## /api/sessions

- `/api/sessions/invitations/mine`
- `/api/sessions/{session_id}/checkpoints`
- `/api/sessions/{session_id}/events`
- `/api/sessions/{session_id}/invitations/respond`
- `/api/sessions/{session_id}/invite`
- `/api/sessions/{session_id}/participants`
- `/api/sessions/{session_id}/presence`
- `/api/sessions/{session_id}/remove`
- `/api/sessions/{session_id}/secrets/share`
- `/api/sessions/{session_id}/thinking-preferences`

## /api/settings

- `/api/settings/`
- `/api/settings/backend`
- `/api/settings/clear-cache`
- `/api/settings/config`
- `/api/settings/hardware-priority`
- `/api/settings/rbac/initialize`
- `/api/settings/rbac/status`
- `/api/settings/rbac/status/{task_id}`
- `/api/settings/settings`
- `/api/settings/sync`
- `/api/settings/telemetry`
- `/api/settings/telemetry/prompt-shown`
- `/api/settings/updates/check`
- `/api/settings/updates/run`
- `/api/settings/updates/status`
- `/api/settings/updates/status/{task_id}`
- `/api/settings/updates/worker-status`

## /api/skills

- `/api/skills/`
- `/api/skills/bundles`
- `/api/skills/bundles/{bundle_id}/enable`
- `/api/skills/catalog`
- `/api/skills/catalog/{name}/install`
- `/api/skills/categories`
- `/api/skills/governance/`
- `/api/skills/governance/approvals`
- `/api/skills/governance/approvals/{approval_id}`
- `/api/skills/governance/drafts`
- `/api/skills/governance/drafts/{skill_id}/promote`
- `/api/skills/governance/drafts/{skill_id}/test`
- `/api/skills/governance/gaps`
- `/api/skills/hub/install`
- `/api/skills/hub/install/{skill_id}`
- `/api/skills/hub/installed`
- `/api/skills/hub/search`
- `/api/skills/hub/updates`
- `/api/skills/initialize`
- `/api/skills/repos`
- `/api/skills/repos/`
- `/api/skills/repos/{repo_id}/browse`
- `/api/skills/repos/{repo_id}/sync`
- `/api/skills/traces`
- `/api/skills/{name}`
- `/api/skills/{name}/actions`
- `/api/skills/{name}/config`
- `/api/skills/{name}/disable`
- `/api/skills/{name}/enable`
- `/api/skills/{name}/execute`
- `/api/skills/{name}/feedback`
- `/api/skills/{name}/health`
- `/api/skills/{name}/metrics`
- `/api/skills/{name}/suggestions`

## /api/slm

- `/api/slm/deployments`
- `/api/slm/deployments/docker`
- `/api/slm/deployments/{deployment_id}`
- `/api/slm/deployments/{deployment_id}/cancel`
- `/api/slm/deployments/{deployment_id}/execute`
- `/api/slm/deployments/{deployment_id}/rollback`

## /api/startup

- `/api/startup/phase`
- `/api/startup/status`

## /api/state-tracking

- `/api/state-tracking/change`
- `/api/state-tracking/changes`
- `/api/state-tracking/export`
- `/api/state-tracking/metrics/all`
- `/api/state-tracking/milestones`
- `/api/state-tracking/phase-history/{phase_name}`
- `/api/state-tracking/report`
- `/api/state-tracking/snapshot`
- `/api/state-tracking/status`
- `/api/state-tracking/summary`
- `/api/state-tracking/trends/{metric}`

## /api/stream-ai-stack

- `/api/stream-ai-stack`

## /api/structured_thinking

- `/api/structured_thinking/mcp/clear_history`
- `/api/structured_thinking/mcp/generate_summary`
- `/api/structured_thinking/mcp/process_thought`
- `/api/structured_thinking/mcp/tools`
- `/api/structured_thinking/sessions`
- `/api/structured_thinking/sessions/{session_id}`

## /api/system

- `/api/system/admin_check`
- `/api/system/backup/status`
- `/api/system/cache/activity`
- `/api/system/cache/clear/{cache_name}`
- `/api/system/cache/coordinator/stats`
- `/api/system/cache/evict`
- `/api/system/cache/stats`
- `/api/system/dynamic_import`
- `/api/system/frontend-config`
- `/api/system/health`
- `/api/system/health/detailed`
- `/api/system/health/probes`
- `/api/system/info`
- `/api/system/metrics`
- `/api/system/prompt_reload`
- `/api/system/reload_config`
- `/api/system/system/health`

## /api/system-validation

- `/api/system-validation/validate/benchmark`
- `/api/system-validation/validate/component/{component_name}`
- `/api/system-validation/validate/comprehensive`
- `/api/system-validation/validate/quick`
- `/api/system-validation/validate/recommendations`
- `/api/system-validation/validate/status`

## /api/task-memory

- `/api/task-memory/active-tasks`
- `/api/task-memory/cleanup`
- `/api/task-memory/embeddings/cache-stats`
- `/api/task-memory/markdown/scan`
- `/api/task-memory/markdown/search`
- `/api/task-memory/markdown/{file_path}/references`
- `/api/task-memory/statistics`
- `/api/task-memory/tasks`
- `/api/task-memory/tasks/history`
- `/api/task-memory/tasks/{task_id}`
- `/api/task-memory/tasks/{task_id}/markdown-reference`

## /api/tasks

- `/api/tasks/{task_id}/workspace`

## /api/telegram

- `/api/telegram/config`
- `/api/telegram/webhook`

## /api/templates

- `/api/templates/`
- `/api/templates/templates`
- `/api/templates/templates/categories`
- `/api/templates/templates/search`
- `/api/templates/templates/secrets-usage`
- `/api/templates/templates/stats`
- `/api/templates/templates/{template_id}`
- `/api/templates/templates/{template_id}/create-workflow`
- `/api/templates/templates/{template_id}/execute`
- `/api/templates/templates/{template_id}/preview`
- `/api/templates/templates/{template_id}/validate`

## /api/terminal

- `/api/terminal/`
- `/api/terminal/audit/{session_id}`
- `/api/terminal/capabilities`
- `/api/terminal/command`
- `/api/terminal/execute`
- `/api/terminal/features`
- `/api/terminal/security`
- `/api/terminal/sessions`
- `/api/terminal/sessions/{session_id}`
- `/api/terminal/sessions/{session_id}/history`
- `/api/terminal/sessions/{session_id}/input`
- `/api/terminal/sessions/{session_id}/signal/{signal_name}`
- `/api/terminal/sessions/{session_id}/ssh-keys`
- `/api/terminal/sessions/{session_id}/ssh-keys/{key_name}/agent`
- `/api/terminal/sessions/{session_id}/ssh-keys/{key_name}/path`
- `/api/terminal/stats`
- `/api/terminal/status`
- `/api/terminal/terminal/check-tool`
- `/api/terminal/terminal/install-tool`
- `/api/terminal/terminal/package-managers`
- `/api/terminal/terminal/validate-command`

## /api/themes

- `/api/themes`
- `/api/themes/{theme_id}`
- `/api/themes/{theme_id}/assets/{rel}`
- `/api/themes/{theme_id}/theme.css`

## /api/transcriber

- `/api/transcriber/media-tickets`
- `/api/transcriber/notes/{note_id}`
- `/api/transcriber/project-speakers/{person_id}`
- `/api/transcriber/projects`
- `/api/transcriber/projects/{project_id}`
- `/api/transcriber/projects/{project_id}/recordings`
- `/api/transcriber/projects/{project_id}/speakers`
- `/api/transcriber/providers`
- `/api/transcriber/recordings/{recording_id}`
- `/api/transcriber/recordings/{recording_id}/ai/ask`
- `/api/transcriber/recordings/{recording_id}/ai/results`
- `/api/transcriber/recordings/{recording_id}/audio/chunks`
- `/api/transcriber/recordings/{recording_id}/audio/waveform`
- `/api/transcriber/recordings/{recording_id}/cancel-queued`
- `/api/transcriber/recordings/{recording_id}/export`
- `/api/transcriber/recordings/{recording_id}/kb/push`
- `/api/transcriber/recordings/{recording_id}/kb/status`
- `/api/transcriber/recordings/{recording_id}/media-ticket`
- `/api/transcriber/recordings/{recording_id}/progress`
- `/api/transcriber/recordings/{recording_id}/rerun`
- `/api/transcriber/recordings/{recording_id}/speaker-suggestions`
- `/api/transcriber/recordings/{recording_id}/transcript`
- `/api/transcriber/recordings/{recording_id}/versions`
- `/api/transcriber/recordings/{recording_id}/versions/{version}/restore`
- `/api/transcriber/segments/join`
- `/api/transcriber/segments/{segment_id}`
- `/api/transcriber/segments/{segment_id}/notes`
- `/api/transcriber/segments/{segment_id}/speaker`
- `/api/transcriber/segments/{segment_id}/split`
- `/api/transcriber/speakers/merge`
- `/api/transcriber/speakers/{speaker_id}`
- `/api/transcriber/speakers/{speaker_id}/link`

## /api/transcripts

- `/api/transcripts/{transcript_id}/kb-push`

## /api/translate

- `/api/translate`

## /api/triggers

- `/api/triggers`
- `/api/triggers/webhook/{trigger_id}`
- `/api/triggers/{trigger_id}`

## /api/usage

- `/api/usage/by-user`
- `/api/usage/by-user/{user_id}`
- `/api/usage/export/csv`
- `/api/usage/me`
- `/api/usage/record`
- `/api/usage/summary`

## /api/user

- `/api/user/provider-credentials`
- `/api/user/provider-credentials/{provider_name}`

## /api/user-management

- `/api/user-management/organizations`
- `/api/user-management/organizations/slug/{slug}`
- `/api/user-management/organizations/{org_id}`
- `/api/user-management/organizations/{org_id}/deactivate`
- `/api/user-management/organizations/{org_id}/stats`
- `/api/user-management/teams`
- `/api/user-management/teams/my-teams`
- `/api/user-management/teams/{team_id}`
- `/api/user-management/teams/{team_id}/members`
- `/api/user-management/teams/{team_id}/members/{user_id}`
- `/api/user-management/users`
- `/api/user-management/users/me`
- `/api/user-management/users/search`
- `/api/user-management/users/{user_id}`
- `/api/user-management/users/{user_id}/activate`
- `/api/user-management/users/{user_id}/admin`
- `/api/user-management/users/{user_id}/change-password`
- `/api/user-management/users/{user_id}/deactivate`
- `/api/user-management/users/{user_id}/role`
- `/api/user-management/users/{user_id}/roles/{role_id}`

## /api/users

- `/api/users/me/dashboard-layouts/{page}`
- `/api/users/me/preferences`

## /api/v2

- `/api/v2/secrets`
- `/api/v2/secrets/system`
- `/api/v2/secrets/system/{secret_id}`
- `/api/v2/secrets/system/{secret_id}/rewrap`
- `/api/v2/secrets/{secret_id}`
- `/api/v2/secrets/{secret_id}/access`
- `/api/v2/secrets/{secret_id}/dependencies`
- `/api/v2/secrets/{secret_id}/dependencies/{dependent_kind}/{dependent_id}`
- `/api/v2/secrets/{secret_id}/rewrap`
- `/api/v2/secrets/{secret_id}/share`
- `/api/v2/secrets/{secret_id}/share/{grantee}`

## /api/validate-command

- `/api/validate-command`

## /api/validation-dashboard

- `/api/validation-dashboard/alerts`
- `/api/validation-dashboard/dashboard`
- `/api/validation-dashboard/dashboard/file`
- `/api/validation-dashboard/generate`
- `/api/validation-dashboard/judge_agent_response`
- `/api/validation-dashboard/judge_status`
- `/api/validation-dashboard/judge_workflow_step`
- `/api/validation-dashboard/metrics`
- `/api/validation-dashboard/recommendations`
- `/api/validation-dashboard/report`
- `/api/validation-dashboard/status`
- `/api/validation-dashboard/trends`

## /api/verbatim-memory

- `/api/verbatim-memory/verbatim-memory/search`
- `/api/verbatim-memory/verbatim-memory/session/{session_id}`

## /api/version

- `/api/version`

## /api/video-generation

- `/api/video-generation/generate`
- `/api/video-generation/providers`
- `/api/video-generation/status/{job_id}`

## /api/vision

- `/api/vision/analyze`
- `/api/vision/automation-opportunities`
- `/api/vision/element-types`
- `/api/vision/elements`
- `/api/vision/health`
- `/api/vision/interaction-types`
- `/api/vision/layout`
- `/api/vision/ocr`
- `/api/vision/status`

## /api/vnc

- `/api/vnc/click`
- `/api/vnc/clipboard`
- `/api/vnc/connection/quality-metrics`
- `/api/vnc/connection/settings`
- `/api/vnc/desktop/context`
- `/api/vnc/drag`
- `/api/vnc/ensure-running`
- `/api/vnc/find-image`
- `/api/vnc/key`
- `/api/vnc/macro/playback`
- `/api/vnc/macro/record/start`
- `/api/vnc/macro/record/stop`
- `/api/vnc/macro/{name}`
- `/api/vnc/macros`
- `/api/vnc/mcp/check_vnc_status`
- `/api/vnc/mcp/desktop_control_status`
- `/api/vnc/mcp/desktop_keyboard_type`
- `/api/vnc/mcp/desktop_mouse_click`
- `/api/vnc/mcp/desktop_observe_state`
- `/api/vnc/mcp/desktop_screenshot`
- `/api/vnc/mcp/desktop_special_key`
- `/api/vnc/mcp/get_browser_vnc_context`
- `/api/vnc/mcp/observe_vnc_activity`
- `/api/vnc/mcp/tools`
- `/api/vnc/observations/{vnc_type}`
- `/api/vnc/ocr`
- `/api/vnc/restart`
- `/api/vnc/screenshot`
- `/api/vnc/scroll`
- `/api/vnc/session/action-log`
- `/api/vnc/session/clear-state`
- `/api/vnc/session/log-action`
- `/api/vnc/session/restore-state`
- `/api/vnc/session/save-screenshot`
- `/api/vnc/session/save-state`
- `/api/vnc/session/screenshots`
- `/api/vnc/status`
- `/api/vnc/type`
- `/api/vnc/wait-for-image`
- `/api/vnc/wait-for-text`

## /api/vnc-proxy

- `/api/vnc-proxy/desktop/endpoint`
- `/api/vnc-proxy/{vnc_type}/control/acquire`
- `/api/vnc-proxy/{vnc_type}/control/release`
- `/api/vnc-proxy/{vnc_type}/control/status`
- `/api/vnc-proxy/{vnc_type}/status`
- `/api/vnc-proxy/{vnc_type}/vnc.html`
- `/api/vnc-proxy/{vnc_type}/{path}`

## /api/voice

- `/api/voice/bundles`
- `/api/voice/clone-voice`
- `/api/voice/listen`
- `/api/voice/realtime/bundle/me`
- `/api/voice/realtime/providers`
- `/api/voice/realtime/session`
- `/api/voice/realtime/session/{session_id}/end`
- `/api/voice/realtime/session/{session_id}/response_done`
- `/api/voice/realtime/sessions`
- `/api/voice/realtime/tools`
- `/api/voice/realtime/tools/call`
- `/api/voice/speak`
- `/api/voice/synthesize`
- `/api/voice/transcribe`
- `/api/voice/users/{user_id}/bundle`
- `/api/voice/voices`
- `/api/voice/voices/create`
- `/api/voice/voices/{voice_id}`

## /api/wake_word

- `/api/wake_word/check`
- `/api/wake_word/config`
- `/api/wake_word/disable`
- `/api/wake_word/enable`
- `/api/wake_word/feedback`
- `/api/wake_word/listening/start`
- `/api/wake_word/listening/status`
- `/api/wake_word/listening/stop`
- `/api/wake_word/stats`
- `/api/wake_word/stats/reset`
- `/api/wake_word/words`
- `/api/wake_word/words/{wake_word}`

## /api/web-research

- `/api/web-research/clear-cache`
- `/api/web-research/disable`
- `/api/web-research/enable`
- `/api/web-research/reset-circuit-breakers`
- `/api/web-research/settings`
- `/api/web-research/status`
- `/api/web-research/test`
- `/api/web-research/usage-stats`

## /api/webhook

- `/api/webhook/alertmanager`
- `/api/webhook/alertmanager/health`

## /api/whatsapp

- `/api/whatsapp/config`
- `/api/whatsapp/webhook`

## /api/workflow

- `/api/workflow/execute`
- `/api/workflow/workflow/{workflow_id}`
- `/api/workflow/workflow/{workflow_id}/approve`
- `/api/workflow/workflow/{workflow_id}/status`
- `/api/workflow/workflows`

## /api/workflow-automation

- `/api/workflow-automation/active_workflows`
- `/api/workflow-automation/approve_plan`
- `/api/workflow-automation/completed_workflows`
- `/api/workflow-automation/control_workflow`
- `/api/workflow-automation/create_from_chat`
- `/api/workflow-automation/create_workflow`
- `/api/workflow-automation/notification_config/{workflow_id}`
- `/api/workflow-automation/pending_approval/{workflow_id}`
- `/api/workflow-automation/present_plan/{workflow_id}`
- `/api/workflow-automation/start_workflow/{workflow_id}`
- `/api/workflow-automation/step_approvals/{workflow_id}`
- `/api/workflow-automation/workflow_progress/{workflow_id}`
- `/api/workflow-automation/workflow_state/{workflow_id}`
- `/api/workflow-automation/workflow_status/{workflow_id}`
- `/api/workflow-automation/workflow_versions/{workflow_id}`
- `/api/workflow-automation/workflow_versions/{workflow_id}/diff`
- `/api/workflow-automation/workflow_versions/{workflow_id}/restore/{version}`

## /api/workflow-export

- `/api/workflow-export/export/{workflow_id}`
- `/api/workflow-export/import`
- `/api/workflow-export/share`
- `/api/workflow-export/share/{share_id}`
- `/api/workflow-export/share/{share_id}/clone`
- `/api/workflow-export/shares`
- `/api/workflow-export/validate`

## /api/workflow-permissions

- `/api/workflow-permissions/subject-remap-requests`

## /api/workflow-secrets

- `/api/workflow-secrets`
- `/api/workflow-secrets/{name}`

## /api/workflows

- `/api/workflows/{workflow_id}/audit`
- `/api/workflows/{workflow_id}/permissions`
- `/api/workflows/{workflow_id}/permissions/{user_id}`

## /api/workspace

- `/api/workspace/stats`
- `/api/workspace/tasks/{task_id}`
- `/api/workspace/tasks/{task_id}/create`
- `/api/workspace/tasks/{task_id}/exec`
- `/api/workspace/tasks/{task_id}/restore`
- `/api/workspace/tasks/{task_id}/snapshot`

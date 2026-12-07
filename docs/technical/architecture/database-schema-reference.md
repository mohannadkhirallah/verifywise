# Database schema reference

> Generated from the Sequelize models in `Servers/domain.layer` by listing each `@Table` and its `@Column` fields.
> The narrative is in [database-schema.md](./database-schema.md). Where the two differ, the models and migrations win.
> Tables created only by migrations (for example `organization_members`, `super_admins`, data retention, AI Gateway) have no model and are described in the narrative doc.

**Tenant column caveat:** the DDL source of truth is `Servers/database/migrations` (tenant tables: `20260226234302-tenant-tables.js`, shared tables: `20260226234301-public-schema-tables.js`). Many tenant tables carry an `organization_id` column (FK to `organizations(id)`, `ON DELETE CASCADE`) that their Sequelize model does not declare, because queries are raw SQL with an explicit `organization_id` filter. Absence of the column in a table below therefore does not mean the table is shared.

144 models in 32 domains. Types are Sequelize `DataType` names (`ENUM` values are in the model file). Foreign keys shown are those declared with `@ForeignKey`; the database may enforce more.

## Index

- [AI Trust Centre](#ai-trust-centre) — `ai_trust_center_company_description`, `ai_trust_center_compliance_badges`, `ai_trust_center_info`, `ai_trust_center_intro`, `ai_trust_center_resources`, `ai_trust_center_subprocessors`, `ai_trust_center_terms_and_contact`
- [AI Trust Index](#ai-trust-index) — `ai_trust_index_apps`, `ai_trust_index_meta`, `ai_trust_index_settings`, `ai_trust_index_tracked_apps`
- [AI approvals](#ai-approvals) — `ai_action_approvals`, `ai_approval_rules`
- [AI apps](#ai-apps) — `ai_apps`
- [AI detection](#ai-detection) — `ai_detection_findings`, `ai_detection_scans`, `ai_detection_suppressions`
- [Approval workflows](#approval-workflows) — `approval_request_step_approvals`, `approval_request_steps`, `approval_requests`, `approval_step_approvers`, `approval_workflow_steps`, `approval_workflows`
- [Automations](#automations) — `automation_actions`, `automation_actions_data`, `automation_execution_logs`, `automation_triggers`, `automation_triggers_actions`, `automations`
- [Datasets](#datasets) — `dataset_change_histories`, `dataset_model_inventories`, `dataset_projects`, `datasets`
- [Entity graph](#entity-graph) — `entity_graph_annotations`, `entity_graph_gap_rules`, `entity_graph_views`
- [Evidence and training](#evidence-and-training) — `evidence_hub`, `notes`, `trainingregistar`
- [FRIA](#fria) — `fria_assessments`, `fria_model_links`, `fria_rights`, `fria_risk_items`, `fria_snapshots`
- [Files and folders](#files-and-folders) — `file_access_logs`, `file_folder_mappings`, `file_manager`, `files`, `virtual_folders`
- [Framework: EU AI Act](#framework-eu-ai-act) — `answers_eu`, `answers_eu__risks`, `assessments`, `control_categories`, `controls`, `controls_eu`, `controls_eu__risks`, `questions`, `subcontrols`, `subcontrols_eu`, `subcontrols_eu__risks`, `subtopics`, `topics`
- [Framework: ISO 27001](#framework-iso-27001) — `annex_struct_iso27001`, `annexcontrols_iso27001`, `annexcontrols_iso27001__risks`, `annexcontrols_struct_iso27001`, `clauses_struct_iso27001`, `subclauses_iso27001`, `subclauses_iso27001__risks`, `subclauses_struct_iso27001`
- [Framework: ISO 42001](#framework-iso-42001) — `annex_struct_iso`, `annexcategory_iso`, `annexcategory_risks_iso`, `annexcategory_struct_iso`, `clause_struct_iso`, `subclause_struct_iso`, `subclauses_iso`, `subclauses_iso__risks`
- [Framework: NIST AI RMF](#framework-nist-ai-rmf) — `nist_ai_rmf_categories_struct`, `nist_ai_rmf_subcategories`
- [Frameworks (shared)](#frameworks-shared) — `frameworks`
- [Generic assessment structure](#generic-assessment-structure) — `assessments`, `control_categories`, `controls`, `questions`, `subcontrols`, `subtopics`, `topics`
- [Governance OS](#governance-os) — `governance_control_mappings`, `governance_coverage_cache`, `governance_org_preferences`, `governance_scenario_activations`, `governance_scenario_rules`, `governance_scenarios`
- [Identity and access](#identity-and-access) — `organizations`, `roles`, `sso_configurations`, `subscriptions`, `tiers`, `tokens`, `user_preferences`, `users`
- [Incidents](#incidents) — `ai_incident_managements`
- [Intake forms](#intake-forms) — `intake_forms`, `intake_submissions`
- [Integrations](#integrations) — `github_tokens`, `llm_evals_api_keys`, `llm_keys`, `mlflow_integrations`, `mlflow_model_records`, `slack_webhooks`
- [Model inventory](#model-inventory) — `model_inventories`, `model_inventories_projects_frameworks`, `model_inventory_change_history`, `model_inventory_history`
- [Model risk management (MRM)](#model-risk-management-mrm) — `mrm_findings`, `mrm_ingestion_tokens`, `mrm_metric_evaluations`, `mrm_metric_keys`, `mrm_metrics`, `mrm_model_roles`, `mrm_revalidation_events`, `mrm_thresholds`, `mrm_validations`
- [Policies](#policies) — `policy_linked_objects`, `policy_manager`
- [Post-market monitoring](#post-market-monitoring) — `post_market_monitoring_configs`, `post_market_monitoring_cycles`, `post_market_monitoring_questions`, `post_market_monitoring_reports`, `post_market_monitoring_responses`
- [Risks](#risks) — `model_risks`, `project_risks`, `risk_history`
- [Sharing](#sharing) — `share_links`
- [Tasks](#tasks) — `task_assignees`, `tasks`
- [Use cases (projects)](#use-cases-projects) — `project_members`, `project_scopes`, `projects`, `projects_frameworks`, `vendors_projects`
- [Vendors](#vendors) — `vendor_risks`, `vendors`

## AI Trust Centre

### `ai_trust_center_company_description`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreCompanyDescription.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `background_visible` | BOOLEAN | NOT NULL | `true` |  |
| `background_text` | STRING | NOT NULL |  |  |
| `core_benefits_visible` | BOOLEAN | NOT NULL | `true` |  |
| `core_benefits_text` | STRING | NOT NULL |  |  |
| `compliance_doc_visible` | BOOLEAN | NOT NULL | `true` |  |
| `compliance_doc_text` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_compliance_badges`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreComplianceBadges.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `soc2_type_i` | BOOLEAN | NOT NULL | `true` |  |
| `soc2_type_ii` | BOOLEAN | NOT NULL | `true` |  |
| `iso_27001` | BOOLEAN | NOT NULL | `true` |  |
| `iso_42001` | BOOLEAN | NOT NULL | `true` |  |
| `ccpa` | BOOLEAN | NOT NULL | `true` |  |
| `gdpr` | BOOLEAN | NOT NULL | `true` |  |
| `hipaa` | BOOLEAN | NOT NULL | `true` |  |
| `eu_ai_act` | BOOLEAN | NOT NULL | `true` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_info`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCenterInfo.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING | NOT NULL |  |  |
| `logo` | INTEGER |  |  | `files` |
| `visible` | BOOLEAN | NOT NULL | `false` |  |
| `header_color` | STRING | NOT NULL |  |  |
| `intro_visible` | BOOLEAN | NOT NULL | `true` |  |
| `compliance_badges_visible` | BOOLEAN | NOT NULL | `true` |  |
| `company_description_visible` | BOOLEAN | NOT NULL | `true` |  |
| `terms_and_contact_visible` | BOOLEAN | NOT NULL | `true` |  |
| `resources_visible` | BOOLEAN | NOT NULL | `true` |  |
| `subprocessor_visible` | BOOLEAN | NOT NULL | `true` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_intro`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreIntro.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `purpose_visible` | BOOLEAN | NOT NULL | `true` |  |
| `purpose_text` | STRING | NOT NULL |  |  |
| `our_statement_visible` | BOOLEAN | NOT NULL | `true` |  |
| `our_statement_text` | STRING | NOT NULL |  |  |
| `our_mission_visible` | BOOLEAN | NOT NULL | `true` |  |
| `our_mission_text` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_resources`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreResources.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING | NOT NULL |  |  |
| `description` | STRING | NOT NULL |  |  |
| `file_id` | STRING | NOT NULL |  | `files` |
| `visible` | BOOLEAN | NOT NULL | `true` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_subprocessors`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreSubprocessors.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING | NOT NULL |  |  |
| `purpose` | STRING | NOT NULL |  |  |
| `location` | STRING | NOT NULL |  |  |
| `url` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_center_terms_and_contact`

Model: `Servers/domain.layer/models/aiTrustCentre/aiTrustCentreTermsAndContract.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `terms_visible` | BOOLEAN | NOT NULL | `true` |  |
| `terms_text` | STRING | NOT NULL |  |  |
| `privacy_visible` | BOOLEAN | NOT NULL | `true` |  |
| `privacy_text` | STRING | NOT NULL |  |  |
| `email_visible` | BOOLEAN | NOT NULL | `true` |  |
| `email_text` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## AI Trust Index

### `ai_trust_index_apps`

Model: `Servers/domain.layer/models/aiTrustIndex/aiTrustIndexApp.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `slug` | STRING(120) | NOT NULL |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `vendor` | STRING(255) |  |  |  |
| `category` | STRING(100) |  |  |  |
| `letter_grade` | STRING(2) |  |  |  |
| `score_out_of_100` | SMALLINT |  |  |  |
| `data` | JSONB | NOT NULL |  |  |
| `material_hash` | CHAR | NOT NULL |  |  |
| `full_hash` | CHAR | NOT NULL |  |  |
| `is_active` | BOOLEAN | NOT NULL | `true` |  |
| `removed_at` | DATE |  |  |  |
| `last_changed_at` | DATE |  |  |  |
| `last_fetched_at` | DATE |  |  |  |

### `ai_trust_index_meta`

Model: `Servers/domain.layer/models/aiTrustIndex/aiTrustIndexMeta.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | SMALLINT | PK |  |  |
| `seeded_at` | DATE |  |  |  |
| `last_good_count` | INTEGER |  |  |  |
| `last_run_week` | STRING(10) |  |  |  |

### `ai_trust_index_settings`

Model: `Servers/domain.layer/models/aiTrustIndex/aiTrustIndexSettings.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `organization_id` | INTEGER | PK |  |  |
| `recipient_user_ids` | JSONB | NOT NULL | `[]` |  |
| `recipient_emails` | JSONB | NOT NULL | `[]` |  |
| `updated_by` | INTEGER |  |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `ai_trust_index_tracked_apps`

Model: `Servers/domain.layer/models/aiTrustIndex/aiTrustIndexTrackedApp.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `app_slug` | STRING(120) | NOT NULL |  |  |
| `tracked_by` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |

## AI approvals

### `ai_action_approvals`

Model: `Servers/domain.layer/models/aiApproval/aiActionApproval.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | UUID | PK | `DataType.UUIDV4` |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `action_type` | STRING(50) | NOT NULL |  |  |
| `tool_name` | STRING(255) | NOT NULL |  |  |
| `input_params` | JSONB | NOT NULL | `{}` |  |
| `risk_level` | STRING(20) | NOT NULL |  |  |
| `state` | STRING(50) | NOT NULL | `"idle"` |  |
| `rule_matched` | STRING(255) |  |  |  |
| `requested_by` | INTEGER |  |  | `users` |
| `approved_by` | INTEGER |  |  |  |
| `approved_at` | DATE |  |  |  |
| `executed_at` | DATE |  |  |  |
| `result` | JSONB |  |  |  |
| `error_message` | TEXT |  |  |  |
| `state_history` | JSONB | NOT NULL | `[]` |  |
| `approval_request_id` | INTEGER |  |  |  |

### `ai_approval_rules`

Model: `Servers/domain.layer/models/aiApproval/aiApprovalRule.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `conditions` | JSONB | NOT NULL | `{}` |  |
| `event_type` | STRING(50) | NOT NULL |  |  |
| `event_params` | JSONB |  | `{}` |  |
| `priority` | INTEGER | NOT NULL | `100` |  |
| `is_active` | BOOLEAN | NOT NULL | `true` |  |
| `is_default` | BOOLEAN | NOT NULL | `false` |  |
| `created_by` | INTEGER |  |  | `users` |

## AI apps

### `ai_apps`

Model: `Servers/domain.layer/models/aiApp/aiApp.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `name` | STRING | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `vendor_id` | INTEGER |  |  | `vendors` |
| `owner_id` | INTEGER |  |  | `users` |
| `status` | ENUM | NOT NULL | `AiAppStatus.DRAFT` |  |
| `risk_score` | INTEGER |  |  |  |
| `discovered_source` | ENUM | NOT NULL | `AiAppDiscoveredSource.MANUAL` |  |
| `shadow_ai_tool_id` | INTEGER |  |  |  |
| `required_training` | STRING |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## AI detection

### `ai_detection_findings`

Model: `Servers/domain.layer/models/aiDetection/finding.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `scan_id` | INTEGER | NOT NULL |  |  |
| `finding_type` | STRING(100) | NOT NULL |  |  |
| `category` | STRING(100) | NOT NULL |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `provider` | STRING(100) |  |  |  |
| `confidence` | STRING(20) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `documentation_url` | STRING(500) |  |  |  |
| `file_count` | INTEGER |  | `1` |  |
| `file_paths` | JSONB |  |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |

### `ai_detection_scans`

Model: `Servers/domain.layer/models/aiDetection/scan.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `repository_url` | STRING(500) | NOT NULL |  |  |
| `repository_owner` | STRING(255) | NOT NULL |  |  |
| `repository_name` | STRING(255) | NOT NULL |  |  |
| `default_branch` | STRING(100) |  | `"main"` |  |
| `status` | STRING(50) | NOT NULL | `"pending"` |  |
| `findings_count` | INTEGER |  | `0` |  |
| `files_scanned` | INTEGER |  | `0` |  |
| `total_files` | INTEGER |  |  |  |
| `started_at` | DATE |  |  |  |
| `completed_at` | DATE |  |  |  |
| `duration_ms` | INTEGER |  |  |  |
| `error_message` | TEXT |  |  |  |
| `triggered_by` | INTEGER | NOT NULL |  |  |
| `cache_path` | STRING(255) |  |  |  |
| `notified_at` | DATE |  |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `updated_at` | DATE |  | `DataType.NOW` |  |

### `ai_detection_suppressions`

Model: `Servers/domain.layer/models/aiDetection/suppression.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `match_type` | STRING(20) | NOT NULL |  |  |
| `field` | STRING(50) | NOT NULL |  |  |
| `value` | TEXT | NOT NULL |  |  |
| `reason` | TEXT |  |  |  |
| `expires_at` | DATE |  |  |  |
| `created_by` | INTEGER |  |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `updated_at` | DATE |  | `DataType.NOW` |  |

## Approval workflows

### `approval_request_step_approvals`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalRequestStepApproval.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `request_step_id` | INTEGER | NOT NULL |  | `approval_request_steps` |
| `approver_id` | INTEGER | NOT NULL |  | `users` |
| `approval_result` | ENUM |  |  |  |
| `comments` | TEXT |  |  |  |
| `approved_at` | DATE |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `approval_request_steps`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalRequestStep.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `request_id` | INTEGER | NOT NULL |  | `approval_requests` |
| `step_number` | INTEGER | NOT NULL |  |  |
| `step_name` | STRING(255) | NOT NULL |  |  |
| `status` | ENUM | NOT NULL | `ApprovalStepStatus.PENDING` |  |
| `sla_hours` | INTEGER |  |  |  |
| `escalation_user_id` | INTEGER |  |  | `users` |
| `due_at` | DATE |  |  |  |
| `escalated_at` | DATE |  |  |  |
| `date_assigned` | DATE | NOT NULL | `DataType.NOW` |  |
| `date_completed` | DATE |  |  |  |
| `step_details` | JSONB |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `approval_requests`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalRequest.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `request_name` | STRING(255) | NOT NULL |  |  |
| `workflow_id` | INTEGER | NOT NULL |  | `approval_workflows` |
| `entity_id` | INTEGER |  |  |  |
| `entity_type` | ENUM |  |  |  |
| `entity_data` | JSONB |  |  |  |
| `status` | ENUM | NOT NULL | `ApprovalRequestStatus.PENDING` |  |
| `requested_by` | INTEGER | NOT NULL |  | `users` |
| `current_step` | INTEGER |  |  |  |
| `auto_approved_at` | DATE |  |  |  |
| `auto_approval_risk_level` | STRING(50) |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `approval_step_approvers`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalStepApprovers.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `workflow_step_id` | INTEGER | NOT NULL |  | `approval_workflow_steps` |
| `approver_id` | INTEGER | NOT NULL |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `approval_workflow_steps`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalWorkflowStep.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `workflow_id` | INTEGER | NOT NULL |  | `approval_workflows` |
| `step_number` | INTEGER | NOT NULL |  |  |
| `step_name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `requires_all_approvers` | BOOLEAN | NOT NULL | `false` |  |
| `sla_hours` | INTEGER |  |  |  |
| `escalation_user_id` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `approval_workflows`

Model: `Servers/domain.layer/models/approvalWorkflow/approvalWorkflow.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `workflow_title` | STRING(255) | NOT NULL |  |  |
| `entity_type` | ENUM | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `auto_approve_max_risk` | STRING(50) |  |  |  |
| `is_active` | BOOLEAN | NOT NULL | `true` |  |
| `created_by` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

## Automations

### `automation_actions`

Model: `Servers/domain.layer/models/automationAction/automationAction.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `key` | TEXT | NOT NULL, UNIQUE |  |  |
| `label` | TEXT | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `default_params` | JSONB |  | `{}` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `automation_actions_data`

Model: `Servers/domain.layer/models/tenantAutomationAction/tenantAutomationAction.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `automation_id` | INTEGER | NOT NULL |  | `automations` |
| `action_type_id` | INTEGER | NOT NULL |  | `automation_actions` |
| `params` | JSONB |  | `{}` |  |
| `order` | INTEGER | NOT NULL | `1` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `automation_execution_logs`

Model: `Servers/domain.layer/models/automationExecutionLog/automationExecutionLog.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `automation_id` | INTEGER | NOT NULL |  | `automations` |
| `triggered_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `trigger_data` | JSONB | NOT NULL | `{}` |  |
| `action_results` | JSONB | NOT NULL | `[]` |  |
| `status` | TEXT | NOT NULL | `"success"` |  |
| `error_message` | TEXT |  |  |  |
| `execution_time_ms` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `automation_triggers`

Model: `Servers/domain.layer/models/automationTrigger/automationTrigger.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `key` | TEXT | NOT NULL, UNIQUE |  |  |
| `label` | TEXT | NOT NULL |  |  |
| `event_name` | TEXT | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `automation_triggers_actions`

Model: `Servers/domain.layer/models/automationTriggerAction/automationTriggerAction.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `trigger_id` | INTEGER | PK, NOT NULL |  | `automation_triggers` |
| `action_id` | INTEGER | PK, NOT NULL |  | `automation_actions` |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `automations`

Model: `Servers/domain.layer/models/automation/automation.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | TEXT | NOT NULL |  |  |
| `trigger_id` | INTEGER | NOT NULL |  | `automation_triggers` |
| `params` | JSONB | NOT NULL | `{}` |  |
| `is_active` | BOOLEAN | NOT NULL | `true` |  |
| `created_by` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Datasets

### `dataset_change_histories`

Model: `Servers/domain.layer/models/dataset/datasetChangeHistory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `dataset_id` | INTEGER | NOT NULL |  | `datasets` |
| `action` | ENUM | NOT NULL |  |  |
| `field_name` | STRING(100) |  |  |  |
| `old_value` | TEXT |  |  |  |
| `new_value` | TEXT |  |  |  |
| `changed_by_user_id` | INTEGER |  |  | `users` |
| `changed_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `dataset_model_inventories`

Model: `Servers/domain.layer/models/dataset/datasetModelInventory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `dataset_id` | INTEGER | NOT NULL |  | `datasets` |
| `model_inventory_id` | INTEGER | NOT NULL |  | `model_inventories` |
| `relationship_type` | STRING(50) | NOT NULL | `"trained_on"` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `dataset_projects`

Model: `Servers/domain.layer/models/dataset/datasetProject.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `dataset_id` | INTEGER | NOT NULL |  | `datasets` |
| `project_id` | INTEGER | NOT NULL |  | `projects` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `datasets`

Model: `Servers/domain.layer/models/dataset/dataset.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT | NOT NULL |  |  |
| `version` | STRING(50) | NOT NULL |  |  |
| `owner` | STRING(255) | NOT NULL |  |  |
| `type` | ENUM | NOT NULL |  |  |
| `function` | TEXT | NOT NULL |  |  |
| `source` | STRING(255) | NOT NULL |  |  |
| `license` | STRING(255) |  |  |  |
| `format` | STRING(100) |  |  |  |
| `classification` | ENUM | NOT NULL |  |  |
| `contains_pii` | BOOLEAN | NOT NULL | `false` |  |
| `pii_types` | TEXT |  |  |  |
| `status` | ENUM | NOT NULL | `DatasetStatus.DRAFT` |  |
| `status_date` | DATE | NOT NULL |  |  |
| `known_biases` | TEXT |  |  |  |
| `bias_mitigation` | TEXT |  |  |  |
| `collection_method` | TEXT |  |  |  |
| `preprocessing_steps` | TEXT |  |  |  |
| `documentation_data` | JSONB |  | `[]` |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Entity graph

### `entity_graph_annotations`

Model: `Servers/domain.layer/models/entityGraphAnnotations/entityGraphAnnotations.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `content` | TEXT | NOT NULL |  |  |
| `user_id` | INTEGER | NOT NULL |  | `users` |
| `entity_type` | STRING(50) | NOT NULL |  |  |
| `entity_id` | STRING(100) | NOT NULL |  |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `entity_graph_gap_rules`

Model: `Servers/domain.layer/models/entityGraphGapRules/entityGraphGapRules.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `user_id` | INTEGER | NOT NULL, UNIQUE |  | `users` |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `rules` | JSONB | NOT NULL |  |  |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `entity_graph_views`

Model: `Servers/domain.layer/models/entityGraphViews/entityGraphViews.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING(100) | NOT NULL |  |  |
| `user_id` | INTEGER | NOT NULL |  | `users` |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `config` | JSONB | NOT NULL |  |  |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

## Evidence and training

### `evidence_hub`

Model: `Servers/domain.layer/models/evidenceHub/evidenceHub.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `evidence_name` | STRING(255) | NOT NULL |  |  |
| `evidence_type` | STRING(100) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `mapped_model_ids` | ARRAY(DataType.INTEGER) |  |  |  |
| `mapped_training_ids` | ARRAY(DataType.INTEGER) |  |  |  |
| `mapped_risk_ids` | ARRAY(DataType.INTEGER) |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `notes`

Model: `Servers/domain.layer/models/notes/notes.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `content` | TEXT | NOT NULL |  |  |
| `author_id` | INTEGER | NOT NULL |  | `users` |
| `attached_to` | ENUM | NOT NULL |  |  |
| `attached_to_id` | STRING | NOT NULL |  |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `is_edited` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `trainingregistar`

Model: `Servers/domain.layer/models/trainingRegistar/trainingRegistar.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `training_name` | STRING |  |  |  |
| `duration` | STRING |  |  |  |
| `provider` | STRING |  |  |  |
| `department` | STRING |  |  |  |
| `status` | ENUM |  |  |  |
| `numberOfPeople` | INTEGER |  |  |  |
| `description` | STRING |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## FRIA

### `fria_assessments`

Model: `Servers/domain.layer/models/fria/friaAssessment.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `project_id` | INTEGER | NOT NULL |  |  |
| `version` | INTEGER | NOT NULL | `1` |  |
| `status` | STRING(30) | NOT NULL | `FriaStatus.DRAFT` |  |
| `assessment_owner` | STRING(255) |  |  |  |
| `assessment_date` | DATEONLY |  |  |  |
| `operational_context` | TEXT |  |  |  |
| `is_high_risk` | STRING(30) |  |  |  |
| `high_risk_basis` | STRING(100) |  |  |  |
| `deployer_type` | STRING(100) |  |  |  |
| `annex_iii_category` | STRING(100) |  |  |  |
| `first_use_date` | DATEONLY |  |  |  |
| `review_cycle` | STRING(50) |  |  |  |
| `period_frequency` | TEXT |  |  |  |
| `fria_rationale` | TEXT |  |  |  |
| `affected_groups` | TEXT |  |  |  |
| `vulnerability_context` | TEXT |  |  |  |
| `group_flags` | JSONB |  | `[]` |  |
| `risk_scenarios` | TEXT |  |  |  |
| `provider_info_used` | TEXT |  |  |  |
| `human_oversight` | TEXT |  |  |  |
| `transparency_measures` | TEXT |  |  |  |
| `redress_process` | TEXT |  |  |  |
| `data_governance` | TEXT |  |  |  |
| `legal_review` | STRING(20) |  |  |  |
| `dpo_review` | STRING(20) |  |  |  |
| `owner_approval` | STRING(20) |  |  |  |
| `stakeholders_consulted` | TEXT |  |  |  |
| `consultation_notes` | TEXT |  |  |  |
| `deployment_decision` | STRING(50) |  |  |  |
| `decision_conditions` | TEXT |  |  |  |
| `completion_pct` | INTEGER |  | `0` |  |
| `risk_score` | INTEGER |  | `0` |  |
| `risk_level` | STRING(10) |  | `FriaRiskLevel.LOW` |  |
| `rights_flagged` | INTEGER |  | `0` |  |
| `created_by` | INTEGER |  |  | `users` |
| `updated_by` | INTEGER |  |  | `users` |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `fria_model_links`

Model: `Servers/domain.layer/models/fria/friaModelLink.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `fria_id` | INTEGER | NOT NULL |  |  |
| `model_id` | INTEGER | NOT NULL |  |  |

### `fria_rights`

Model: `Servers/domain.layer/models/fria/friaRight.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `fria_id` | INTEGER | NOT NULL |  |  |
| `right_key` | STRING(50) | NOT NULL |  |  |
| `right_title` | STRING(255) |  |  |  |
| `charter_ref` | STRING(100) |  |  |  |
| `flagged` | BOOLEAN |  | `false` |  |
| `severity` | INTEGER |  | `0` |  |
| `confidence` | INTEGER |  | `0` |  |
| `impact_pathway` | TEXT |  |  |  |
| `mitigation` | TEXT |  |  |  |

### `fria_risk_items`

Model: `Servers/domain.layer/models/fria/friaRiskItem.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `fria_id` | INTEGER | NOT NULL |  |  |
| `risk_description` | TEXT | NOT NULL |  |  |
| `likelihood` | STRING(10) |  |  |  |
| `severity` | STRING(10) |  |  |  |
| `existing_controls` | TEXT |  |  |  |
| `further_action` | TEXT |  |  |  |
| `linked_project_risk_id` | INTEGER |  |  |  |
| `sort_order` | INTEGER |  | `0` |  |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `fria_snapshots`

Model: `Servers/domain.layer/models/fria/friaSnapshot.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `fria_id` | INTEGER | NOT NULL |  |  |
| `version` | INTEGER | NOT NULL |  |  |
| `snapshot_data` | JSONB | NOT NULL |  |  |
| `snapshot_reason` | STRING(255) |  |  |  |
| `created_by` | INTEGER |  |  | `users` |
| `created_at` | DATE |  |  |  |

## Files and folders

### `file_access_logs`

Model: `Servers/domain.layer/models/fileManager/fileAccessLog.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `file_id` | INTEGER | NOT NULL |  | `files` |
| `accessed_by` | INTEGER | NOT NULL |  | `users` |
| `access_date` | DATE | NOT NULL | `DataType.NOW` |  |
| `action` | ENUM | NOT NULL |  |  |
| `org_id` | INTEGER | NOT NULL |  | `organizations` |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `file_folder_mappings`

Model: `Servers/domain.layer/models/virtualFolder/fileFolderMapping.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `file_id` | INTEGER | NOT NULL |  | `file_manager` |
| `folder_id` | INTEGER | NOT NULL |  | `virtual_folders` |
| `assigned_by` | INTEGER | NOT NULL |  | `users` |
| `assigned_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `file_manager`

Model: `Servers/domain.layer/models/fileManager/fileManager.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `filename` | STRING(255) | NOT NULL |  |  |
| `size` | BIGINT | NOT NULL |  |  |
| `mimetype` | STRING(255) | NOT NULL |  |  |
| `file_path` | STRING(500) | NOT NULL |  |  |
| `uploaded_by` | INTEGER | NOT NULL |  | `users` |
| `upload_date` | DATE | NOT NULL | `DataType.NOW` |  |
| `model_id` | INTEGER |  |  |  |
| `org_id` | INTEGER | NOT NULL |  | `organizations` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `files`

Model: `Servers/domain.layer/models/file/file.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `filename` | STRING |  |  |  |
| `content` | BLOB |  |  |  |
| `storage_provider` | STRING(20) |  |  |  |
| `storage_key` | STRING(1024) |  |  |  |
| `project_id` | INTEGER |  |  | `projects` |
| `uploaded_by` | INTEGER |  |  | `users` |
| `uploaded_time` | DATE |  |  |  |
| `size` | BIGINT |  |  |  |
| `file_path` | STRING(500) |  |  |  |
| `org_id` | INTEGER |  |  | `organizations` |
| `organization_id` | INTEGER |  |  | `organizations` |
| `model_id` | INTEGER |  |  |  |
| `source` | ENUM |  |  |  |
| `type` | STRING |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `tags` | JSONB |  | `[]` |  |
| `review_status` | STRING(20) |  | `"draft"` |  |
| `version` | STRING(20) |  | `"1.0"` |  |
| `expiry_date` | DATEONLY |  |  |  |
| `retention_policy` | ENUM |  |  |  |
| `last_modified_by` | INTEGER |  |  | `users` |
| `description` | TEXT |  |  |  |
| `approval_workflow_id` | INTEGER |  |  |  |
| `approval_request_id` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `virtual_folders`

Model: `Servers/domain.layer/models/virtualFolder/virtualFolder.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `parent_id` | INTEGER |  |  |  |
| `color` | STRING(7) |  |  |  |
| `icon` | STRING(50) |  |  |  |
| `is_system` | BOOLEAN | NOT NULL | `false` |  |
| `created_by` | INTEGER | NOT NULL |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

## Framework: EU AI Act

### `answers_eu`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/answerEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `question_id` | INTEGER |  |  | `questions` |
| `answer` | STRING |  |  |  |
| `assessment_id` | INTEGER |  |  | `assessments` |
| `dropdown_options` | ARRAY(DataType.STRING) |  |  |  |
| `status` | ENUM |  |  |  |
| `created_at` | DATE |  |  |  |

### `answers_eu__risks`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/answerEURisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `answer_id` | INTEGER | PK |  | `answers_eu` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `assessments`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/assessmentEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `project_id` | INTEGER |  |  | `projects` |
| `projects_frameworks_id` | INTEGER |  |  | `projects_frameworks` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE |  |  |  |

### `control_categories`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/controlCategoryStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `framework_id` | INTEGER |  |  | `frameworks` |
| `article` | TEXT |  |  |  |

### `controls`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/controlStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `implementation_details` | STRING |  |  |  |
| `control_category_id` | INTEGER |  |  | `control_categories` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `article` | TEXT |  |  |  |

### `controls_eu`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/controlEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `status` | ENUM |  |  |  |
| `approver` | INTEGER |  |  | `users` |
| `risk_review` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `implementation_details` | STRING |  |  |  |
| `control_meta_id` | INTEGER |  |  | `control_categories` |
| `projects_frameworks_id` | INTEGER |  |  | `projects_frameworks` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE |  |  |  |

### `controls_eu__risks`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/controlsEURisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `control_id` | INTEGER | PK |  | `controls_eu` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `questions`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/questionStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `order_no` | INTEGER |  |  |  |
| `question` | STRING |  |  |  |
| `hint` | STRING |  |  |  |
| `priority_level` | ENUM |  |  |  |
| `answer_type` | STRING |  |  |  |
| `input_type` | STRING |  |  |  |
| `evidence_required` | BOOLEAN |  |  |  |
| `is_required` | BOOLEAN |  |  |  |
| `subtopic_id` | NUMBER |  |  | `subtopics` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |

### `subcontrols`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/subControlStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `control_id` | INTEGER |  |  | `controls_eu` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `article` | TEXT |  |  |  |

### `subcontrols_eu`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/subControlEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `approver` | INTEGER |  |  | `users` |
| `status` | ENUM |  |  |  |
| `risk_review` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `implementation_details` | STRING |  |  |  |
| `evidence_description` | STRING |  |  |  |
| `feedback_description` | STRING |  |  |  |
| `control_id` | INTEGER |  |  | `controls` |
| `subcontrol_meta_id` | INTEGER |  |  | `subcontrols_eu` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE |  |  |  |

### `subcontrols_eu__risks`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/subControlEURisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `subcontrol_id` | INTEGER | PK |  | `subcontrols_eu` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `subtopics`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/subTopicStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `topic_id` | INTEGER |  |  | `topics` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |

### `topics`

Model: `Servers/domain.layer/frameworks/EU-AI-Act/topicStructEU.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `framework_id` | INTEGER |  |  | `frameworks` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |

## Framework: ISO 27001

### `annex_struct_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001AnnexStruct.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `arrangement` | STRING | NOT NULL |  |  |
| `title` | STRING | NOT NULL |  |  |
| `order_no` | INTEGER | NOT NULL |  |  |
| `framework_id` | INTEGER | NOT NULL |  | `frameworks` |

### `annexcontrols_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001AnnexControl.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `implementation_description` | STRING | NOT NULL |  |  |
| `status` | STRING | NOT NULL |  |  |
| `owner` | INTEGER | NOT NULL |  | `users` |
| `reviewer` | INTEGER | NOT NULL |  | `users` |
| `approver` | INTEGER | NOT NULL |  | `users` |
| `due_date` | DATE | NOT NULL |  |  |
| `auditor_feedback` | STRING | NOT NULL |  |  |
| `annexcontrol_meta_id` | INTEGER | NOT NULL |  | `annexcontrols_struct_iso27001` |
| `projects_frameworks_id` | INTEGER | NOT NULL |  | `projects_frameworks` |
| `created_at` | DATE | NOT NULL |  |  |
| `is_demo` | BOOLEAN | NOT NULL |  |  |

### `annexcontrols_iso27001__risks`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001AnnexControlRisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `annexcontrol_id` | INTEGER | PK |  | `annexcontrols_iso27001` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `annexcontrols_struct_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001AnnexControlStruct.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING | NOT NULL |  |  |
| `order_no` | INTEGER | NOT NULL |  |  |
| `requirement_summary` | TEXT | NOT NULL |  |  |
| `key_questions` | ARRAY(DataType.STRING) | NOT NULL |  |  |
| `evidence_examples` | ARRAY(DataType.STRING) | NOT NULL |  |  |
| `annex_id` | INTEGER | NOT NULL |  | `annex_struct_iso27001` |

### `clauses_struct_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001ClauseStruct.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `arrangement` | INTEGER | NOT NULL |  |  |
| `title` | STRING | NOT NULL |  |  |
| `framework_id` | INTEGER | NOT NULL |  | `frameworks` |

### `subclauses_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001SubClause.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `implementation_description` | STRING | NOT NULL |  |  |
| `status` | STRING | NOT NULL |  |  |
| `owner` | INTEGER | NOT NULL |  | `users` |
| `reviewer` | INTEGER | NOT NULL |  | `users` |
| `approver` | INTEGER | NOT NULL |  | `users` |
| `due_date` | DATE | NOT NULL |  |  |
| `auditor_feedback` | STRING | NOT NULL |  |  |
| `subclause_meta_id` | INTEGER | NOT NULL |  | `clauses_struct_iso27001` |
| `projects_frameworks_id` | INTEGER | NOT NULL |  | `projects_frameworks` |
| `created_at` | DATE | NOT NULL |  |  |
| `is_demo` | BOOLEAN | NOT NULL |  |  |

### `subclauses_iso27001__risks`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001SubClauseRisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `subclause_id` | INTEGER | PK |  | `subclauses_iso27001` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `subclauses_struct_iso27001`

Model: `Servers/domain.layer/frameworks/ISO-27001/ISO27001SubClauseStruct.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING | NOT NULL |  |  |
| `order_no` | INTEGER | NOT NULL |  |  |
| `requirement_summary` | TEXT | NOT NULL |  |  |
| `key_questions` | ARRAY(DataType.STRING) | NOT NULL |  |  |
| `evidence_examples` | ARRAY(DataType.STRING) | NOT NULL |  |  |
| `clause_id` | INTEGER | NOT NULL |  | `clauses_struct_iso27001` |

## Framework: ISO 42001

### `annex_struct_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/annexStructISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `annex_no` | INTEGER |  |  |  |
| `framework_id` | INTEGER |  |  | `frameworks` |

### `annexcategory_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/annexCategoryISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `is_applicable` | BOOLEAN |  |  |  |
| `justification_for_exclusion` | STRING |  |  |  |
| `implementation_description` | STRING |  |  |  |
| `status` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `approver` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `auditor_feedback` | STRING |  |  |  |
| `projects_frameworks_id` | INTEGER |  |  | `projects_frameworks` |
| `annexcategory_meta_id` | INTEGER |  |  | `annexcategory_struct_iso` |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `is_demo` | BOOLEAN |  | `false` |  |

### `annexcategory_risks_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/annexCategoryISORIsks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `annexcategory_id` | INTEGER | PK |  | `annexcategory_iso` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

### `annexcategory_struct_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/annexCategoryStructISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `guidance` | STRING |  |  |  |
| `sub_id` | INTEGER |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `annex_id` | INTEGER |  |  | `annex_struct_iso` |

### `clause_struct_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/clauseStructISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `clause_no` | INTEGER |  |  |  |
| `framework_id` | INTEGER |  |  | `frameworks` |

### `subclause_struct_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/subClauseStructISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `summary` | STRING |  |  |  |
| `questions` | ARRAY(DataType.STRING) |  |  |  |
| `evidence_examples` | ARRAY(DataType.STRING) |  |  |  |
| `clause_id` | INTEGER |  |  | `clause_struct_iso` |

### `subclauses_iso`

Model: `Servers/domain.layer/frameworks/ISO-42001/subClauseISO.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `implementation_description` | STRING |  |  |  |
| `status` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `approver` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `auditor_feedback` | STRING |  |  |  |
| `subclause_meta_id` | INTEGER |  |  | `subclause_struct_iso` |
| `projects_frameworks_id` | INTEGER |  |  | `projects_frameworks` |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `is_demo` | BOOLEAN |  | `false` |  |

### `subclauses_iso__risks`

Model: `Servers/domain.layer/frameworks/ISO-42001/subClauseISORisks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `subclause_id` | INTEGER | PK |  | `subclauses_iso` |
| `projects_risks_id` | INTEGER | PK |  | `project_risks` |

## Framework: NIST AI RMF

### `nist_ai_rmf_categories_struct`

Model: `Servers/domain.layer/frameworks/NIST-AI-RMF/nist_ai_rmf_category.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `framework_id` | INTEGER | NOT NULL |  |  |
| `function` | STRING(20) | NOT NULL |  |  |
| `category_id` | INTEGER | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `is_demo` | BOOLEAN |  | `false` |  |

### `nist_ai_rmf_subcategories`

Model: `Servers/domain.layer/frameworks/NIST-AI-RMF/nist_ai_rmf_subcategory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `implementation_description` | STRING |  |  |  |
| `status` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `approver` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `auditor_feedback` | STRING |  |  |  |
| `subcategory_meta_id` | INTEGER |  |  |  |
| `projects_frameworks_id` | INTEGER |  |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `updated_at` | DATE |  |  |  |
| `is_demo` | BOOLEAN |  | `false` |  |
| `function` | VIRTUAL |  |  |  |
| `index` | VIRTUAL |  |  |  |
| `title` | VIRTUAL |  |  |  |
| `description` | VIRTUAL |  |  |  |
| `category_id` | VIRTUAL |  |  |  |

## Frameworks (shared)

### `frameworks`

Model: `Servers/domain.layer/models/frameworks/frameworks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_organizational` | BOOLEAN |  | `false` |  |

## Generic assessment structure

### `assessments`

Model: `Servers/domain.layer/models/assessment/assessment.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER |  |  |  |
| `project_id` | INTEGER | NOT NULL |  | `projects` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |

### `control_categories`

Model: `Servers/domain.layer/models/controlCategory/controlCategory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `project_id` | INTEGER |  |  | `projects` |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `controls`

Model: `Servers/domain.layer/models/control/control.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `status` | ENUM |  |  |  |
| `approver` | INTEGER |  |  |  |
| `risk_review` | ENUM |  |  |  |
| `owner` | INTEGER |  |  |  |
| `reviewer` | INTEGER |  |  |  |
| `due_date` | DATE |  |  |  |
| `implementation_details` | STRING |  |  |  |
| `control_category_id` | INTEGER |  |  | `control_categories` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `questions`

Model: `Servers/domain.layer/models/question/question.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `order_no` | INTEGER |  |  |  |
| `question` | STRING |  |  |  |
| `hint` | STRING |  |  |  |
| `priority_level` | ENUM |  |  |  |
| `answer_type` | STRING |  |  |  |
| `input_type` | STRING |  |  |  |
| `evidence_required` | BOOLEAN |  |  |  |
| `is_required` | BOOLEAN |  |  |  |
| `dropdown_options` | ARRAY(DataType.STRING) |  |  |  |
| `answer` | STRING |  |  |  |
| `subtopic_id` | INTEGER |  |  | `subtopics` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `status` | ENUM |  |  |  |

### `subcontrols`

Model: `Servers/domain.layer/models/subcontrol/subcontrol.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `status` | ENUM |  |  |  |
| `approver` | INTEGER |  |  | `users` |
| `risk_review` | ENUM |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `reviewer` | INTEGER |  |  | `users` |
| `due_date` | DATE |  |  |  |
| `implementation_details` | STRING |  |  |  |
| `evidence_description` | STRING |  |  |  |
| `feedback_description` | STRING |  |  |  |
| `control_id` | INTEGER |  |  | `controls` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `subtopics`

Model: `Servers/domain.layer/models/subtopic/subtopic.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `topic_id` | INTEGER |  |  | `topics` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `topics`

Model: `Servers/domain.layer/models/topic/topic.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING |  |  |  |
| `order_no` | INTEGER |  |  |  |
| `assessment_id` | INTEGER |  |  | `assessments` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Governance OS

### `governance_control_mappings`

Model: `Servers/domain.layer/models/governanceOs/governanceControlMapping.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `source_framework_id` | INTEGER | NOT NULL |  |  |
| `source_control_type` | STRING(50) | NOT NULL |  |  |
| `source_control_identifier` | STRING(100) | NOT NULL |  |  |
| `source_control_id` | INTEGER |  |  |  |
| `target_framework_id` | INTEGER | NOT NULL |  |  |
| `target_control_type` | STRING(50) | NOT NULL |  |  |
| `target_control_identifier` | STRING(100) | NOT NULL |  |  |
| `target_control_id` | INTEGER |  |  |  |
| `mapping_strength` | STRING(20) | NOT NULL | `"related"` |  |
| `mapping_direction` | STRING(20) | NOT NULL | `"bidirectional"` |  |
| `domain_tag` | STRING(100) |  |  |  |
| `rationale` | TEXT |  |  |  |
| `source_reference` | STRING(255) |  |  |  |
| `confidence_score` | DECIMAL(3, 2) |  | `0.8` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `governance_coverage_cache`

Model: `Servers/domain.layer/models/governanceOs/governanceCoverageCache.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `project_id` | INTEGER | NOT NULL |  |  |
| `framework_id` | INTEGER | NOT NULL |  |  |
| `total_controls` | INTEGER | NOT NULL | `0` |  |
| `mapped_controls` | INTEGER | NOT NULL | `0` |  |
| `coverage_percentage` | DECIMAL(5, 2) | NOT NULL | `0.0` |  |
| `gap_details` | JSONB |  |  |  |
| `synergy_details` | JSONB |  |  |  |
| `calculation_methodology` | TEXT |  |  |  |
| `computed_at` | DATE |  | `DataType.NOW` |  |

### `governance_org_preferences`

Model: `Servers/domain.layer/models/governanceOs/governanceOrgPreferences.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL, UNIQUE |  |  |
| `selected_scenario_id` | INTEGER |  |  |  |
| `custom_framework_priority` | JSONB |  |  |  |
| `active_mapping_filters` | JSONB |  |  |  |
| `is_enabled` | BOOLEAN | NOT NULL | `false` |  |
| `dont_ask_governance_os` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `governance_scenario_activations`

Model: `Servers/domain.layer/models/governanceOs/governanceScenarioActivation.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `scenario_id` | INTEGER | NOT NULL |  | `governance_scenarios` |
| `activated_by` | INTEGER |  |  |  |
| `activated_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `deactivated_at` | DATE |  |  |  |
| `tasks_created` | INTEGER | NOT NULL | `0` |  |
| `frameworks_assigned` | INTEGER | NOT NULL | `0` |  |
| `status` | STRING(20) | NOT NULL | `"active"` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `governance_scenario_rules`

Model: `Servers/domain.layer/models/governanceOs/governanceScenarioRule.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `scenario_id` | INTEGER | NOT NULL |  | `governance_scenarios` |
| `rule_type` | STRING(50) | NOT NULL |  |  |
| `rule_operator` | STRING(20) | NOT NULL | `"equals"` |  |
| `rule_value` | STRING(255) | NOT NULL |  |  |
| `weight` | DECIMAL(3, 2) | NOT NULL | `0.5` |  |

### `governance_scenarios`

Model: `Servers/domain.layer/models/governanceOs/governanceScenario.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER |  |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `industry` | STRING(100) |  |  |  |
| `use_case_type` | STRING(100) |  |  |  |
| `region` | STRING(100) |  |  |  |
| `recommended_framework_ids` | ARRAY(DataType.INTEGER) |  |  |  |
| `priority_order` | JSONB |  |  |  |
| `rationale` | TEXT |  |  |  |
| `is_builtin` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

## Identity and access

### `organizations`

Model: `Servers/domain.layer/models/organization/organization.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING |  |  |  |
| `logo` | STRING |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `onboarding_status` | STRING(20) | NOT NULL | `"pending"` |  |
| `tenant_id` | STRING |  |  |  |
| `risk_assessment_mode` | STRING(20) | NOT NULL | `"qualitative"` |  |

### `roles`

Model: `Servers/domain.layer/models/role/role.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `organization_id` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `sso_configurations`

Model: `Servers/domain.layer/models/ssoConfig/ssoConfig.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `provider` | ENUM | NOT NULL |  |  |
| `is_enabled` | BOOLEAN | NOT NULL | `false` |  |
| `config_data` | JSONB | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `subscriptions`

Model: `Servers/domain.layer/models/subscriptions/subscriptions.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  | `organizations` |
| `tier_id` | INTEGER | NOT NULL |  | `tiers` |
| `stripe_sub_id` | STRING | NOT NULL |  |  |
| `status` | STRING(10) | NOT NULL |  |  |
| `start_date` | DATE | NOT NULL |  |  |
| `end_date` | DATE |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `tiers`

Model: `Servers/domain.layer/models/tiers/tiers.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING(10) |  |  |  |
| `price` | INTEGER |  |  |  |
| `features` | JSONB |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `tokens`

Model: `Servers/domain.layer/models/tokens/tokens.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `token` | STRING | NOT NULL |  |  |
| `name` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `expires_at` | DATE | NOT NULL |  |  |
| `created_by` | INTEGER | NOT NULL |  | `users` |

### `user_preferences`

Model: `Servers/domain.layer/models/userPreferences/userPreferences.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `user_id` | INTEGER | NOT NULL, UNIQUE |  | `users` |
| `date_format` | ENUM | NOT NULL | `UserDateFormat.DD_MM_YYYY_DASH` |  |
| `language` | STRING(8) | NOT NULL | `"en"` |  |
| `parallel_agents` | BOOLEAN |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `users`

Model: `Servers/domain.layer/models/user/user.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING |  |  |  |
| `surname` | STRING |  |  |  |
| `email` | STRING |  |  |  |
| `password_hash` | STRING |  |  |  |
| `role_id` | VIRTUAL |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `last_login` | DATE |  |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `profile_photo_id` | INTEGER |  |  |  |
| `sso_provider` | ENUM |  |  |  |
| `sso_user_id` | STRING |  |  |  |

## Incidents

### `ai_incident_managements`

Model: `Servers/domain.layer/models/incidentManagement/incidemtManagement.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `incident_id` | STRING |  |  |  |
| `ai_project` | STRING | NOT NULL |  |  |
| `model_inventory_id` | INTEGER |  |  |  |
| `project_id` | INTEGER |  |  |  |
| `assignee_id` | INTEGER |  |  |  |
| `model_inventory_name` | VIRTUAL |  |  |  |
| `project_title` | VIRTUAL |  |  |  |
| `assignee_name` | VIRTUAL |  |  |  |
| `type` | ENUM | NOT NULL |  |  |
| `severity` | ENUM | NOT NULL |  |  |
| `status` | ENUM | NOT NULL |  |  |
| `occurred_date` | DATE | NOT NULL |  |  |
| `date_detected` | DATE | NOT NULL |  |  |
| `reporter` | STRING | NOT NULL |  |  |
| `approval_status` | ENUM | NOT NULL |  |  |
| `approved_by` | STRING |  |  |  |
| `approval_date` | DATE |  |  |  |
| `approval_notes` | TEXT |  |  |  |
| `categories_of_harm` | ARRAY(DataType.STRING) | NOT NULL | `[]` |  |
| `affected_persons_groups` | TEXT |  |  |  |
| `description` | TEXT | NOT NULL |  |  |
| `relationship_causality` | TEXT |  |  |  |
| `immediate_mitigations` | TEXT |  |  |  |
| `planned_corrective_actions` | TEXT |  |  |  |
| `model_system_version` | STRING |  |  |  |
| `interim_report` | BOOLEAN |  | `false` |  |
| `archived` | BOOLEAN | NOT NULL | `false` |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Intake forms

### `intake_forms`

Model: `Servers/domain.layer/models/intakeForm/intakeForm.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `description` | TEXT | NOT NULL |  |  |
| `slug` | STRING(255) | NOT NULL, UNIQUE |  |  |
| `entityType` | STRING(50) | NOT NULL |  |  |
| `schema` | JSONB | NOT NULL | `{ version: "1.0"` |  |
| `submitButtonText` | STRING(100) | NOT NULL | `"Submit"` |  |
| `status` | STRING(20) | NOT NULL | `IntakeFormStatus.DRAFT` |  |
| `ttlExpiresAt` | DATE |  |  |  |
| `publicId` | STRING(8) | UNIQUE |  |  |
| `recipients` | JSONB | NOT NULL | `[]` |  |
| `riskTierSystem` | STRING(20) | NOT NULL | `"eu_ai_act"` |  |
| `riskAssessmentConfig` | JSONB |  |  |  |
| `llmKeyId` | INTEGER |  |  |  |
| `suggestedQuestionsEnabled` | BOOLEAN | NOT NULL | `false` |  |
| `euAiActRiskStepEnabled` | BOOLEAN | NOT NULL | `false` |  |
| `liveChecksEnabled` | BOOLEAN | NOT NULL | `true` |  |
| `designSettings` | JSONB |  |  |  |
| `routing` | JSONB |  |  |  |
| `reviewDays` | INTEGER | NOT NULL | `DEFAULT_REVIEW_DAYS` |  |
| `createdBy` | INTEGER | NOT NULL |  |  |
| `createdAt` | DATE |  |  |  |
| `updatedAt` | DATE |  |  |  |

### `intake_submissions`

Model: `Servers/domain.layer/models/intakeSubmission/intakeSubmission.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `formId` | INTEGER | NOT NULL |  |  |
| `submitterEmail` | STRING(255) |  |  |  |
| `submitterName` | STRING(255) |  |  |  |
| `data` | JSONB | NOT NULL | `{}` |  |
| `entityType` | STRING(50) | NOT NULL |  |  |
| `entityId` | INTEGER |  |  |  |
| `status` | STRING(20) | NOT NULL | `IntakeSubmissionStatus.PENDING` |  |
| `rejectionReason` | TEXT |  |  |  |
| `reviewedBy` | INTEGER |  |  |  |
| `reviewedAt` | DATE |  |  |  |
| `originalSubmissionId` | INTEGER |  |  |  |
| `resubmissionCount` | INTEGER | NOT NULL | `0` |  |
| `ipAddress` | STRING(45) |  |  |  |
| `riskAssessment` | JSONB |  |  |  |
| `riskTier` | STRING(20) |  |  |  |
| `riskOverride` | JSONB |  |  |  |
| `suggestedRisks` | JSONB |  |  |  |
| `routing` | JSONB |  |  |  |
| `decisionRecord` | JSONB |  |  |  |
| `liveChecks` | JSONB |  |  |  |
| `notificationSentAt` | DATE |  |  |  |
| `reviewDays` | INTEGER |  |  |  |
| `reviewDueDate` | DATEONLY |  |  |  |
| `confirmationSentAt` | DATE |  |  |  |
| `confirmationAttempts` | INTEGER | NOT NULL | `0` |  |
| `confirmationNextAttemptAt` | DATE |  |  |  |
| `createdAt` | DATE |  |  |  |
| `updatedAt` | DATE |  |  |  |

## Integrations

### `github_tokens`

Model: `Servers/domain.layer/models/githubToken/githubToken.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `encrypted_token` | TEXT | NOT NULL |  |  |
| `token_name` | STRING(100) |  | `"GitHub Personal Access Token"` |  |
| `created_by` | INTEGER | NOT NULL |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `updated_at` | DATE |  | `DataType.NOW` |  |
| `last_used_at` | DATE |  |  |  |

### `llm_evals_api_keys`

Model: `Servers/domain.layer/models/evaluationLlmApiKey/evaluationLlmApiKey.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `provider` | STRING(50) | NOT NULL |  |  |
| `api_key_encrypted` | TEXT | NOT NULL |  |  |
| `created_at` | DATE |  |  |  |
| `updated_at` | DATE |  |  |  |

### `llm_keys`

Model: `Servers/domain.layer/models/llmKey/llmKey.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `key` | STRING | NOT NULL |  |  |
| `name` | ENUM | NOT NULL |  |  |
| `url` | STRING |  |  |  |
| `model` | STRING | NOT NULL |  |  |
| `custom_headers` | JSONB |  | `null` |  |
| `created_at` | DATE |  | `DataType.NOW` |  |

### `mlflow_integrations`

Model: `Servers/domain.layer/models/mlflowIntegration/mlflowIntegration.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `tracking_server_url` | STRING | NOT NULL |  |  |
| `auth_method` | ENUM | NOT NULL | `"none"` |  |
| `username` | STRING |  |  |  |
| `username_iv` | STRING |  |  |  |
| `password` | STRING |  |  |  |
| `password_iv` | STRING |  |  |  |
| `api_token` | STRING |  |  |  |
| `api_token_iv` | STRING |  |  |  |
| `verify_ssl` | BOOLEAN | NOT NULL | `true` |  |
| `timeout` | INTEGER | NOT NULL | `30` |  |
| `last_tested_at` | DATE |  |  |  |
| `last_test_status` | ENUM |  |  |  |
| `last_test_message` | TEXT |  |  |  |
| `last_successful_test_at` | DATE |  |  |  |
| `last_failed_test_at` | DATE |  |  |  |
| `last_failed_test_message` | TEXT |  |  |  |
| `last_synced_at` | DATE |  |  |  |
| `last_sync_status` | ENUM |  |  |  |
| `last_sync_message` | TEXT |  |  |  |
| `updated_by` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `mlflow_model_records`

Model: `Servers/domain.layer/models/mlflowModelRecord/mlflowModelRecord.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `model_name` | STRING | NOT NULL |  |  |
| `version` | STRING | NOT NULL |  |  |
| `lifecycle_stage` | STRING |  |  |  |
| `run_id` | STRING |  |  |  |
| `description` | TEXT |  |  |  |
| `source` | STRING |  |  |  |
| `status` | STRING |  |  |  |
| `tags` | JSONB |  | `{}` |  |
| `metrics` | JSONB |  | `{}` |  |
| `parameters` | JSONB |  | `{}` |  |
| `experiment_id` | STRING |  |  |  |
| `experiment_name` | STRING |  |  |  |
| `artifact_location` | TEXT |  |  |  |
| `training_status` | STRING |  |  |  |
| `training_started_at` | DATE |  |  |  |
| `training_ended_at` | DATE |  |  |  |
| `source_version` | STRING |  |  |  |
| `model_created_at` | DATE |  |  |  |
| `model_updated_at` | DATE |  |  |  |
| `last_synced_at` | DATE |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `slack_webhooks`

Model: `Servers/domain.layer/models/slackNotification/slackWebhook.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER |  |  | `organizations` |
| `access_token` | STRING |  |  |  |
| `access_token_iv` | STRING |  |  |  |
| `scope` | STRING |  |  |  |
| `user_id` | INTEGER |  |  | `users` |
| `team_name` | STRING |  |  |  |
| `team_id` | STRING |  |  |  |
| `channel` | STRING |  |  |  |
| `channel_id` | STRING |  |  |  |
| `configuration_url` | STRING |  |  |  |
| `url` | STRING |  |  |  |
| `url_iv` | STRING |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_active` | BOOLEAN |  |  |  |
| `routing_type` | ARRAY(DataType.ENUM(...Object.values(SlackNotificationRoutingType) |  |  |  |
| `delivery_scope` | TEXT | NOT NULL | `SlackDeliveryScope.ORGANIZATION` |  |

## Model inventory

### `model_inventories`

Model: `Servers/domain.layer/models/modelInventory/modelInventory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `provider_model` | STRING |  |  |  |
| `provider` | STRING | NOT NULL |  |  |
| `model` | STRING | NOT NULL |  |  |
| `version` | STRING | NOT NULL |  |  |
| `approver` | INTEGER |  |  |  |
| `capabilities` | TEXT | NOT NULL |  |  |
| `security_assessment` | BOOLEAN | NOT NULL | `false` |  |
| `status` | ENUM | NOT NULL | `ModelInventoryStatus.PENDING` |  |
| `status_date` | DATE | NOT NULL |  |  |
| `type` | ENUM |  |  |  |
| `reference_link` | TEXT | NOT NULL |  |  |
| `biases` | TEXT | NOT NULL |  |  |
| `limitations` | TEXT | NOT NULL |  |  |
| `hosting_provider` | TEXT | NOT NULL |  |  |
| `intended_use` | TEXT |  |  |  |
| `security_assessment_data` | JSONB |  | `[]` |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `external_key` | STRING |  |  |  |
| `mrm_tier` | ENUM |  |  |  |
| `mrm_materiality_drivers` | TEXT |  |  |  |
| `mrm_tiered_at` | DATE |  |  |  |
| `mrm_tiered_by` | INTEGER |  |  |  |
| `mrm_revalidation_flagged` | BOOLEAN | NOT NULL | `false` |  |
| `mrm_revalidation_flagged_at` | DATE |  |  |  |
| `mrm_revalidation_reason` | TEXT |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `model_inventories_projects_frameworks`

Model: `Servers/domain.layer/models/modelInventoryProjectFramework/modelInventoryProjectFramework.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `model_inventory_id` | INTEGER | PK, NOT NULL |  | `model_inventories` |
| `project_id` | INTEGER | PK |  | `projects` |
| `framework_id` | INTEGER | PK |  | `frameworks` |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `model_inventory_change_history`

Model: `Servers/domain.layer/models/modelInventoryChangeHistory/modelInventoryChangeHistory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  | `model_inventories` |
| `action` | ENUM | NOT NULL |  |  |
| `field_name` | STRING |  |  |  |
| `old_value` | TEXT |  |  |  |
| `new_value` | TEXT |  |  |  |
| `changed_by_user_id` | INTEGER |  |  | `users` |
| `changed_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `model_inventory_history`

Model: `Servers/domain.layer/models/modelInventoryHistory/modelInventoryHistory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `parameter` | STRING | NOT NULL |  |  |
| `snapshot_data` | JSONB | NOT NULL | `{}` |  |
| `recorded_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `triggered_by_user_id` | INTEGER |  |  | `users` |
| `change_description` | TEXT |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Model risk management (MRM)

### `mrm_findings`

Model: `Servers/domain.layer/models/mrm/mrmFinding.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `validation_id` | INTEGER |  |  |  |
| `title` | STRING | NOT NULL |  |  |
| `severity` | ENUM | NOT NULL | `MrmFindingSeverity.MEDIUM` |  |
| `stage` | ENUM | NOT NULL | `MrmFindingStage.OPEN` |  |
| `owner_id` | INTEGER |  |  |  |
| `remediation_plan` | TEXT |  |  |  |
| `due_date` | DATE |  |  |  |
| `closed_at` | DATE |  |  |  |
| `closed_verified` | BOOLEAN | NOT NULL | `false` |  |

### `mrm_ingestion_tokens`

Model: `Servers/domain.layer/models/mrm/mrmIngestionToken.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `name` | STRING(255) | NOT NULL |  |  |
| `token_hash` | STRING(255) | NOT NULL |  |  |
| `model_inventory_id` | INTEGER |  |  |  |
| `last_used_at` | DATE |  |  |  |
| `revoked_at` | DATE |  |  |  |
| `created_by` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_metric_evaluations`

Model: `Servers/domain.layer/models/mrm/mrmMetricEvaluation.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `metric_id` | INTEGER | NOT NULL |  |  |
| `threshold_id` | INTEGER |  |  |  |
| `status` | ENUM | NOT NULL |  |  |
| `threshold_snapshot` | JSONB |  |  |  |
| `evaluated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_metric_keys`

Model: `Servers/domain.layer/models/mrm/mrmMetricKey.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `key` | STRING(100) | NOT NULL |  |  |
| `display_name` | STRING(255) |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_metrics`

Model: `Servers/domain.layer/models/mrm/mrmMetric.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `metric` | STRING(100) | NOT NULL |  |  |
| `value` | DOUBLE | NOT NULL |  |  |
| `at` | DATE | NOT NULL |  |  |
| `window` | STRING(50) | NOT NULL | `""` |  |
| `segment` | STRING(100) | NOT NULL | `"overall"` |  |
| `context` | JSONB |  | `{}` |  |
| `ingestion_token_id` | INTEGER |  |  |  |
| `received_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_model_roles`

Model: `Servers/domain.layer/models/mrm/mrmModelRole.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `role` | ENUM | NOT NULL |  |  |
| `user_id` | INTEGER |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_revalidation_events`

Model: `Servers/domain.layer/models/mrm/mrmRevalidationEvent.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `trigger_source` | ENUM | NOT NULL |  |  |
| `reason` | TEXT |  |  |  |
| `resulting_validation_id` | INTEGER |  |  |  |
| `created_validation` | BOOLEAN | NOT NULL | `false` |  |
| `source_ref` | JSONB |  |  |  |
| `fired_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `mrm_thresholds`

Model: `Servers/domain.layer/models/mrm/mrmThreshold.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `metric` | STRING(100) | NOT NULL |  |  |
| `segment` | STRING(100) |  |  |  |
| `window` | STRING(50) |  |  |  |
| `op` | ENUM | NOT NULL |  |  |
| `value_num` | DOUBLE |  |  |  |
| `value_lo` | DOUBLE |  |  |  |
| `value_hi` | DOUBLE |  |  |  |
| `severity` | ENUM | NOT NULL | `MrmThresholdSeverity.WARN` |  |
| `breach_action` | ENUM | NOT NULL | `MrmBreachAction.NOTIFY` |  |
| `active` | BOOLEAN | NOT NULL | `true` |  |

### `mrm_validations`

Model: `Servers/domain.layer/models/mrm/mrmValidation.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `organization_id` | INTEGER | NOT NULL |  |  |
| `model_inventory_id` | INTEGER | NOT NULL |  |  |
| `stage` | ENUM | NOT NULL | `MrmValidationStage.NOT_STARTED` |  |
| `trigger` | ENUM |  |  |  |
| `validator_id` | INTEGER |  |  |  |
| `outcome` | ENUM |  |  |  |
| `report_version` | STRING(50) |  |  |  |
| `report` | JSONB | NOT NULL | `{}` |  |
| `signed_off_at` | DATE |  |  |  |
| `signed_off_by` | INTEGER |  |  |  |
| `next_due` | DATE |  |  |  |

## Policies

### `policy_linked_objects`

Model: `Servers/domain.layer/models/policy/policy_linked_objects.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `policy_id` | INTEGER | NOT NULL |  | `policy_manager` |
| `object_id` | INTEGER | NOT NULL |  |  |
| `object_type` | STRING | NOT NULL |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `policy_manager`

Model: `Servers/domain.layer/models/policy/policy.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING | NOT NULL |  |  |
| `content_html` | TEXT | NOT NULL |  |  |
| `status` | STRING | NOT NULL |  |  |
| `tags` | ARRAY(DataType.STRING) |  |  |  |
| `next_review_date` | DATE |  |  |  |
| `author_id` | INTEGER | NOT NULL |  | `users` |
| `policy_owner_id` | INTEGER |  |  | `users` |
| `last_updated_by` | INTEGER | NOT NULL |  | `users` |
| `last_updated_at` | DATE |  |  |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `review_status` | STRING(50) |  |  |  |
| `review_comment` | TEXT |  |  |  |
| `reviewed_by` | INTEGER |  |  | `users` |
| `reviewed_at` | DATE |  |  |  |

## Post-market monitoring

### `post_market_monitoring_configs`

Model: `Servers/domain.layer/models/postMarketMonitoring/pmmConfig.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `project_id` | INTEGER | NOT NULL, UNIQUE |  | `projects` |
| `is_active` | BOOLEAN | NOT NULL | `false` |  |
| `frequency_value` | INTEGER | NOT NULL | `30` |  |
| `frequency_unit` | TEXT | NOT NULL | `"days"` |  |
| `start_date` | DATEONLY |  |  |  |
| `reminder_days` | INTEGER | NOT NULL | `3` |  |
| `escalation_days` | INTEGER | NOT NULL | `7` |  |
| `escalation_contact_id` | INTEGER |  |  | `users` |
| `notification_hour` | INTEGER | NOT NULL | `9` |  |
| `created_by` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `post_market_monitoring_cycles`

Model: `Servers/domain.layer/models/postMarketMonitoring/pmmCycle.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `config_id` | INTEGER | NOT NULL |  | `post_market_monitoring_configs` |
| `cycle_number` | INTEGER | NOT NULL |  |  |
| `status` | TEXT | NOT NULL | `"pending"` |  |
| `started_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `due_at` | DATE | NOT NULL |  |  |
| `reminder_sent_at` | DATE |  |  |  |
| `escalation_sent_at` | DATE |  |  |  |
| `completed_at` | DATE |  |  |  |
| `completed_by` | INTEGER |  |  | `users` |
| `assigned_stakeholder_id` | INTEGER |  |  | `users` |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `post_market_monitoring_questions`

Model: `Servers/domain.layer/models/postMarketMonitoring/pmmQuestion.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `config_id` | INTEGER |  |  | `post_market_monitoring_configs` |
| `question_text` | TEXT | NOT NULL |  |  |
| `question_type` | TEXT | NOT NULL |  |  |
| `options` | JSONB | NOT NULL | `[]` |  |
| `suggestion_text` | TEXT |  |  |  |
| `is_required` | BOOLEAN | NOT NULL | `true` |  |
| `is_system_default` | BOOLEAN | NOT NULL | `false` |  |
| `allows_flag_for_concern` | BOOLEAN | NOT NULL | `true` |  |
| `display_order` | INTEGER | NOT NULL | `0` |  |
| `eu_ai_act_article` | TEXT |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |

### `post_market_monitoring_reports`

Model: `Servers/domain.layer/models/postMarketMonitoring/pmmReport.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `cycle_id` | INTEGER | NOT NULL, UNIQUE |  | `post_market_monitoring_cycles` |
| `file_id` | INTEGER |  |  | `files` |
| `context_snapshot` | JSONB | NOT NULL | `{}` |  |
| `generated_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `generated_by` | INTEGER |  |  | `users` |

### `post_market_monitoring_responses`

Model: `Servers/domain.layer/models/postMarketMonitoring/pmmResponse.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `cycle_id` | INTEGER | NOT NULL |  | `post_market_monitoring_cycles` |
| `question_id` | INTEGER | NOT NULL |  | `post_market_monitoring_questions` |
| `response_value` | JSONB |  |  |  |
| `is_flagged` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL | `DataType.NOW` |  |

## Risks

### `model_risks`

Model: `Servers/domain.layer/models/modelRisk/modelRisk.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `risk_name` | STRING | NOT NULL |  |  |
| `risk_category` | ENUM | NOT NULL |  |  |
| `risk_level` | ENUM | NOT NULL |  |  |
| `status` | ENUM | NOT NULL | `ModelRiskStatus.OPEN` |  |
| `owner` | STRING | NOT NULL |  |  |
| `target_date` | DATE | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `mitigation_plan` | TEXT |  |  |  |
| `impact` | TEXT |  |  |  |
| `likelihood` | STRING |  |  |  |
| `severity` | STRING |  |  |  |
| `key_metrics` | TEXT |  |  |  |
| `current_values` | TEXT |  |  |  |
| `threshold` | STRING |  |  |  |
| `model_id` | INTEGER |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_deleted` | BOOLEAN | NOT NULL | `false` |  |
| `deleted_at` | DATE |  |  |  |
| `createdDate` | VIRTUAL |  |  |  |
| `lastUpdated` | VIRTUAL |  |  |  |

### `project_risks`

Model: `Servers/domain.layer/models/risks/risk.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `risk_name` | STRING |  |  |  |
| `risk_owner` | INTEGER |  |  | `users` |
| `risk_description` | ENUM |  |  |  |
| `risk_category` | ARRAY(DataType.STRING) |  |  |  |
| `impact` | STRING |  |  |  |
| `assessment_mapping` | STRING |  |  |  |
| `controls_mapping` | STRING |  |  |  |
| `likelihood` | ENUM |  |  |  |
| `severity` | ENUM |  |  |  |
| `risk_level_autocalculated` | ENUM |  |  |  |
| `review_notes` | STRING |  |  |  |
| `current_risk_level` | ENUM |  |  |  |
| `deadline` | DATE |  |  |  |
| `mitigation_plan` | STRING |  |  |  |
| `implementation_strategy` | STRING |  |  |  |
| `mitigation_evidence_document` | STRING |  |  |  |
| `likelihood_mitigation` | ENUM |  |  |  |
| `risk_severity` | ENUM |  |  |  |
| `final_risk_level` | STRING |  |  |  |
| `risk_approval` | INTEGER |  |  | `users` |
| `approval_status` | STRING | NOT NULL | `"Not required"` |  |
| `date_of_assessment` | DATE |  |  |  |
| `event_frequency_min` | DECIMAL(12, 4) |  |  |  |
| `event_frequency_likely` | DECIMAL(12, 4) |  |  |  |
| `event_frequency_max` | DECIMAL(12, 4) |  |  |  |
| `loss_regulatory_min` | DECIMAL(14, 2) |  |  |  |
| `loss_regulatory_likely` | DECIMAL(14, 2) |  |  |  |
| `loss_regulatory_max` | DECIMAL(14, 2) |  |  |  |
| `loss_operational_min` | DECIMAL(14, 2) |  |  |  |
| `loss_operational_likely` | DECIMAL(14, 2) |  |  |  |
| `loss_operational_max` | DECIMAL(14, 2) |  |  |  |
| `loss_litigation_min` | DECIMAL(14, 2) |  |  |  |
| `loss_litigation_likely` | DECIMAL(14, 2) |  |  |  |
| `loss_litigation_max` | DECIMAL(14, 2) |  |  |  |
| `loss_reputational_min` | DECIMAL(14, 2) |  |  |  |
| `loss_reputational_likely` | DECIMAL(14, 2) |  |  |  |
| `loss_reputational_max` | DECIMAL(14, 2) |  |  |  |
| `total_loss_likely` | DECIMAL(14, 2) |  |  |  |
| `ale_estimate` | DECIMAL(14, 2) |  |  |  |
| `control_effectiveness` | DECIMAL(5, 2) |  |  |  |
| `residual_ale` | DECIMAL(14, 2) |  |  |  |
| `mitigation_cost_annual` | DECIMAL(14, 2) |  |  |  |
| `roi_percentage` | DECIMAL(8, 2) |  |  |  |
| `benchmark_id` | INTEGER |  |  |  |
| `currency` | STRING(3) |  | `"USD"` |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_deleted` | BOOLEAN | NOT NULL | `false` |  |
| `deleted_at` | DATE |  |  |  |

### `risk_history`

Model: `Servers/domain.layer/models/riskHistory/riskHistory.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `parameter` | STRING | NOT NULL |  |  |
| `snapshot_data` | JSONB | NOT NULL | `{}` |  |
| `recorded_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `triggered_by_user_id` | INTEGER |  |  | `users` |
| `change_description` | TEXT |  |  |  |
| `created_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Sharing

### `share_links`

Model: `Servers/domain.layer/models/shareLink/shareLink.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `share_token` | STRING(64) | NOT NULL, UNIQUE |  |  |
| `resource_type` | STRING(50) | NOT NULL |  |  |
| `resource_id` | INTEGER | NOT NULL |  |  |
| `created_by` | INTEGER | NOT NULL |  | `users` |
| `is_enabled` | JSONB |  | `{` |  |
| `expires_at` | DATE |  |  |  |
| `created_at` | DATE |  | `DataType.NOW` |  |
| `updated_at` | DATE |  | `DataType.NOW` |  |

## Tasks

### `task_assignees`

Model: `Servers/domain.layer/models/taskAssignees/taskAssignees.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `task_id` | INTEGER | PK |  | `tasks` |
| `user_id` | INTEGER | PK |  | `users` |
| `assigned_at` | DATE | NOT NULL | `DataType.NOW` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `tasks`

Model: `Servers/domain.layer/models/tasks/tasks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `title` | STRING | NOT NULL |  |  |
| `description` | TEXT |  |  |  |
| `creator_id` | INTEGER |  |  | `users` |
| `organization_id` | INTEGER |  |  |  |
| `due_date` | DATE |  |  |  |
| `priority` | ENUM | NOT NULL | `TaskPriority.MEDIUM` |  |
| `status` | ENUM | NOT NULL | `TaskStatus.OPEN` |  |
| `categories` | JSONB |  | `[]` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Use cases (projects)

### `project_members`

Model: `Servers/domain.layer/models/projectsMembers/projectsMembers.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `user_id` | INTEGER | PK |  | `users` |
| `project_id` | INTEGER | PK |  | `projects` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `project_scopes`

Model: `Servers/domain.layer/models/projectScope/projectScope.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `assessmentId` | INTEGER |  |  |  |
| `describeAiEnvironment` | STRING |  |  |  |
| `isNewAiTechnology` | BOOLEAN |  |  |  |
| `usesPersonalData` | BOOLEAN |  |  |  |
| `projectScopeDocuments` | STRING |  |  |  |
| `technologyType` | STRING |  |  |  |
| `hasOngoingMonitoring` | BOOLEAN |  |  |  |
| `unintendedOutcomes` | STRING |  |  |  |
| `technologyDocumentation` | STRING |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `projects`

Model: `Servers/domain.layer/models/project/project.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `uc_id` | STRING | UNIQUE |  |  |
| `project_title` | STRING |  |  |  |
| `owner` | INTEGER |  |  | `users` |
| `external_owner_name` | STRING(255) |  |  |  |
| `external_owner_email` | STRING(254) |  |  |  |
| `start_date` | DATE |  |  |  |
| `geography` | INTEGER |  |  |  |
| `ai_risk_classification` | ENUM |  |  |  |
| `high_risk_roles` | ARRAY(DataType.TEXT) | NOT NULL | `[]` |  |
| `goal` | STRING |  |  |  |
| `target_industry` | STRING |  |  |  |
| `description` | STRING |  |  |  |
| `last_updated` | DATE |  |  |  |
| `last_updated_by` | INTEGER |  |  | `users` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_organizational` | BOOLEAN |  | `false` |  |
| `status` | ENUM | NOT NULL | `ProjectStatus.NOT_STARTED` |  |
| `approval_workflow_id` | INTEGER |  |  |  |
| `pending_frameworks` | JSONB |  |  |  |
| `enable_ai_data_insertion` | BOOLEAN |  | `false` |  |
| `use_case_category` | STRING |  |  |  |
| `use_case_purpose` | STRING |  |  |  |
| `use_case_audience` | STRING |  |  |  |
| `deployment_context` | STRING |  |  |  |
| `_source` | STRING |  |  |  |
| `lifecycle_stage` | STRING(20) | NOT NULL | `LifecycleStage.PLANNED` |  |
| `go_live_date` | DATEONLY |  |  |  |
| `retired_at` | DATE |  |  |  |
| `last_confirmed_at` | DATE |  |  |  |
| `last_confirmed_by` | INTEGER |  |  | `users` |
| `confirmation_reminded_at` | DATE |  |  |  |
| `department` | STRING(255) |  |  |  |

### `projects_frameworks`

Model: `Servers/domain.layer/models/projectFrameworks/projectFrameworks.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `framework_id` | INTEGER | PK |  | `frameworks` |
| `project_id` | INTEGER | PK |  | `projects` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

### `vendors_projects`

Model: `Servers/domain.layer/models/vendorsProjects/vendorsProjects.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `vendor_id` | INTEGER | PK |  | `vendors` |
| `project_id` | INTEGER | PK |  | `projects` |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |

## Vendors

### `vendor_risks`

Model: `Servers/domain.layer/models/vendorRisk/vendorRisk.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `vendor_id` | INTEGER |  |  | `vendors` |
| `order_no` | INTEGER |  |  |  |
| `risk_description` | STRING |  |  |  |
| `impact_description` | STRING |  |  |  |
| `impact` | ENUM |  |  |  |
| `likelihood` | ENUM |  |  |  |
| `risk_severity` | ENUM |  |  |  |
| `action_plan` | STRING |  |  |  |
| `action_owner` | INTEGER |  |  | `users` |
| `risk_level` | STRING |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE | NOT NULL |  |  |
| `is_deleted` | BOOLEAN | NOT NULL | `false` |  |
| `deleted_at` | DATE |  |  |  |

### `vendors`

Model: `Servers/domain.layer/models/vendor/vendor.model.ts`

| Column | Type | Constraints | Default | References |
|---|---|---|---|---|
| `id` | INTEGER | PK |  |  |
| `order_no` | INTEGER |  |  |  |
| `vendor_name` | STRING |  |  |  |
| `vendor_provides` | STRING |  |  |  |
| `assignee` | INTEGER |  |  | `users` |
| `website` | STRING |  |  |  |
| `vendor_contact_person` | STRING |  |  |  |
| `review_result` | STRING |  |  |  |
| `review_status` | ENUM |  | `"Not started"` |  |
| `reviewer` | INTEGER |  |  | `users` |
| `review_date` | DATE |  |  |  |
| `is_demo` | BOOLEAN | NOT NULL | `false` |  |
| `created_at` | DATE | NOT NULL |  |  |
| `updated_at` | DATE |  |  |  |
| `risk_score` | ENUM |  |  |  |


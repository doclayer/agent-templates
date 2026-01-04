# Pipeline Health Check - Field Descriptions

This document describes the output fields for the Pipeline Health Check extraction agent.

## Report Context Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `report_period` | string | No | Reporting period (e.g., Q1 2025, January 2025) |
| `report_date` | date | No | ISO 8601 date report was generated |
| `scope.level` | enum | No | Level: company, region, territory, team, or rep |
| `scope.name` | string | No | Name of the entity being analyzed |

## Pipeline Value Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `total_pipeline` | string | Yes | Total open pipeline value ($4.2M format) |
| `weighted_pipeline` | string | No | Probability-weighted pipeline value |
| `quota` | string | No | Sales quota for the period |
| `coverage_ratio` | string | Yes | Pipeline / Quota ratio (3.2x format) |

## Stage Distribution

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pipeline_by_stage` | array | No | Pipeline breakdown by sales stage |
| `pipeline_by_stage[].stage_name` | string | No | Name of the sales stage |
| `pipeline_by_stage[].deal_count` | integer | No | Number of deals in stage |
| `pipeline_by_stage[].value` | string | No | Total value in stage |
| `pipeline_by_stage[].percentage_of_pipeline` | string | No | Percentage of total pipeline |
| `pipeline_by_stage[].avg_days_in_stage` | integer | No | Average days in this stage |
| `pipeline_by_stage[].conversion_rate` | string | No | Historical stage conversion rate |

## Performance Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `win_rate` | string | Yes | Closed Won / Total Closed (28.5% format) |
| `loss_rate` | string | No | Closed Lost / Total Closed |
| `avg_deal_size` | string | No | Average deal value ($85K format) |
| `sales_cycle_days` | integer | No | Average days to close a deal |

## Deal Velocity

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `deal_velocity.avg_days_to_close` | integer | No | Average days from creation to close |
| `deal_velocity.median_days_to_close` | integer | No | Median days to close |
| `deal_velocity.deals_progressed_this_period` | integer | No | Deals that moved stages |

## Risk Indicators

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `slipping_deals.count` | integer | No | Deals past expected close date |
| `slipping_deals.value` | string | No | Value of slipping deals |
| `slipping_deals.percentage_of_pipeline` | string | No | Slipping as % of pipeline |
| `stale_deals.count` | integer | No | Deals with no activity 30+ days |
| `stale_deals.value` | string | No | Value of stale deals |

## Pipeline Generation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `new_pipeline.deal_count` | integer | No | New deals created in period |
| `new_pipeline.value` | string | No | Value of new pipeline |
| `new_pipeline.vs_previous_period` | string | No | Change vs prior period (+15.0%) |

## Closed Business

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `closed_this_period.won_count` | integer | No | Deals won in period |
| `closed_this_period.won_value` | string | No | Value of closed won |
| `closed_this_period.lost_count` | integer | No | Deals lost in period |
| `closed_this_period.lost_value` | string | No | Value of closed lost |

## Forecast Metrics

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `forecast.commit` | string | No | Committed forecast value |
| `forecast.best_case` | string | No | Best case forecast |
| `forecast.upside` | string | No | Upside pipeline value |
| `forecast.accuracy_last_period` | string | No | Previous period forecast accuracy |

## Health Assessment

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `health_status` | enum | Yes | HEALTHY, AT_RISK, or CRITICAL |
| `health_indicators` | array | No | Key metric observations |
| `health_indicators[].metric` | string | No | Metric name |
| `health_indicators[].status` | enum | No | healthy, warning, or critical |
| `health_indicators[].observation` | string | No | Analysis or recommendation |
| `recommendations` | array | No | Actionable recommendations |

## Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document_type` | string | Yes | Always "pipeline_health_report" |
| `generated_at` | datetime | No | ISO 8601 generation timestamp |

## Health Status Guidelines

### HEALTHY
- Coverage ratio >3x quota
- Win rate >25%
- Less than 10% of pipeline slipping
- New pipeline meeting or exceeding targets
- Stage conversion rates on track

### AT RISK
- Coverage ratio 2-3x quota
- Win rate 15-25%
- 10-20% of pipeline slipping
- New pipeline below target
- Stage velocity slowing

### CRITICAL
- Coverage ratio <2x quota
- Win rate <15%
- More than 20% of pipeline slipping
- Significant pipeline gaps
- Multiple stale deals

## Key Sales Metrics Explained

| Metric | Definition | Healthy Range |
|--------|------------|---------------|
| Coverage Ratio | Open Pipeline / Quota | 3-4x |
| Win Rate | Won / (Won + Lost) | >25% |
| Sales Cycle | Avg days to close | Industry dependent |
| ASP | Total Won Value / Deals Won | Trending up |
| Slipping % | Past due deals / Total pipeline | <10% |
| Pipe Gen | New opps created value | Meeting target |
| Forecast Accuracy | Actual / Commit | >85% |

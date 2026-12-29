# Monitoring runbook and validation plan

**Design only.** The following commands, queries, thresholds and results are illustrative, not execution evidence. Use an approved staging environment, synthetic records, and workload-owner authorization before enabling or exercising alerts.

## A. Initial setup and evidence

1. Deploy the environment-specific monitoring resources and their scoped role assignments. Configure Diagnostic Settings and DCR associations for approved data sources. Start with staging.
2. Enable supported Application Insights instrumentation on the application, then send approved traffic. In the environment's Log Analytics workspace, verify fresh `AppRequests` and `AppDependencies` rows and matching operation IDs. Verify telemetry separately from the private test.
3. Validate VM agent records and Network Watcher Connection Monitor results. From the intended probe source, resolve the fictional service DNS name and confirm private routing and TLS trust. Do not expose the application publicly to enable monitoring.
4. Install and register an extension-based User Hybrid Runbook Worker in the approved private network; use a dedicated worker group and least-privilege identity. Make the fixed test endpoint and identity configuration non-user-modifiable.
5. Create the custom table and direct-ingestion DCR below, authorize the observed runtime identity on that DCR (Monitoring Metrics Publisher), then send a synthetic record. Confirm the expected schema, event time and latency in the workspace. Use a DCE for Private Link where required.
6. Configure alert rules and Action Groups. Use the Action Group test to confirm delivery, then separately exercise the real rule in staging. Build the Workbook after the underlying data sources are verified.

## B. Private probe design and data contract

The Automation runbook is proposed, not implemented. For scheduled operation use a linked 5-minute schedule if supported; otherwise use an approved trigger capable of that cadence, for example a Logic Apps recurrence calling the Automation job start API with its own managed identity and minimal rights. Validate actual cadence and avoid overlapping jobs. Do not assume an Azure Automation native recurrence supports 5-minute intervals.

For manual execution: **Automation Account → Runbooks → selected approved health-check runbook → Start → Run on Hybrid Worker → approved group.** Check the job start time, status and fresh output; `Completed` only means the script returned, not that the endpoint was healthy. Restrict operators using appropriate job/runbook permissions and an isolated Automation account; verify the intended operator can start the check without editing it or accessing unrelated credentials.

The probe requests the fixed approved private HTTPS health endpoint, uses valid TLS checking, validates expected status and synthetic sentinel value, and records a bounded elapsed time. An HTTPS timeout or invalid response from the working probe means `Unhealthy` for that specific probe path. Worker or configuration failure, or missing telemetry, is `Unknown`. Avoid retries that hide the first failure. A failed upload must be observable in job output; it is not a valid health measurement.

Proposed custom Log Analytics table: `AppHealthProbe_CL`.

| Column | Type | Example (fictional) |
|---|---|---|
| TimeGenerated | datetime | UTC event timestamp |
| Environment | string | staging |
| App | string | cedarline-inventory |
| ProbeLocation | string | private-worker-group-a |
| ProbeMode | string | Scheduled or OnDemand |
| ProbeId | string | unique non-secret execution ID |
| Status | string | Healthy, Unhealthy or Unknown |
| ElapsedMs | real | 184 |
| HttpStatus | int | 200 (null if no response) |
| ReasonCode | string | ExpectedSentinelMatched |

Map `TimeGenerated` in the DCR into the required table timestamp. Authenticate the Logs Ingestion API using the approved identity and emit only this fixed schema. No HTTP response body, token, exception stack containing secrets or real customer identifier may be logged. Deduplicate by ProbeId, and keep scheduled versus on-demand records separate for SLO calculations.

## C. KQL: workspace-based tables

Run these examples from **Log Analytics workspace → Logs**, with the appropriate environment scope. The uppercase `AppRequests`, `AppDependencies`, `AppAvailabilityResults` names and `TimeGenerated`/`DurationMs` columns are workspace-based schemas, not classic Application Insights `requests`/ `dependencies` aliases. The custom table exists only after the proposed ingestion setup.

### Agent freshness (only machines reporting in the selected period)

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| where Category == "Azure Monitor Agent"
| summarize LastHeartbeat=max(TimeGenerated) by Computer
| extend AgeMinutes=datetime_diff("minute", now(), LastHeartbeat)
| order by AgeMinutes desc
```

Compare against the expected VM inventory separately. A machine with no records during the selected interval will not appear in this query. For a missing heartbeat alert, scope to a known expected VM and alert on zero rows; exclude intentionally deallocated machines.

### Request volume, failures and latency

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where AppRoleName == "inventory-web"
| extend Weight=coalesce(ItemCount, 1)
| summarize Requests=sum(Weight),
            Failed=sumif(Weight, Success == false),
            P95Ms=percentilew(DurationMs, Weight, 95)
    by bin(TimeGenerated, 5m)
| extend FailurePct=iff(Requests > 0, 100.0 * Failed / Requests, real(null))
| order by TimeGenerated asc
```

Where sampling is enabled, ItemCount weighting estimates represented request counts and latency distribution. Inspect instrumentation and sampling behavior before relying on this KPI. No rows are not a zero error rate.

### Investigate failed dependencies

```kusto
AppDependencies
| where TimeGenerated > ago(30m)
| where AppRoleName == "inventory-web"
| where Success == false
| project TimeGenerated, OperationId, DependencyType, Target,
          Name, ResultCode, DurationMs
| order by TimeGenerated desc
| take 30
```

Investigate a specific transaction by selecting its OperationId and using the Application Insights transaction details view. Restrict raw dependency content access; the query intentionally does not project the `Data` field.

### Public availability tests (only if used for a separate approved public endpoint)

```kusto
AppAvailabilityResults
| where TimeGenerated > ago(1h)
| summarize TestRuns=count(),
            Successful=countif(Success == true),
            P95Ms=percentile(DurationMs, 95)
    by Name, Location
| extend SuccessPct=iff(TestRuns > 0, 100.0 * Successful / TestRuns, real(null))
```

Do not interpret this table as private application coverage unless an explicitly instrumented custom availability implementation sends valid results from the appropriate location. Cedarline's private worker uses the custom table instead.

### Recent private health result (each mode shown separately)

```kusto
AppHealthProbe_CL
| where TimeGenerated > ago(1h)
| where Environment == "staging" and App == "cedarline-inventory"
| summarize arg_max(TimeGenerated, *) by ProbeLocation, ProbeMode
| project ProbeLocation, ProbeMode, TimeGenerated, Status, ElapsedMs,
          HttpStatus, ReasonCode, ProbeId
```

### Detect two consecutive failed scheduled results

```kusto
AppHealthProbe_CL
| where TimeGenerated > ago(20m)
| where Environment == "staging" and App == "cedarline-inventory"
| where ProbeMode == "Scheduled" and ProbeLocation == "private-worker-group-a"
| summarize arg_max(TimeGenerated, *) by ProbeId
| top 2 by TimeGenerated desc
| summarize Seen=count(), Unhealthy=countif(Status == "Unhealthy"),
            First=min(TimeGenerated), Last=max(TimeGenerated)
| where Seen == 2 and Unhealthy == 2
| where Last > ago(10m) and Last - First <= 10m
```

Configure a log alert on returned row count > 0. Validating cadence and ingestion delay is required before production use; threshold windows are examples, not guarantees.

### Detect missing scheduled telemetry or prolonged unknown status

```kusto
AppHealthProbe_CL
| where TimeGenerated > ago(15m)
| where Environment == "staging" and App == "cedarline-inventory"
| where ProbeMode == "Scheduled" and ProbeLocation == "private-worker-group-a"
| summarize Seen=count(), Conclusive=countif(Status in ("Healthy", "Unhealthy"))
| where Seen == 0 or Conclusive == 0
```

Create a distinct alert for returned row count > 0. This is a monitoring visibility incident, not automatically a confirmed application outage.

### Practice the classification without an app (synthetic only)

```kusto
datatable(ProbeId:string, Status:string, ElapsedMs:real)
[
    "synthetic-001", "Healthy", 184.0,
    "synthetic-002", "Unhealthy", 3000.0,
    "synthetic-003", "Unknown", real(null)
]
| summarize Received=count(),
            Successful=countif(Status == "Healthy"),
            Failed=countif(Status == "Unhealthy"),
            Unknown=countif(Status == "Unknown")
```

Expected by inspection (not executed): 3 received, 1 successful, 1 failed, 1 unknown. The result intentionally does not calculate availability from unknown executions.

## D. Incident triage

| Observation | Immediate next check | Escalation / action |
|---|---|---|
| Missing heartbeat or missing probe results | Verify VM expected state, DCR/agent health, Automation job history, worker connectivity and ingestion failures | Monitoring platform owner; do not claim app failure solely from absent data |
| Functional check failed; host reachable | Check the reason, exact DNS resolution, TLS, expected response, and recent request / dependency telemetry | Application or network owner depending on failing stage |
| Host and network healthy; SQL dependency fails | Inspect SQL error type, identity, permissions and approved read validation; correlate app transaction | DBA/application owner; no broad database rights or log disclosure |
| TCP test failing to private SQL endpoint | Verify destination FQDN resolves to the intended private IP; check route/NSG/firewall, endpoint approval and source scope | Network owner; do not disable security controls as a workaround |
| TCP healthy; subsequent SQL read slow | Inspect AppDependencies duration, Azure SQL CPU/I/O metrics, Query Store symptoms | DBA reviews query plans, blocking and capacity |
| Affected traffic shows slow p95 or 5xx | Application Insights Performance, Failures and transaction details; identify same-time dependency errors | Application team investigates recent deployments and approved rollback |
| Healthy probe and no current incidents after remediation | Verify several recent scheduled results, service owner-approved read and alert resolution | Document timeline, owner, outcome and remaining gaps |

Record the alert time, acknowledgement, first confirmed unhealthy result, recovery validation and resolution. Never equate an Automation job status or a network reachability result with application recovery.

## E. Planned staging validation evidence

Do not execute any of the failure exercises in production. Use controlled synthetic app behavior or a separate mock endpoint with a test owner, restore plan and time limit.

| Exercise | Acceptance evidence (pending) |
|---|---|
| Normal request and dependency | Recent request row and correlated SQL/HTTP dependency with expected result |
| Functional probe | Job ID, fresh output, correctly classified result, synthetic sentinel assertion and matching ingestion record |
| Controlled unexpected response | Failed synthetic request, rule fires, notification arrives, impact isolated |
| Monitoring visibility gap | Stop only test probe delivery in a planned window; distinct missing-data alert fires |
| Recovery | Restore mock response or job delivery; healthy result arrives and stateful alert clears |
| Network vs database | Approved synthetic unreachable endpoint is classified separately from a read/authentication problem |
| Operator authorization | Restricted operator starts the approved runbook, sees output and cannot modify runbook or access unrelated credentials |
| Workbook | Correct environment, scope and fresh values; absent signals clearly marked unknown |
| Cost review | Record measured ingestion/retention and projected charges against the agreed budget |

No evidence has been collected yet. Record timestamps, test IDs, expected versus actual behavior, approver and result when the lab is eventually performed.

## Schema and operations references

- [AppRequests schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/AppRequests)
- [AppDependencies schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/AppDependencies)
- [AppAvailabilityResults schema](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/AppAvailabilityResults)
- [Run Azure Automation runbooks on a Hybrid Worker](https://learn.microsoft.com/en-us/azure/automation/automation-hrw-run-runbooks)
- [Send custom logs using the Logs Ingestion API](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/tutorial-logs-ingestion-portal)
- [Azure Monitor alert processing rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-action-rules)

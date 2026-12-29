# Azure Monitor & Application Observability

**Status:** Architecture case study and operational runbook · Design only · Not deployed or tested

Cedarline Inventory is a fictional internal inventory application hosted on Windows IIS/.NET virtual machines, with Azure SQL Database behind Private Link. The goal is to detect customer-impacting problems, explain their cause, and restore service without mistaking a healthy server for a healthy application. All examples, application names, queries, thresholds and scenarios are independent portfolio material, not employer or customer information.

## 1. Service requirements

| Requirement | Proposed design |
|---|---|
| Application availability | A scheduled functional probe checks a read-only inventory sentinel through the normal application path. |
| Performance | Measure request latency, error rate and failed dependency calls by environment, role and operation. |
| Network visibility | Connection Monitor measures reachability and round-trip time from a representative source to required TCP endpoints. |
| Database visibility | Azure SQL metrics, application dependency spans and an approved read-only query distinguish network, authentication, database performance and data-access failures. |
| On-demand checks | An authorized operator can start a read-only Azure Automation runbook from an approved network location. |
| Incident response | Action Groups deliver actionable alerts; Workbooks and Application Map guide triage. |
| Operational boundaries | Staging and production have separate monitoring resources, access assignments and action groups; infrastructure and application teams have named responsibilities. |

## 2. Target architecture

```mermaid
flowchart TB
  caller[Corporate users] --> vip[Private HTTPS frontend]
  subgraph workload[Illustrative workload subscription and network]
    vip --> app[IIS and .NET application VMs]
    app --> ep[SQL private endpoint]
    ep --> db[(Azure SQL Database)]
    probe[Extension-based Hybrid Runbook Worker] -->|HTTPS functional check| vip
    cm[Network Watcher Connection Monitor source] -->|TCP reachability and RTT| ep
    app --> ama[Azure Monitor Agent]
  end
  subgraph monitoring[Azure monitoring resources]
    ai[Workspace-based Application Insights]
    law[Log Analytics workspace]
    metrics[Azure Monitor Metrics]
    wb[Azure Workbook and Application Map]
    alerts[Alert rules]
    ag[Action Groups]
    automation[Azure Automation account]
    dcr[Data collection rules]
  end
  app -->|OpenTelemetry traces and dependencies| ai
  ai --> law
  ama --> dcr
  probe -->|Sanitized probe outcome via Logs Ingestion API| dcr
  dcr --> law
  cm --> metrics
  cm --> law
  db -->|Selected diagnostic logs| law
  db -->|Platform metrics| metrics
  vip -->|Supported platform metrics| metrics
  automation -->|Scheduled and on-demand jobs| probe
  law --> wb
  metrics --> wb
  ai --> wb
  law --> alerts
  metrics --> alerts
  alerts --> ag
  ag --> team[Service operations team]
```

The private probe follows the same route as an authorized client, including DNS, TLS, load balancing, application and database access. It does **not** require a public application endpoint. Platform logs and Application Insights telemetry are different collection paths; Azure Monitor Agent alone does not collect request traces.

A Standard availability test from Application Insights is appropriate for an intentionally internet-reachable HTTPS endpoint in a separate workload. It can check status, response time, content and TLS certificate validity. It is not the selected monitoring path for Cedarline's private application.

## 3. Signals and what they establish

| Signal | What a success establishes | What it does not establish |
|---|---|---|
| VM CPU, guest counters, Heartbeat | Host metrics or agent ingestion is available | IIS, application or database functionality |
| Standard availability test (public endpoint only) | Configured HTTPS request succeeded from the selected test location | Private network access or an authenticated business workflow |
| Private functional probe | Expected response and known synthetic inventory record returned from an approved client location | Every user workflow is healthy |
| Network Watcher TCP test | Reachability and measured RTT on the configured source/destination path | Database authentication or query success |
| Application Insights request/dependency spans | Observed server-side operations and captured dependency outcomes | Complete telemetry if sampling or instrumentation gaps exist |
| Azure SQL metrics and Query Store | Resource pressure, execution trends and recorded query behavior | Whether a user can access the app at this instant |

For database troubleshooting, compare the three layers in order: TCP path, authenticated database access and application transaction. A successful port check is not proof that SQL queries work. The functional endpoint executes only a least-privilege read against a fixed synthetic record, or approved sentinel view, and validates the expected result. Do not include credentials, inventory data, raw SQL text or full URLs containing query parameters in monitor outputs.

## 4. Instrumentation and collection plan

- Create a staging Application Insights component and Log Analytics workspace, with a separate production pair after acceptance. Instrument the supported .NET runtime using the Azure Monitor OpenTelemetry Distro and configure a stable role name (for example, `inventory-web`). Emit correlation context across supported dependencies. Validate real telemetry before enabling alert rules.
- Associate a Windows Azure Monitor Agent data collection rule (DCR) with the IIS VMs. Collect explicitly selected guest counters and relevant Windows events. Configure Azure resource diagnostic settings for selected supported logs. Collecting everything by default creates avoidable ingestion costs.
- Configure Network Watcher Connection Monitor from the representative private source to the SQL server FQDN and port 1433. Use TCP results and RTT as network evidence, not a database health verdict.
- Use Azure SQL platform metrics (CPU, data I/O, deadlocks, failed connections, space) and Query Store for database-specific investigations. Verify the precise metric names, supported dimensions and export settings for the deployed database tier.
- Create one dedicated Automation account and extension-based Hybrid Runbook Worker group per environment for the fixed-path probe. Use timeouts and a strict endpoint allowlist; no arbitrary URL or query is accepted from operators. Use an approved synthetic identity if authentication is required.
- Configure a Log Analytics custom table and DCR for Logs Ingestion API delivery. Grant the actual monitoring identity only the required ingestion permission on the DCR. Use an approved ingestion endpoint, including a Data Collection Endpoint (DCE) if Private Link is required. The worker also needs the approved Automation and identity service connectivity.
- Scope read roles to the necessary resources. Separate monitoring administration and application operations. Use a dedicated Automation account for the restricted runbook operator population rather than treating portal display or a Workbook button as an authorization boundary.
- Monitor workspace volume, retention and ingestion delay; filter noisy data and use supported sampling when appropriate. Keep probe and alert evidence separate from sampled request traces.

## 5. Initial service objectives and alert matrix (illustrative)

These are proposed engineering targets requiring workload-owner approval and baseline tuning. They are not observed results or contractual guarantees.

| Priority | Signal / proposed trigger | Evaluation and response |
|---|---|---|
| Sev 1 | Two consecutive failed private functional checks from a representative location | Run every 5 minutes; measure detection plus processing delay; notify service operations and app owner. |
| Sev 1 | No scheduled probe result for 15 minutes | Treat as monitoring visibility loss, not confirmed application outage; inspect worker, scheduler and ingestion. |
| Sev 2 | Server request failures exceed 5% with at least 20 requests in a 10-minute window | Evaluate every 5 minutes; inspect failure codes, traces and dependencies. |
| Sev 2 | Observed request p95 exceeds 1 second with at least 20 requests in a 15-minute window | Evaluate every 5 minutes; contrast with baseline and traffic volume, then inspect downstream latency. |
| Sev 2 | Repeated failed SQL TCP checks or severe degradation against baseline | Network team checks DNS, routing, NSG and private endpoint from the source. |
| Sev 3 | Sustained SQL CPU or I/O over 80% in a 15-minute window | DBA reviews Query Store and capacity trends before treating pressure as an incident. |
| Sev 3 | Agent Heartbeat absent for a known expected VM | Check AMA provisioning, connectivity, DCR association and expected VM state. |

Proposed functional objective: at least 99.9% successful scheduled probes monthly during the agreed service window. Report expected, received, failed and missing probe slots separately. An incomplete measurement period is **unknown**, not 100% available. A sampling-based success-rate KPI is not a literal uptime measurement.

Create an Action Group with service owners, a tested notification route and common alert schema where appropriate. Use explicit severity, environment, owning team and runbook reference. Scope maintenance suppression to the approved window; retain records for subsequent review.

## 6. Dashboards and the operational flow

Use Azure Workbooks to combine selected resource metrics, scoped log queries, environment and time-range parameters, availability, error and latency panels, recent dependency failures and missing signal indicators. Application Map shows observed component relationships; transaction diagnostics and correlated operation IDs explain the request path when telemetry is captured. The Automation account is the execution entry point for an on-demand probe; the Workbook reports the latest results but does not authorize or execute checks.

See [RUNBOOK.md](RUNBOOK.md) for workspace-schema KQL, the proposed custom probe contract, triage and a controlled validation plan.

## 7. Acceptance criteria

Before a real deployment is called complete, require timestamped evidence from an approved nonproduction environment: verified VM heartbeat and request/dependency telemetry; successful functional probes; controlled failure and recovery; DNS and TCP diagnostics; proof an expected synthetic database read returns correct data; alert delivery and resolution; isolated operator-runbook access; dashboard freshness and correct environment scope; and an accepted monitoring budget. No protected workload or cloud resources have been created for this case study.

## References

- [Azure Monitor OpenTelemetry instrumentation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable)
- [Application Insights availability tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability)
- [Azure Monitor Agent data collection](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection)
- [Connection Monitor overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-monitor-overview)
- [Monitor Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-sql-database-azure-monitor)
- [Azure SQL metrics and alerts](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-metrics-alerts)
- [Extension-based Hybrid Runbook Worker](https://learn.microsoft.com/en-us/azure/automation/extension-based-hybrid-runbook-worker-install)
- [Logs Ingestion API](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview)
- [Azure Monitor Action Groups](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/action-groups)
- [Azure Workbooks overview](https://learn.microsoft.com/en-us/azure/azure-monitor/visualize/workbooks-overview)

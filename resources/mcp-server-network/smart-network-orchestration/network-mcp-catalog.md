# Network-Relevant MCP Server Catalog

Extracted from the [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) README. Only servers with a direct use case in network operations, infrastructure, security, or data management are listed here.

---

## 1. Network Diagnostics

### Globalping
- **Purpose**: Run ping, traceroute, MTR, HTTP, and DNS resolve commands via the Globalping distributed probe network.
- **Link**: [https://github.com/jsdelivr/globalping-mcp-server](https://github.com/jsdelivr/globalping-mcp-server)
- **CCNA use**: Validate reachability of simulated lab hosts from real-world vantage points; run traceroutes to identify path asymmetries; test DNS resolution for lab domain names.

---

## 2. Observability & Monitoring

### Grafana
- **Purpose**: Search dashboards, investigate incidents, and query datasources in a Grafana instance.
- **Link**: [https://github.com/grafana/mcp-grafana](https://github.com/grafana/mcp-grafana)
- **CCNA use**: Query interface utilization dashboards, review OSPF/BGP state panels, check alert history for simulated network events.

### Dash0
- **Purpose**: Navigate OpenTelemetry resources, investigate incidents, and query metrics, logs, and traces.
- **Link**: [https://github.com/dash0hq/mcp-dash0](https://github.com/dash0hq/mcp-dash0)
- **CCNA use**: Ingest OpenTelemetry data from network devices that support OTel export; correlate trace data with specific routing events.

### Last9
- **Purpose**: Bring real-time production context — logs, metrics, and traces — into the local environment to accelerate debugging.
- **Link**: [https://github.com/last9/last9-mcp-server](https://github.com/last9/last9-mcp-server)
- **CCNA use**: Pull live metrics alongside config changes; use metric context when diagnosing why a routing change caused performance degradation.

### Logfire
- **Purpose**: Access OpenTelemetry traces and metrics through Pydantic's Logfire platform.
- **Link**: [https://github.com/pydantic/logfire-mcp](https://github.com/pydantic/logfire-mcp)
- **CCNA use**: Instrument Python-based network automation scripts and trace their execution alongside device-level telemetry.

### Metoro
- **Purpose**: Query and interact with Kubernetes environments monitored by Metoro.
- **Link**: [https://github.com/metoro-io/metoro-mcp-server](https://github.com/metoro-io/metoro-mcp-server)
- **CCNA use**: If the lab environment runs containerized network functions (e.g., FRRouting in Kubernetes), query pod-level metrics alongside network diagnostics.

### Axiom
- **Purpose**: Query and analyze logs, traces, and all other event data in natural language.
- **Link**: [https://github.com/axiomhq/mcp-server-axiom](https://github.com/axiomhq/mcp-server-axiom)
- **CCNA use**: Ship syslog output from Cisco devices to Axiom; query log events by device name, interface, or error type during incident analysis.

### Comet Opik
- **Purpose**: Query and analyze Opik LLM traces, metrics, and observability data in natural language.
- **Link**: [https://github.com/comet-ml/opik-mcp](https://github.com/comet-ml/opik-mcp)
- **CCNA use**: Track and evaluate the AI agent's own diagnostic reasoning traces; identify patterns in how the agent resolves network issues over time.

---

## 3. Cloud Infrastructure

### AWS Core
- **Purpose**: Core AWS MCP server providing prompt understanding and server management capabilities.
- **Link**: [https://github.com/awslabs/mcp/tree/main/src/core-mcp-server](https://github.com/awslabs/mcp/tree/main/src/core-mcp-server)
- **CCNA use**: Manage the AWS infrastructure that hosts network simulation environments or stores topology backups; bridge lab concepts to real cloud networking.

### AWS CDK
- **Purpose**: Get prescriptive CDK advice, explain CDK Nag rules, check suppressions, and discover AWS Solutions Constructs patterns.
- **Link**: [https://github.com/awslabs/mcp/tree/main/src/cdk-mcp-server](https://github.com/awslabs/mcp/tree/main/src/cdk-mcp-server)
- **CCNA use**: Deploy VPC topologies that mirror the CCNA lab addressing scheme; validate that CDK-defined subnets match the routing tables studied in labs 024–026.

### AWS Cost Analysis
- **Purpose**: Analyze CDK projects to identify AWS services used and retrieve pricing information.
- **Link**: [https://github.com/awslabs/mcp/tree/main/src/cost-analysis-mcp-server](https://github.com/awslabs/mcp/tree/main/src/cost-analysis-mcp-server)
- **CCNA use**: Estimate cost of cloud-hosted network lab environments (Transit Gateway, VPN, Direct Connect) when transitioning from Packet Tracer to AWS.

### Cloudflare
- **Purpose**: Deploy, configure, and interrogate resources on the Cloudflare developer platform (Workers, KV, R2, D1).
- **Link**: [https://github.com/cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)
- **CCNA use**: Manage DNS records and firewall rules; use Cloudflare's global network as a real-world analogue to the routing and ACL concepts from labs 024–029.

### Google Cloud Run
- **Purpose**: Deploy containerized applications to Google Cloud Run.
- **Link**: [https://github.com/GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp)
- **CCNA use**: Deploy containerized network tools (Netflow collectors, SNMP exporters) to Cloud Run for use alongside physical or simulated lab devices.

### Azure DevOps
- **Purpose**: Bring Azure DevOps pipelines, repositories, and boards directly to AI agents.
- **Link**: [https://github.com/microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)
- **CCNA use**: Store Cisco IOS config exports in Azure DevOps repos; trigger pipeline jobs that validate configs against compliance rules before deployment.

---

## 4. Security

### Cycode
- **Purpose**: Boost security in the development lifecycle via SAST, SCA, secrets scanning, and IaC scanning.
- **Link**: [https://github.com/cycodehq/cycode-cli#mcp-command-experiment](https://github.com/cycodehq/cycode-cli#mcp-command-experiment)
- **CCNA use**: Scan Ansible/Terraform network automation scripts for hardcoded credentials and insecure IaC patterns before they are applied to lab or production devices.

### Armor Crypto MCP
- **Purpose**: Interface with multiple blockchains for staking, DeFi, swaps, wallet management, and coin lookup.
- **Link**: [https://github.com/armorwallet/armor-crypto-mcp](https://github.com/armorwallet/armor-crypto-mcp)
- **CCNA use**: Limited direct network relevance. Potentially useful for studying cryptographic concepts (key exchange, digital signatures) that underpin SSH and IPSec, as covered in lab 023.

### IP2Location.io
- **Purpose**: Retrieve geolocation information for an IP address via the IP2Location.io API.
- **Link**: [https://github.com/ip2location/mcp-ip2location-io](https://github.com/ip2location/mcp-ip2location-io)
- **CCNA use**: Enrich traceroute hop data with geolocation; identify the physical path of packets across the internet during Globalping diagnostics.

### IPLocate
- **Purpose**: Look up IP geolocation, network information, detect proxies and VPNs, and find abuse contact details.
- **Link**: [https://github.com/iplocate/mcp-server-iplocate](https://github.com/iplocate/mcp-server-iplocate)
- **CCNA use**: Validate that public IPs reachable from the lab belong to expected ASNs; detect unexpected proxy hops in traceroute output.

---

## 5. Database / Data Plane

### ClickHouse
- **Purpose**: Query a ClickHouse database server.
- **Link**: [https://github.com/ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse)
- **CCNA use**: Store Netflow records or SNMP poll results in ClickHouse; query high-volume time-series traffic data to identify bandwidth-heavy flows.

### Milvus
- **Purpose**: Search, query, and interact with data in a Milvus vector database.
- **Link**: [https://github.com/zilliztech/mcp-server-milvus](https://github.com/zilliztech/mcp-server-milvus)
- **CCNA use**: Embed and store network documentation (RFCs, vendor guides, lab notes) for semantic search; retrieve relevant configuration examples by describing the problem in natural language.

### GreptimeDB
- **Purpose**: Provide AI assistants with structured access to explore and analyze data in GreptimeDB.
- **Link**: [https://github.com/GreptimeTeam/greptimedb-mcp-server](https://github.com/GreptimeTeam/greptimedb-mcp-server)
- **CCNA use**: GreptimeDB is designed for time-series and observability data; ideal for storing interface counters, error rates, and CPU metrics from network devices.

### Couchbase
- **Purpose**: Interact with data stored in Couchbase clusters using natural language.
- **Link**: [https://github.com/Couchbase-Ecosystem/mcp-server-couchbase](https://github.com/Couchbase-Ecosystem/mcp-server-couchbase)
- **CCNA use**: Store device inventory (hostname, IP, model, IOS version) as JSON documents; query the inventory in natural language when planning a maintenance window.

### Meilisearch
- **Purpose**: Interact with and query a Meilisearch full-text and semantic search API.
- **Link**: [https://github.com/meilisearch/meilisearch-mcp](https://github.com/meilisearch/meilisearch-mcp)
- **CCNA use**: Index Cisco IOS command references, lab notes, and RFC text; run fast full-text searches when looking up a command syntax mid-session.

### MotherDuck
- **Purpose**: Query and analyze data with MotherDuck (cloud) and local DuckDB.
- **Link**: [https://github.com/motherduckdb/mcp-server-motherduck](https://github.com/motherduckdb/mcp-server-motherduck)
- **CCNA use**: Run ad-hoc analytical queries against exported CSV/Parquet network logs (Netflow, syslog) stored locally; no additional database server required.

---

## 6. Automation & Orchestration

### Make (Integromat)
- **Purpose**: Turn Make scenarios into callable tools for AI assistants.
- **Link**: [https://github.com/integromat/make-mcp-server](https://github.com/integromat/make-mcp-server)
- **CCNA use**: Trigger pre-built Make scenarios from the AI agent — for example, a scenario that emails a network health report or creates a Jira ticket when a diagnostic finds packet loss above threshold.

### AgentRPC
- **Purpose**: Connect to any function, any language, across network boundaries.
- **Link**: [https://github.com/agentrpc/agentrpc](https://github.com/agentrpc/agentrpc)
- **CCNA use**: Expose Python or Go network automation functions (Netmiko scripts, NAPALM getters) as remote MCP tools without wrapping them in a full MCP server implementation.

### Mastra
- **Purpose**: Client implementation for Mastra, providing seamless integration with MCP-compatible AI models and tools.
- **Link**: [https://github.com/mastra-ai/mastra/tree/main/packages/mcp](https://github.com/mastra-ai/mastra/tree/main/packages/mcp)
- **CCNA use**: Build multi-step network automation agents with Mastra's workflow primitives; orchestrate sequences like "discover topology → validate configs → run diagnostics → generate report".

### Integration App
- **Purpose**: Interact with any other SaaS application on behalf of users.
- **Link**: [https://github.com/integration-app/mcp-server](https://github.com/integration-app/mcp-server)
- **CCNA use**: Connect the network orchestration agent to external systems (ServiceNow, PagerDuty, Slack) to create incident tickets or send alerts when diagnostics detect anomalies.

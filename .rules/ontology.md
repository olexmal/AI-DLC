# Domain-Specific Ontology: MCP Server Development

## Purpose
This ontology establishes a shared understanding between AI and human collaborators for MCP (Model Context Protocol) server development. It defines precise meanings for domain concepts, ensuring AI accurately captures and converts human intent.

---

## Core Concepts

### MCP (Model Context Protocol)
**Definition**: A protocol that enables AI models to interact with external tools, data sources, and services through a standardized interface.

**Key Characteristics**:
- Standardized communication protocol
- Tool/resource/prompt provider pattern
- JSON-RPC based messaging
- Server-client architecture

**Related Terms**: MCP server, MCP client, protocol, tool provider

---

### MCP Server
**Definition**: An application that implements the MCP protocol to expose tools, resources, or prompts to AI models.

**Responsibilities**:
- Expose capabilities (tools/resources/prompts)
- Handle protocol messages (JSON-RPC)
- Validate inputs
- Execute operations
- Return structured results

**Components**:
- Server initialization
- Tool handlers
- Resource handlers
- Schema definitions
- Error handling

**Related Terms**: server implementation, tool provider, resource provider

---

### Tool
**Definition**: An executable function exposed by an MCP server that performs a specific operation.

**Structure**:
- Name (unique identifier)
- Description (human-readable purpose)
- Input schema (JSON Schema)
- Output format (structured data)
- Handler function (implementation)

**Examples**: `search_database`, `send_email`, `calculate_metrics`

**Related Terms**: tool handler, tool schema, tool invocation

---

### Resource
**Definition**: Data or content that can be read by AI models through the MCP server.

**Types**:
- Static resources (files, documents)
- Dynamic resources (API data, database queries)
- Generated resources (computed data)

**Structure**:
- URI (unique identifier)
- Name (human-readable)
- Description
- MIME type
- Content retrieval method

**Related Terms**: resource URI, resource handler, resource content

---

### Prompt
**Definition**: Pre-defined prompt templates or patterns exposed by the MCP server.

**Purpose**:
- Standardize common interactions
- Provide guidance for AI models
- Encapsulate domain expertise

**Related Terms**: prompt template, prompt handler

---

### Schema
**Definition**: JSON Schema definition that describes the structure and validation rules for tool inputs or outputs.

**Components**:
- Type definitions
- Required fields
- Validation rules
- Default values
- Descriptions

**Related Terms**: JSON Schema, input schema, validation

---

### Handler
**Definition**: The implementation function that executes when a tool or resource is invoked.

**Responsibilities**:
- Parse and validate input
- Execute business logic
- Handle errors gracefully
- Return structured output
- Log operations

**Types**:
- Tool handler
- Resource handler
- Prompt handler

**Related Terms**: handler function, implementation, executor

---

## Development Concepts

### Business Intent
**Definition**: High-level goals and requirements expressed by the human, without implementation details.

**Examples**:
- "Create an MCP server that helps manage TODO tasks"
- "I need to expose database search functionality to AI models"
- "Build a tool that validates JSON schemas"

**AI Translation**: Convert business intent → formal specifications → implementation

---

### Specification
**Definition**: Formal, detailed description of what the system should do.

**Components**:
- Functional requirements
- Non-functional requirements
- Input/output contracts
- Success criteria
- Constraints

**Quality Criteria**:
- Unambiguous
- Verifiable
- Complete
- Consistent

---

### Architecture
**Definition**: High-level structure and organization of the system.

**For MCP Servers**:
- Server framework choice (stdio, SSE, HTTP)
- Language/runtime
- Data storage approach
- Error handling strategy
- Testing strategy
- Deployment model

**Related Terms**: design, structure, patterns

---

### Artifact
**Definition**: Any deliverable produced during the development lifecycle.

**Types**:
- Requirements documents
- Specifications
- Source code
- Tests
- Documentation
- Configuration files
- Deployment scripts

**Quality Gates**: All artifacts require human validation before progression

---

## Quality Concepts

### Validation
**Definition**: Human review and approval of AI-generated artifacts.

**Validation Points**:
- After specification generation
- After architecture proposal
- After code generation (critical paths)
- Before deployment
- After major refactoring

**Human Decision**: Approve, reject, or request iteration

---

### Test Coverage
**Definition**: Measure of how thoroughly the code is tested.

**Types**:
- Unit tests (individual functions)
- Integration tests (component interactions)
- End-to-end tests (full workflows)
- Error case tests (edge cases, failures)

**Target**: Minimum 80% coverage for critical paths

---

### Iteration
**Definition**: Cycle of generation → validation → refinement.

**Process**:
1. AI generates artifact
2. Human reviews
3. Human provides feedback
4. AI refines artifact
5. Repeat until validated

---

## Communication Patterns

### Question Format
**AI Asks Human**:
- Clarification questions (resolve ambiguity)
- Decision questions (require human judgment)
- Validation requests (approve/reject artifacts)
- Priority questions (trade-off decisions)

**Human Asks AI**:
- Status queries
- Explanation requests
- Alternative proposals
- Impact analysis

---

### Feedback Format
**Human to AI**:
- "Approved" - proceed to next phase
- "Rejected because..." - explain issue
- "Modify by..." - specific change request
- "Alternative approach..." - suggest different direction

**AI to Human**:
- Present options with trade-offs
- Explain reasoning
- Highlight risks
- Recommend approach (with justification)

---

## Project-Specific Terms: Machine Inventory Management

### Node
**Definition**: A unified term representing any manageable infrastructure entity including virtual machines, bare-metal servers, and cloud instances.

**Attributes**:
- Identity (name, hostname, unique ID)
- Network information (IP addresses, DNS)
- Operating system (distribution, version, kernel)
- Hardware specifications (CPU, memory, disk)
- Status (online, offline, unreachable)
- Health state (healthy, degraded, critical)

**Types**:
- Virtual Machine (VM)
- Bare-metal server
- Cloud instance (AWS EC2, Azure VM, GCP Compute)

**Lifecycle States**:
- Discovered (newly found)
- Inventoried (metadata collected)
- Monitored (active monitoring)
- Offline (not reachable)
- Decommissioned (removed from inventory)

**Related Terms**: host, server, instance, machine

---

### Inventory
**Definition**: Comprehensive catalog of all nodes and their attributes maintained by the system.

**Purpose**:
- Single source of truth for infrastructure
- Track node metadata and configurations
- Historical tracking of changes
- Capacity planning data

**Components**:
- Node registry (all discovered nodes)
- Metadata store (node attributes)
- Status tracking (current state)
- Change history (audit trail)

**Operations**:
- Discovery (finding new nodes)
- Registration (adding to inventory)
- Update (refreshing information)
- Removal (decommissioning)

**Related Terms**: registry, catalog, database

---

### System Metrics
**Definition**: Quantitative measurements of node performance and resource utilization.

**Core Metrics**:
- **CPU**: Utilization percentage, load average, core count
- **Memory**: Total, used, free, available, swap usage
- **Disk**: Total capacity, used space, free space, I/O rates
- **Network**: Bandwidth, packet rates, connections

**Collection Characteristics**:
- Real-time (current values)
- Time-series (historical trends)
- Aggregated (averages, peaks, minimums)
- Freshness (< 5 minutes target)

**Use Cases**:
- Performance monitoring
- Capacity planning
- Anomaly detection
- Resource optimization

**Related Terms**: telemetry, monitoring data, performance data

---

### Package
**Definition**: Software component installed on a node, managed by the operating system's package manager.

**Attributes**:
- Name (package identifier)
- Version (current installed version)
- Architecture (x86_64, arm64, etc.)
- Repository (source location)
- Dependencies (required packages)
- Status (installed, upgradable, broken)

**Operations**:
- Inventory (list installed packages)
- Update check (find available updates)
- Upgrade (install newer version)
- Dependency resolution (handle requirements)

**Package Managers**:
- apt/dpkg (Debian, Ubuntu)
- yum/rpm (CentOS, RHEL)
- dnf (Fedora, RHEL 8+)
- zypper (SUSE)

**Related Terms**: software package, dependency, update, patch

---

### Health Status
**Definition**: Overall condition of a node indicating its operational state and any detected issues.

**Status Levels**:
- **Healthy**: No issues, all systems normal
- **Warning**: Minor issues detected, non-critical
- **Degraded**: Significant issues, reduced functionality
- **Critical**: Severe issues, immediate attention required
- **Unknown**: Unable to determine status

**Health Indicators**:
- System errors in logs
- Resource exhaustion (CPU, memory, disk)
- Failed services or processes
- Security vulnerabilities
- Configuration issues
- Performance degradation

**Related Terms**: node health, system status, operational state

---

### Issue
**Definition**: A detected problem, error, misconfiguration, or anomaly on a node that requires attention or remediation.

**Issue Types**:
- **System Error**: OS-level errors, kernel panics, crashes
- **Resource Issue**: Exhaustion, bottlenecks, capacity problems
- **Security Issue**: Vulnerabilities, misconfigurations, patches needed
- **Service Issue**: Failed or degraded services
- **Configuration Issue**: Incorrect settings, conflicts
- **Performance Issue**: Slowness, high latency, degradation

**Issue Attributes**:
- Severity (critical, high, medium, low)
- Category (error, warning, info)
- Detection time (when found)
- Affected component (what's impacted)
- Impact (scope and consequences)

**Related Terms**: problem, error, vulnerability, incident

---

### Remediation
**Definition**: The process of diagnosing and fixing detected issues on nodes.

**Remediation Workflow**:
1. **Detection**: Identify issue exists
2. **Diagnosis**: Determine root cause
3. **Planning**: Generate fix strategy
4. **Execution**: Apply remediation steps
5. **Validation**: Verify issue resolved

**Remediation Types**:
- **Automated**: System applies fix automatically
- **Guided**: System provides steps, human executes
- **Manual**: Requires human intervention and expertise

**Remediation Plan**:
- Root cause analysis
- Step-by-step instructions
- Expected outcomes
- Rollback procedure
- Validation checks

**Related Terms**: fix, resolution, repair, recovery

---

### Security Patch
**Definition**: Software update that addresses security vulnerabilities in packages or the operating system.

**Characteristics**:
- Critical priority (security-related)
- Addresses CVE (Common Vulnerabilities and Exposures)
- Often requires timely application
- May require system restart

**Patch Management**:
- Detection (identify available patches)
- Assessment (evaluate impact and urgency)
- Scheduling (plan application window)
- Application (install updates)
- Verification (confirm successful installation)

**Related Terms**: security update, vulnerability fix, CVE patch

---

### SSH Connectivity
**Definition**: Secure Shell protocol-based connection method used to access and manage nodes remotely.

**Connection Methods**:
- Key-based authentication (preferred)
- Certificate-based authentication
- Password authentication (less secure)

**Connection Attributes**:
- Host (IP or hostname)
- Port (default 22)
- User (SSH username)
- Credentials (key, certificate, password)
- Connection timeout

**Operations via SSH**:
- Execute commands remotely
- Transfer files (SCP, SFTP)
- Collect system information
- Apply configurations
- Install/update packages

**Related Terms**: SSH, remote access, secure connection

---

### Discovery
**Definition**: The process of automatically finding and identifying nodes in the infrastructure.

**Discovery Methods**:
- Network scanning (IP range scanning)
- Cloud API integration (query cloud providers)
- Configuration management integration (Ansible, Puppet, Chef)
- Manual registration (explicit addition)
- Agent-based (nodes report themselves)

**Discovery Output**:
- Node list (found entities)
- Basic metadata (IPs, hostnames)
- Accessibility status (reachable/unreachable)

**Related Terms**: scanning, detection, enumeration

---

### Monitoring
**Definition**: Continuous observation and tracking of node status, metrics, and health over time.

**Monitoring Aspects**:
- **Status Monitoring**: Node reachability and availability
- **Performance Monitoring**: Resource metrics and trends
- **Health Monitoring**: Error detection and system state
- **Security Monitoring**: Vulnerability and compliance tracking

**Monitoring Characteristics**:
- Continuous (ongoing, not one-time)
- Real-time (current data)
- Historical (trend analysis)
- Alerting (notification on issues)

**Related Terms**: observation, tracking, surveillance

---

### Compliance
**Definition**: Adherence to defined standards, policies, and security requirements for system configuration and maintenance.

**Compliance Areas**:
- Security patching (timely updates)
- Configuration standards (baseline adherence)
- Package management (approved software only)
- Access control (proper permissions)
- Audit logging (activity tracking)

**Compliance Operations**:
- Check (assess current state)
- Report (document compliance status)
- Remediate (fix non-compliant items)
- Enforce (apply policies)

**Related Terms**: policy adherence, standards compliance, audit

---

### Threshold
**Definition**: Predefined limit or boundary for a metric that, when exceeded, triggers an alert or changes health status.

**Threshold Types**:
- **Critical**: Severe condition requiring immediate action
- **Warning**: Concerning condition requiring attention
- **Info**: Notable condition for awareness

**Common Thresholds**:
- CPU usage > 90% (critical)
- Memory usage > 85% (warning)
- Disk usage > 90% (critical)
- High load average (warning)

**Related Terms**: limit, boundary, alert trigger

---

### Infrastructure Node Management MCP Server
**Definition**: The specific MCP server being developed in this project for comprehensive Linux infrastructure management.

**Purpose**: Provide comprehensive machine inventory management, system monitoring, and automated issue resolution for Linux-based infrastructure nodes through MCP protocol.

**Core Capabilities**:
1. Node discovery and inventory management
2. Real-time system metrics collection
3. Package inventory and update management
4. Health monitoring and issue detection
5. Automated issue resolution with AI-powered diagnosis

**Scope**:
- Linux distributions (Ubuntu, CentOS, RHEL, Debian, Amazon Linux)
- Infrastructure types (on-premise, AWS, Azure, GCP, hybrid)
- SSH-based connectivity and management
- Tools, resources, and prompts for AI model integration

**Success Criteria**:
- 100% of Linux nodes inventoried and monitored
- Real-time metrics with < 5-minute freshness
- 50% reduction in manual inventory tasks
- 99.9% successful node connectivity and data collection

**Related Terms**: machine inventory MCP server, infrastructure management server

---

## Ontology Evolution

This ontology is a living document. As the project progresses:
- New terms may be added
- Definitions may be refined
- Examples may be expanded
- Project-specific terms will be defined

**Last Updated**: 2025-11-11 (Extended with Machine Inventory Management domain terms)


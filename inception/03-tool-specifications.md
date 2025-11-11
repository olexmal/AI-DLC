# Tool & Resource Specifications
## Infrastructure Node Management MCP Server

**Version**: 1.0  
**Date**: 2025-11-11  
**Phase**: Inception  
**Status**: Draft - Awaiting Human Validation

---

## 1. Overview

This document provides detailed specifications for all MCP tools and resources exposed by the Infrastructure Node Management MCP Server. Each specification includes complete input schemas, output formats, error cases, and implementation notes.

---

## 2. Tool Categories

The MCP server exposes **15 tools** organized into 5 categories:

1. **Node Discovery & Management** (4 tools)
2. **System Metrics** (3 tools)
3. **Package Management** (3 tools)
4. **Health Monitoring** (3 tools)
5. **Issue Remediation** (2 tools)

---

## 3. Node Discovery & Management Tools

### 3.1 Tool: `discover_node`

**Purpose**: Discover and register a new node in the inventory

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "host": {
      "type": "string",
      "description": "IP address or hostname of the node"
    },
    "port": {
      "type": "integer",
      "description": "SSH port number",
      "default": 22,
      "minimum": 1,
      "maximum": 65535
    },
    "username": {
      "type": "string",
      "description": "SSH username for authentication"
    },
    "ssh_key_path": {
      "type": "string",
      "description": "Path to SSH private key file (optional if using agent)"
    },
    "ssh_password": {
      "type": "string",
      "description": "SSH password (not recommended, use keys instead)"
    }
  },
  "required": ["host", "username"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node": {
    "id": "node_abc123",
    "hostname": "web-server-01",
    "ip_address": "192.168.1.100",
    "os_distribution": "Ubuntu",
    "os_version": "22.04",
    "kernel_version": "5.15.0-76-generic",
    "cpu_count": 4,
    "total_memory_mb": 8192,
    "total_disk_gb": 500,
    "status": "online",
    "discovered_at": "2025-11-11T10:30:00Z"
  }
}
```

**Error Cases**:
- `connection_failed`: Cannot establish SSH connection
- `authentication_failed`: Invalid credentials
- `already_exists`: Node with same hostname already in inventory
- `unsupported_os`: Operating system is not Linux

**Implementation Notes**:
- Test SSH connectivity before registration
- Collect system information via SSH commands
- Generate unique node_id (UUID)
- Store in database
- Log discovery event

---

### 3.2 Tool: `list_nodes`

**Purpose**: List all nodes in inventory with optional filtering

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["online", "offline", "unreachable", "all"],
      "description": "Filter by node status",
      "default": "all"
    },
    "health_status": {
      "type": "string",
      "enum": ["healthy", "warning", "degraded", "critical", "unknown", "all"],
      "description": "Filter by health status",
      "default": "all"
    },
    "os_distribution": {
      "type": "string",
      "description": "Filter by OS distribution (e.g., 'Ubuntu', 'CentOS')"
    },
    "limit": {
      "type": "integer",
      "description": "Maximum number of nodes to return",
      "default": 100,
      "minimum": 1,
      "maximum": 1000
    }
  }
}
```

**Output Format**:
```json
{
  "success": true,
  "count": 42,
  "nodes": [
    {
      "id": "node_abc123",
      "hostname": "web-server-01",
      "ip_address": "192.168.1.100",
      "os_distribution": "Ubuntu",
      "os_version": "22.04",
      "status": "online",
      "health_status": "healthy",
      "last_seen": "2025-11-11T10:30:00Z"
    }
  ]
}
```

**Error Cases**:
- `database_error`: Cannot query database
- `invalid_filter`: Invalid filter value provided

**Implementation Notes**:
- Query database with filters
- Order by last_seen DESC
- Implement pagination

---

### 3.3 Tool: `get_node_details`

**Purpose**: Get comprehensive details about a specific node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node": {
    "id": "node_abc123",
    "hostname": "web-server-01",
    "ip_address": "192.168.1.100",
    "os_distribution": "Ubuntu",
    "os_version": "22.04",
    "kernel_version": "5.15.0-76-generic",
    "cpu_count": 4,
    "total_memory_mb": 8192,
    "total_disk_gb": 500,
    "status": "online",
    "health_status": "warning",
    "last_seen": "2025-11-11T10:30:00Z",
    "created_at": "2025-11-10T08:00:00Z",
    "current_metrics": {
      "cpu_usage_percent": 45.2,
      "memory_used_mb": 6144,
      "disk_used_gb": 375,
      "load_average_1min": 1.5
    },
    "issue_summary": {
      "critical": 0,
      "high": 0,
      "medium": 2,
      "low": 1
    }
  }
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `database_error`: Cannot query database

**Implementation Notes**:
- Fetch from database
- Include latest metrics if available
- Include issue count summary

---

### 3.4 Tool: `remove_node`

**Purpose**: Remove a node from inventory

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node to remove"
    },
    "delete_history": {
      "type": "boolean",
      "description": "Whether to delete historical data (metrics, issues)",
      "default": false
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "message": "Node removed from inventory",
  "node_id": "node_abc123"
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `database_error`: Cannot delete from database

**Implementation Notes**:
- Delete node record
- Optionally cascade delete metrics and issues
- Log removal event

---

## 4. System Metrics Tools

### 4.1 Tool: `get_node_metrics`

**Purpose**: Get current system metrics for a specific node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    },
    "refresh": {
      "type": "boolean",
      "description": "Force fresh collection (ignore cache)",
      "default": false
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "timestamp": "2025-11-11T10:30:00Z",
  "metrics": {
    "cpu": {
      "usage_percent": 45.2,
      "load_average_1min": 1.5,
      "load_average_5min": 1.8,
      "load_average_15min": 2.0,
      "core_count": 4
    },
    "memory": {
      "total_mb": 8192,
      "used_mb": 6144,
      "available_mb": 2048,
      "usage_percent": 75.0,
      "swap_total_mb": 4096,
      "swap_used_mb": 512
    },
    "disk": {
      "total_gb": 500,
      "used_gb": 375,
      "available_gb": 125,
      "usage_percent": 75.0,
      "partitions": [
        {
          "mount_point": "/",
          "total_gb": 450,
          "used_gb": 350,
          "available_gb": 100,
          "usage_percent": 77.8
        }
      ]
    },
    "network": {
      "interfaces": [
        {
          "name": "eth0",
          "rx_bytes": 1048576000,
          "tx_bytes": 524288000
        }
      ]
    }
  },
  "freshness_seconds": 120
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `node_unreachable`: Cannot connect to node
- `collection_failed`: Metrics collection failed
- `timeout`: Collection exceeded timeout

**Implementation Notes**:
- Check cache first (if not refresh)
- Execute SSH commands to collect metrics
- Parse and normalize output
- Store in database
- Return formatted result

---

### 4.2 Tool: `get_metrics_history`

**Purpose**: Get historical metrics for a node over a time period

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    },
    "hours": {
      "type": "integer",
      "description": "Number of hours of history to retrieve",
      "default": 24,
      "minimum": 1,
      "maximum": 720
    },
    "metrics": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["cpu", "memory", "disk", "all"]
      },
      "description": "Which metrics to include",
      "default": ["all"]
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "time_range": {
    "start": "2025-11-10T10:30:00Z",
    "end": "2025-11-11T10:30:00Z"
  },
  "data_points": 288,
  "metrics": [
    {
      "timestamp": "2025-11-11T10:25:00Z",
      "cpu_usage_percent": 45.2,
      "memory_usage_percent": 75.0,
      "disk_usage_percent": 75.0
    },
    {
      "timestamp": "2025-11-11T10:20:00Z",
      "cpu_usage_percent": 42.1,
      "memory_usage_percent": 74.5,
      "disk_usage_percent": 75.0
    }
  ]
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `no_data`: No historical data available
- `database_error`: Cannot query database

**Implementation Notes**:
- Query time-series data from database
- Filter by time range
- Order by timestamp DESC
- Include only requested metrics

---

### 4.3 Tool: `compare_nodes`

**Purpose**: Compare metrics across multiple nodes

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_ids": {
      "type": "array",
      "items": {"type": "string"},
      "description": "List of node IDs to compare",
      "minItems": 2,
      "maxItems": 10
    },
    "metric": {
      "type": "string",
      "enum": ["cpu", "memory", "disk"],
      "description": "Metric to compare",
      "default": "cpu"
    }
  },
  "required": ["node_ids"]
}
```

**Output Format**:
```json
{
  "success": true,
  "comparison": [
    {
      "node_id": "node_abc123",
      "hostname": "web-server-01",
      "cpu_usage_percent": 45.2,
      "rank": 2
    },
    {
      "node_id": "node_def456",
      "hostname": "web-server-02",
      "cpu_usage_percent": 62.8,
      "rank": 1
    }
  ],
  "average": 54.0,
  "highest": 62.8,
  "lowest": 45.2
}
```

**Error Cases**:
- `invalid_node_count`: Too few or too many nodes
- `nodes_not_found`: One or more nodes don't exist
- `metrics_unavailable`: Metrics not available for comparison

**Implementation Notes**:
- Fetch latest metrics for all nodes
- Calculate comparison statistics
- Rank nodes by metric value
- Include averages and extremes

---

## 5. Package Management Tools

### 5.1 Tool: `list_packages`

**Purpose**: List installed packages on a node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    },
    "filter": {
      "type": "string",
      "description": "Filter package names (substring match)"
    },
    "limit": {
      "type": "integer",
      "description": "Maximum number of packages to return",
      "default": 100,
      "minimum": 1,
      "maximum": 10000
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "package_manager": "apt",
  "package_count": 1432,
  "packages": [
    {
      "name": "nginx",
      "version": "1.18.0-0ubuntu1.4",
      "architecture": "amd64",
      "status": "installed"
    },
    {
      "name": "python3",
      "version": "3.10.6-1~22.04",
      "architecture": "amd64",
      "status": "installed"
    }
  ]
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `node_unreachable`: Cannot connect to node
- `package_manager_not_found`: No supported package manager detected
- `command_failed`: Package listing command failed

**Implementation Notes**:
- Detect package manager
- Execute appropriate listing command
- Parse output
- Apply filter if provided
- Store in database (cache)

---

### 5.2 Tool: `check_updates`

**Purpose**: Check for available package updates on a node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    },
    "security_only": {
      "type": "boolean",
      "description": "Show only security updates",
      "default": false
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "checked_at": "2025-11-11T10:30:00Z",
  "total_updates": 23,
  "security_updates": 5,
  "updates": [
    {
      "package_name": "linux-image-generic",
      "current_version": "5.15.0.76.74",
      "available_version": "5.15.0.78.76",
      "is_security_update": true,
      "priority": "high"
    },
    {
      "package_name": "openssh-server",
      "current_version": "1:8.9p1-3ubuntu0.3",
      "available_version": "1:8.9p1-3ubuntu0.4",
      "is_security_update": true,
      "priority": "critical"
    }
  ]
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `node_unreachable`: Cannot connect to node
- `update_check_failed`: Cannot check for updates
- `timeout`: Check exceeded timeout

**Implementation Notes**:
- Execute package manager update check command
- Parse update list
- Identify security updates
- Classify priority based on metadata
- Store results

---

### 5.3 Tool: `get_package_info`

**Purpose**: Get detailed information about a specific package on a node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    },
    "package_name": {
      "type": "string",
      "description": "Name of the package"
    }
  },
  "required": ["node_id", "package_name"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "package": {
    "name": "nginx",
    "version": "1.18.0-0ubuntu1.4",
    "architecture": "amd64",
    "status": "installed",
    "description": "Small, powerful, scalable web server",
    "dependencies": ["libc6", "libssl3", "zlib1g"],
    "size_kb": 1024,
    "installed_date": "2025-10-15",
    "update_available": true,
    "available_version": "1.18.0-0ubuntu1.5"
  }
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `package_not_found`: Package not installed on node
- `node_unreachable`: Cannot connect to node

**Implementation Notes**:
- Query package details via package manager
- Parse comprehensive output
- Include dependency information
- Check for available updates

---

## 6. Health Monitoring Tools

### 6.1 Tool: `get_node_health`

**Purpose**: Get health status and summary for a node

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Unique identifier of the node"
    }
  },
  "required": ["node_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "node_id": "node_abc123",
  "hostname": "web-server-01",
  "health_status": "warning",
  "assessed_at": "2025-11-11T10:30:00Z",
  "summary": {
    "total_issues": 3,
    "critical_issues": 0,
    "high_issues": 0,
    "medium_issues": 2,
    "low_issues": 1
  },
  "key_issues": [
    {
      "id": "issue_xyz789",
      "severity": "medium",
      "title": "Disk usage approaching threshold",
      "description": "/ partition at 78% usage"
    },
    {
      "id": "issue_abc456",
      "severity": "medium",
      "title": "Security updates available",
      "description": "5 security patches pending"
    }
  ],
  "recommendations": [
    "Check disk usage and clean up unnecessary files",
    "Schedule security updates during maintenance window"
  ]
}
```

**Error Cases**:
- `node_not_found`: Node ID does not exist
- `assessment_failed`: Cannot assess health
- `node_unreachable`: Cannot connect to node

**Implementation Notes**:
- Run all health checks
- Calculate overall health status
- Summarize issues by severity
- Generate recommendations
- Store assessment results

---

### 6.2 Tool: `list_issues`

**Purpose**: List detected issues across nodes with filtering

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "node_id": {
      "type": "string",
      "description": "Filter by specific node (optional)"
    },
    "severity": {
      "type": "string",
      "enum": ["critical", "high", "medium", "low", "all"],
      "description": "Filter by severity",
      "default": "all"
    },
    "issue_type": {
      "type": "string",
      "enum": ["system_error", "resource", "security", "service", "configuration", "performance", "all"],
      "description": "Filter by issue type",
      "default": "all"
    },
    "status": {
      "type": "string",
      "enum": ["active", "resolved", "ignored", "all"],
      "description": "Filter by status",
      "default": "active"
    },
    "limit": {
      "type": "integer",
      "description": "Maximum issues to return",
      "default": 50,
      "minimum": 1,
      "maximum": 500
    }
  }
}
```

**Output Format**:
```json
{
  "success": true,
  "count": 15,
  "issues": [
    {
      "id": "issue_xyz789",
      "node_id": "node_abc123",
      "hostname": "web-server-01",
      "issue_type": "resource",
      "severity": "critical",
      "title": "Disk space critically low",
      "description": "/ partition at 92% usage (460GB used of 500GB)",
      "affected_component": "/dev/sda1",
      "detected_at": "2025-11-11T10:25:00Z",
      "status": "active"
    }
  ]
}
```

**Error Cases**:
- `database_error`: Cannot query issues
- `invalid_filter`: Invalid filter parameters

**Implementation Notes**:
- Query issues table with filters
- Join with nodes for hostname
- Order by severity then detected_at
- Include pagination

---

### 6.3 Tool: `get_issue_details`

**Purpose**: Get comprehensive details about a specific issue

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "issue_id": {
      "type": "string",
      "description": "Unique identifier of the issue"
    }
  },
  "required": ["issue_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "issue": {
    "id": "issue_xyz789",
    "node_id": "node_abc123",
    "hostname": "web-server-01",
    "issue_type": "resource",
    "severity": "critical",
    "title": "Disk space critically low",
    "description": "/ partition at 92% usage (460GB used of 500GB)",
    "affected_component": "/dev/sda1",
    "detected_at": "2025-11-11T10:25:00Z",
    "status": "active",
    "impact": "System may become unstable if disk fills completely",
    "detection_details": {
      "threshold": "90%",
      "current_value": "92%",
      "check_type": "disk_usage"
    },
    "remediation_available": true,
    "history": [
      {
        "timestamp": "2025-11-11T10:25:00Z",
        "event": "Issue detected",
        "details": "Disk usage exceeded critical threshold"
      }
    ]
  }
}
```

**Error Cases**:
- `issue_not_found`: Issue ID does not exist
- `database_error`: Cannot query database

**Implementation Notes**:
- Fetch issue from database
- Include full details and history
- Check if remediation plan exists
- Include related context

---

## 7. Issue Remediation Tools

### 7.1 Tool: `diagnose_issue`

**Purpose**: Analyze an issue and provide root cause diagnosis

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "issue_id": {
      "type": "string",
      "description": "Unique identifier of the issue"
    }
  },
  "required": ["issue_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "issue_id": "issue_xyz789",
  "diagnosis": {
    "root_cause": "Disk space exhaustion due to log accumulation",
    "contributing_factors": [
      "Log rotation not configured properly",
      "Application logs not cleaned up",
      "/var/log contains 150GB of old logs"
    ],
    "impact_analysis": {
      "current_impact": "High disk usage affecting performance",
      "potential_impact": "System failure if disk fills completely",
      "affected_services": ["apache2", "mysql"]
    },
    "diagnostic_data": {
      "largest_directories": [
        {
          "path": "/var/log",
          "size_gb": 150
        },
        {
          "path": "/var/lib/mysql",
          "size_gb": 200
        }
      ]
    }
  },
  "remediation_available": true
}
```

**Error Cases**:
- `issue_not_found`: Issue ID does not exist
- `node_unreachable`: Cannot access node for diagnosis
- `diagnosis_failed`: Unable to determine root cause

**Implementation Notes**:
- Fetch issue details
- Execute diagnostic commands on node
- Analyze collected data
- Apply remediation knowledge base rules
- Generate diagnosis report

---

### 7.2 Tool: `generate_remediation_plan`

**Purpose**: Generate step-by-step remediation plan for an issue

**Input Schema**:
```json
{
  "type": "object",
  "properties": {
    "issue_id": {
      "type": "string",
      "description": "Unique identifier of the issue"
    },
    "include_automation": {
      "type": "boolean",
      "description": "Include automated fix steps",
      "default": true
    }
  },
  "required": ["issue_id"]
}
```

**Output Format**:
```json
{
  "success": true,
  "issue_id": "issue_xyz789",
  "remediation_plan": {
    "plan_id": "plan_aaa111",
    "issue_title": "Disk space critically low",
    "remediation_type": "guided",
    "estimated_duration_minutes": 15,
    "requires_approval": true,
    "risk_level": "low",
    "steps": [
      {
        "step_number": 1,
        "action": "Identify large log files",
        "command": "du -h /var/log | sort -rh | head -20",
        "expected_outcome": "List of largest log files",
        "automated": false
      },
      {
        "step_number": 2,
        "action": "Rotate and compress old logs",
        "command": "logrotate -f /etc/logrotate.conf",
        "expected_outcome": "Logs rotated and compressed",
        "automated": true,
        "requires_confirmation": true
      },
      {
        "step_number": 3,
        "action": "Remove logs older than 30 days",
        "command": "find /var/log -type f -mtime +30 -name '*.log.*' -delete",
        "expected_outcome": "Old log files removed",
        "automated": true,
        "requires_confirmation": true
      },
      {
        "step_number": 4,
        "action": "Verify disk space freed",
        "command": "df -h /",
        "expected_outcome": "Disk usage reduced below 80%",
        "automated": false
      }
    ],
    "rollback_plan": {
      "available": false,
      "reason": "Deleted files cannot be recovered"
    },
    "validation_checks": [
      "Disk usage < 80%",
      "All services still running",
      "No new errors in system logs"
    ],
    "warnings": [
      "Ensure logs are not needed before deletion",
      "Backup important logs if uncertain"
    ]
  }
}
```

**Error Cases**:
- `issue_not_found`: Issue ID does not exist
- `no_remediation_available`: No known remediation for this issue
- `plan_generation_failed`: Unable to generate plan

**Implementation Notes**:
- Fetch issue and diagnosis
- Match against remediation knowledge base
- Generate customized plan
- Include safety checks and warnings
- Store plan for tracking

---

## 8. MCP Resources

### 8.1 Resource: `infrastructure_dashboard`

**URI**: `infra://dashboard`

**Description**: Overall infrastructure health dashboard

**MIME Type**: `application/json`

**Content**:
```json
{
  "summary": {
    "total_nodes": 42,
    "online_nodes": 40,
    "offline_nodes": 2,
    "healthy_nodes": 30,
    "nodes_with_issues": 10
  },
  "health_distribution": {
    "healthy": 30,
    "warning": 8,
    "degraded": 2,
    "critical": 0,
    "unknown": 2
  },
  "top_issues": [
    {
      "severity": "high",
      "count": 3,
      "issue_type": "security"
    }
  ],
  "resource_utilization": {
    "average_cpu": 45.2,
    "average_memory": 68.5,
    "average_disk": 72.1
  }
}
```

---

### 8.2 Resource: `node_details`

**URI**: `infra://node/{node_id}`

**Description**: Detailed information about a specific node

**MIME Type**: `application/json`

---

### 8.3 Resource: `security_report`

**URI**: `infra://security/report`

**Description**: Security vulnerability and patch status report

**MIME Type**: `application/json`

---

## 9. MCP Prompts

### 9.1 Prompt: `infrastructure_health_check`

**Name**: `infrastructure_health_check`

**Description**: Prompt for comprehensive infrastructure health assessment

**Template**:
```
Perform a comprehensive health check of the infrastructure:

1. List all nodes and their health status
2. Identify nodes with critical or high-severity issues
3. Summarize security vulnerabilities across all nodes
4. Highlight resource usage trends and capacity concerns
5. Provide prioritized recommendations for remediation

Focus on actionable insights and prioritize by business impact.
```

---

### 9.2 Prompt: `security_audit`

**Name**: `security_audit`

**Description**: Prompt for security vulnerability assessment

**Template**:
```
Conduct a security audit of the infrastructure:

1. Identify all nodes with pending security patches
2. List critical and high-severity vulnerabilities
3. Check for outdated software versions with known CVEs
4. Assess compliance with security baseline
5. Generate prioritized patching schedule

Prioritize by vulnerability severity and exposure risk.
```

---

## 10. Validation Checklist

- [ ] All 15 tools have complete specifications
- [ ] Input schemas are valid JSON Schema
- [ ] Output formats are consistent and complete
- [ ] Error cases are comprehensive
- [ ] Implementation notes are clear
- [ ] Tool names are descriptive and consistent
- [ ] Resources and prompts are useful
- [ ] All required fields are marked
- [ ] Default values are appropriate
- [ ] Validation rules are sufficient

---

**Document Status**: Ready for Human Validation  
**Required Action**: Human review and approval before proceeding to construction


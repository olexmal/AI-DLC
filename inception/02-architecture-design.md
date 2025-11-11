# Architecture Design Document
## Infrastructure Node Management MCP Server (Java Implementation)

**Version**: 2.0  
**Date**: 2025-11-11  
**Phase**: Inception (Revised)  
**Status**: Draft - Awaiting Human Validation

---

## 1. System Overview

The Infrastructure Node Management MCP Server is a standalone Java application that exposes infrastructure management capabilities through the Model Context Protocol (MCP). The system uses SSH-based connectivity to interact with Linux nodes, collecting metrics, detecting issues, and providing remediation guidance to AI models via HTTP/SSE transport.

### Key Architectural Principles
- **Java-based implementation**: JDK 11+ for modern language features
- **HTTP/SSE transport**: Streamable HTTP for MCP communication
- **Embedded web server**: Undertow for lightweight HTTP serving
- **No framework overhead**: Pure Java without Spring Framework
- **MCP-compliant**: Official MCP Java SDK implementation
- **Stateful inventory**: Persistent storage of node data and metrics

---

## 2. Technology Stack (Java-based)

### 2.1 Implementation Language

**Selected: Java 11+**

**Rationale**:
- **Requirement**: Explicitly specified by human
- Enterprise-grade robustness and type safety
- Excellent SSH library ecosystem (Apache MINA SSHD, JSch)
- Strong concurrency support (ExecutorService, CompletableFuture)
- Mature database connectivity (JDBC, JPA/Hibernate)
- Comprehensive testing frameworks (JUnit 5, Mockito)
- Wide industry adoption for infrastructure tools

**Java Version Choice**: JDK 11 or higher
- LTS support
- Modern features (var, HTTP client, improved streams)
- Compatible with MCP Java SDK

---

### 2.2 MCP Server Framework

**Selected: MCP Java SDK 0.12.1+**

**Maven Coordinates**:
```xml
<dependency>
    <groupId>io.modelcontextprotocol.sdk</groupId>
    <artifactId>mcp</artifactId>
    <version>0.12.1</version>
</dependency>
```

**Rationale**:
- Official MCP implementation for Java
- Complete MCP protocol 2025-06-18 support
- Tool/resource/prompt registration system
- Built-in JSON-RPC message handling
- Jackson integration for JSON serialization

**Transport Choice: HTTP/SSE (Server-Sent Events)**

**Implementation**: `HttpServletSseServerTransportProvider`

**Rationale**:
- **Requirement**: Explicitly specified (not stdio)
- Network-accessible (multiple clients can connect)
- Compatible with Claude Code, GitHub Copilot, Cursor
- SSE for real-time streaming responses
- HTTP POST for tool invocations
- Standard servlet API integration

---

### 2.3 Web Server

**Selected: Undertow 2.2.17+**

**Maven Coordinates**:
```xml
<dependency>
    <groupId>io.undertow</groupId>
    <artifactId>undertow-core</artifactId>
    <version>2.2.17.Final</version>
</dependency>
```

**Rationale**:
- **Requirement**: Explicitly specified (no Spring)
- Lightweight and embeddable
- High performance (non-blocking I/O)
- Servlet API 3.1+ support
- Easy programmatic configuration
- Low memory footprint

**Configuration**:
- Port: 8080 (configurable)
- Context path: `/`
- MCP endpoint: `/mcp`
- Full URL: `http://localhost:8080/mcp`

**Alternative Considered**: Jetty (heavier, more complex for embedded use)

---

### 2.4 SSH Connectivity

**Selected: Apache MINA SSHD 2.10+**

**Maven Coordinates**:
```xml
<dependency>
    <groupId>org.apache.sshd</groupId>
    <artifactId>sshd-core</artifactId>
    <version>2.10.0</version>
</dependency>
```

**Rationale**:
- Pure Java SSH implementation (no native bindings)
- Non-blocking NIO-based architecture
- Full SSH protocol support (keys, certificates, agents)
- Excellent error handling
- Active maintenance by Apache
- Better than JSch (older, less maintained)

**Connection Pattern**:
```java
SshClient client = SshClient.setUpDefaultClient();
client.start();
try (ClientSession session = client.connect(username, host, port)
        .verify(timeout)
        .getSession()) {
    session.addPublicKeyIdentity(keyPair);
    session.auth().verify(timeout);
    // Execute commands
}
```

---

### 2.5 Data Storage

**Selected: H2 Database (embedded) with PostgreSQL migration path**

**Maven Coordinates**:
```xml
<!-- H2 for embedded mode -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>2.2.224</version>
</dependency>

<!-- PostgreSQL JDBC driver (for production) -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.1</version>
</dependency>

<!-- HikariCP for connection pooling -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>5.1.0</version>
</dependency>
```

**Rationale**:
- **H2 Embedded**: Zero-config, file-based, perfect for development and small deployments
- **PostgreSQL**: Production-ready for large deployments (10K+ nodes)
- **HikariCP**: Fast, reliable connection pooling
- **JDBC**: Standard API, easy to swap databases

**Database Schema**: Same as originally designed (5 tables)
- nodes, metrics, issues, packages, remediation_history

**Migration Path**: H2 for < 1000 nodes, PostgreSQL for 1000+

---

### 2.6 Configuration Management

**Selected: YAML with SnakeYAML**

**Maven Coordinates**:
```xml
<dependency>
    <groupId>org.yaml</groupId>
    <artifactId>snakeyaml</artifactId>
    <version>2.2</version>
</dependency>
```

**Configuration File** (`config.yaml`):
```yaml
server:
  port: 8080
  endpoint: /mcp

ssh:
  timeout: 30000
  max_concurrent: 10
  retry_attempts: 3

database:
  type: h2  # or postgresql
  path: ./data/inventory.db  # for H2
  # url: jdbc:postgresql://localhost:5432/inventory  # for PostgreSQL

monitoring:
  collection_interval_seconds: 300
  metrics_retention_days: 30

thresholds:
  cpu_critical: 90
  cpu_warning: 75
  memory_critical: 90
  memory_warning: 85
  disk_critical: 90
  disk_warning: 80
```

**Environment Variables**: Override for sensitive data
- `SSH_KEY_PATH`
- `DB_PASSWORD`

---

### 2.7 Testing Frameworks

**Selected: JUnit 5 + Mockito + AssertJ**

**Maven Coordinates**:
```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.1</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.8.0</version>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <version>3.25.1</version>
    <scope>test</scope>
</dependency>
```

**Test Strategy**:
- Unit tests: Mock SSH and database layers
- Integration tests: Embedded H2 database, mock SSH
- MCP protocol tests: Test tool invocations and responses

---

### 2.8 Additional Dependencies

```xml
<!-- Logging -->
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>2.0.13</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.4.14</version>
</dependency>

<!-- Jackson (via MCP SDK) -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.16.1</version>
</dependency>

<!-- Apache Commons (utilities) -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.14.0</version>
</dependency>
```

---

## 3. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│              AI Model / MCP Client (HTTP)                    │
│       (Claude Code, GitHub Copilot, Cursor IDE)              │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         │ HTTP/SSE (Port 8080)
                         │ MCP Protocol (JSON-RPC)
                         ▼
┌──────────────────────────────────────────────────────────────┐
│          Infrastructure Node Management MCP Server           │
│                    (Java Application)                        │
├──────────────────────────────────────────────────────────────┤
│  ┌────────────────────────────────────────────────────────┐ │
│  │         HTTP/SSE Transport Layer (Undertow)            │ │
│  │  - HttpServletSseServerTransportProvider               │ │
│  │  - Servlet handling (/mcp endpoint)                    │ │
│  │  - SSE streaming for responses                         │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│  ┌────────────────────────────────────────────────────────┐ │
│  │          MCP Protocol Handler Layer                    │ │
│  │  - McpSyncServer instance                              │ │
│  │  - Tool registration and dispatch                      │ │
│  │  - Request validation (JSON Schema)                    │ │
│  │  - Response formatting (CallToolResult)                │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│  ┌────────────────────────────────────────────────────────┐ │
│  │         Business Logic Layer (Java Services)           │ │
│  ├────────────────────────────────────────────────────────┤ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │ │
│  │  │  Discovery   │  │   Metrics    │  │   Package   │ │ │
│  │  │   Service    │  │   Collector  │  │   Service   │ │ │
│  │  └──────────────┘  └──────────────┘  └─────────────┘ │ │
│  │  ┌──────────────┐  ┌──────────────┐                  │ │
│  │  │    Health    │  │ Remediation  │                  │ │
│  │  │   Monitor    │  │    Engine    │                  │ │
│  │  └──────────────┘  └──────────────┘                  │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│  ┌────────────────────────────────────────────────────────┐ │
│  │        Data Access Layer (Repository Pattern)          │ │
│  │  - NodeRepository (JDBC)                               │ │
│  │  - MetricsRepository (JDBC)                            │ │
│  │  - IssueRepository (JDBC)                              │ │
│  │  - PackageRepository (JDBC)                            │ │
│  └────────────────────────────────────────────────────────┘ │
│                          │                                   │
│  ┌────────────────────────────────────────────────────────┐ │
│  │       Infrastructure Layer (Low-level Services)        │ │
│  │  - SSH Connection Pool (MINA SSHD)                     │ │
│  │  - Database (H2/PostgreSQL + HikariCP)                 │ │
│  │  - Configuration Manager (SnakeYAML)                   │ │
│  │  - Logger (SLF4J + Logback)                            │ │
│  └────────────────────────────────────────────────────────┘ │
└───────────────────────┬──────────────────────────────────────┘
                        │
                        │ SSH Protocol (Port 22)
                        │ Apache MINA SSHD
                        ▼
          ┌──────────────────────────────────────────┐
          │        Managed Linux Nodes               │
          │  ┌────────┐  ┌────────┐  ┌────────┐     │
          │  │ Node 1 │  │ Node 2 │  │ Node N │     │
          │  │Ubuntu  │  │ RHEL   │  │Debian  │     │
          │  └────────┘  └────────┘  └────────┘     │
          └──────────────────────────────────────────┘
```

---

## 4. Component Design (Java Implementation)

### 4.1 Main Application Entry Point

```java
public class InfrastructureMcpServer {
    
    public static void main(String[] args) throws Exception {
        // 1. Load configuration
        Config config = ConfigLoader.load("config.yaml");
        
        // 2. Initialize infrastructure layer
        DatabaseService dbService = new DatabaseService(config.getDatabase());
        SshConnectionPool sshPool = new SshConnectionPool(config.getSsh());
        
        // 3. Initialize repositories
        NodeRepository nodeRepo = new NodeRepository(dbService);
        MetricsRepository metricsRepo = new MetricsRepository(dbService);
        IssueRepository issueRepo = new IssueRepository(dbService);
        PackageRepository packageRepo = new PackageRepository(dbService);
        
        // 4. Initialize business services
        DiscoveryService discoveryService = new DiscoveryService(nodeRepo, sshPool);
        MetricsCollector metricsCollector = new MetricsCollector(metricsRepo, sshPool);
        PackageService packageService = new PackageService(packageRepo, sshPool);
        HealthMonitor healthMonitor = new HealthMonitor(issueRepo, metricsRepo);
        RemediationEngine remediationEngine = new RemediationEngine(issueRepo);
        
        // 5. Create MCP tools
        List<McpServerFeatures.SyncToolSpecification> tools = ToolFactory.createAll(
            discoveryService, metricsCollector, packageService,
            healthMonitor, remediationEngine
        );
        
        // 6. Create MCP server
        ObjectMapper objectMapper = McpJackson2.createObjectMapper();
        HttpServletSseServerTransportProvider transportProvider = 
            new HttpServletSseServerTransportProvider(objectMapper, "/mcp");
        
        McpSyncServer mcpServer = McpServer.sync(transportProvider)
            .serverInfo("InfrastructureNodeMCP", "1.0.0")
            .capabilities(ServerCapabilities.builder()
                .tools(true)
                .logging(true)
                .build())
            .tools(tools.toArray(new McpServerFeatures.SyncToolSpecification[0]))
            .immediateExecution(true)
            .build();
        
        // 7. Start Undertow HTTP server
        Undertow server = UndertowServerFactory.create(
            transportProvider, config.getServer().getPort()
        );
        server.start();
        
        logger.info("🚀 MCP Server running on http://localhost:{}/mcp", 
                    config.getServer().getPort());
        
        // 8. Start background tasks
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
        scheduler.scheduleAtFixedRate(
            metricsCollector::collectAllNodes,
            0, config.getMonitoring().getCollectionIntervalSeconds(), 
            TimeUnit.SECONDS
        );
        
        // 9. Graceful shutdown hook
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            logger.info("Shutting down...");
            scheduler.shutdown();
            server.stop();
            sshPool.close();
            dbService.close();
        }));
        
        Thread.currentThread().join();
    }
}
```

---

### 4.2 MCP Tool Implementation Pattern

Each MCP tool follows this pattern:

```java
public class ToolFactory {
    
    public static McpServerFeatures.SyncToolSpecification createDiscoverNodeTool(
            DiscoveryService discoveryService) {
        
        return new McpServerFeatures.SyncToolSpecification(
            // Tool schema
            new McpSchema.Tool(
                "discover_node",
                "Discover and register a new node in the inventory",
                """
                {
                  "type": "object",
                  "properties": {
                    "host": {"type": "string", "description": "IP or hostname"},
                    "port": {"type": "integer", "default": 22},
                    "username": {"type": "string"},
                    "ssh_key_path": {"type": "string"}
                  },
                  "required": ["host", "username"]
                }
                """
            ),
            // Tool handler
            (exchange, arguments) -> {
                try {
                    @SuppressWarnings("unchecked")
                    Map<String, Object> args = (Map<String, Object>) arguments;
                    
                    String host = (String) args.get("host");
                    Integer port = (Integer) args.getOrDefault("port", 22);
                    String username = (String) args.get("username");
                    String sshKeyPath = (String) args.get("ssh_key_path");
                    
                    // Execute business logic
                    Node node = discoveryService.discoverNode(
                        host, port, username, sshKeyPath
                    );
                    
                    // Serialize result
                    String resultJson = objectMapper.writeValueAsString(
                        Map.of("success", true, "node", node)
                    );
                    
                    return new McpSchema.CallToolResult(
                        List.of(new McpSchema.TextContent(resultJson)),
                        false // not an error
                    );
                    
                } catch (Exception e) {
                    logger.error("Tool execution failed", e);
                    return new McpSchema.CallToolResult(
                        List.of(new McpSchema.TextContent(
                            "Error: " + e.getMessage()
                        )),
                        true // is an error
                    );
                }
            }
        );
    }
}
```

---

### 4.3 Business Logic Layer

#### Discovery Service

```java
public class DiscoveryService {
    private final NodeRepository nodeRepository;
    private final SshConnectionPool sshPool;
    
    public Node discoverNode(String host, int port, String username, String keyPath) 
            throws IOException {
        // 1. Test SSH connectivity
        try (SshSession session = sshPool.connect(host, port, username, keyPath)) {
            
            // 2. Collect system information
            String hostname = session.execute("hostname").trim();
            String osInfo = session.execute("cat /etc/os-release");
            String cpuInfo = session.execute("nproc");
            String memInfo = session.execute("free -m | grep Mem | awk '{print $2}'");
            String diskInfo = session.execute("df -BG / | tail -1 | awk '{print $2}'");
            
            // 3. Parse and create node entity
            Node node = Node.builder()
                .id(UUID.randomUUID().toString())
                .hostname(hostname)
                .ipAddress(host)
                .osDistribution(parseOsDistribution(osInfo))
                .osVersion(parseOsVersion(osInfo))
                .cpuCount(Integer.parseInt(cpuInfo.trim()))
                .totalMemoryMb(Integer.parseInt(memInfo.trim()))
                .totalDiskGb(parseDiskSize(diskInfo))
                .status(NodeStatus.ONLINE)
                .healthStatus(HealthStatus.UNKNOWN)
                .lastSeen(Instant.now())
                .createdAt(Instant.now())
                .build();
            
            // 4. Store in database
            nodeRepository.save(node);
            
            logger.info("Discovered node: {} ({})", hostname, host);
            return node;
        }
    }
}
```

#### Metrics Collector

```java
public class MetricsCollector {
    private final MetricsRepository metricsRepository;
    private final SshConnectionPool sshPool;
    private final ExecutorService executor = Executors.newFixedThreadPool(10);
    
    public SystemMetrics collectMetrics(Node node) throws IOException {
        try (SshSession session = sshPool.getConnection(node.getId())) {
            
            // Collect metrics in parallel
            CompletableFuture<CpuMetrics> cpuFuture = CompletableFuture.supplyAsync(
                () -> collectCpuMetrics(session), executor
            );
            CompletableFuture<MemoryMetrics> memoryFuture = CompletableFuture.supplyAsync(
                () -> collectMemoryMetrics(session), executor
            );
            CompletableFuture<DiskMetrics> diskFuture = CompletableFuture.supplyAsync(
                () -> collectDiskMetrics(session), executor
            );
            
            // Wait for all metrics
            CompletableFuture.allOf(cpuFuture, memoryFuture, diskFuture).join();
            
            SystemMetrics metrics = SystemMetrics.builder()
                .nodeId(node.getId())
                .timestamp(Instant.now())
                .cpu(cpuFuture.get())
                .memory(memoryFuture.get())
                .disk(diskFuture.get())
                .build();
            
            // Store in database
            metricsRepository.save(metrics);
            
            return metrics;
        }
    }
    
    private CpuMetrics collectCpuMetrics(SshSession session) {
        String topOutput = session.execute("top -bn1 | grep 'Cpu(s)'");
        double usagePercent = parseTopCpuUsage(topOutput);
        
        String loadAvg = session.execute("cat /proc/loadavg");
        String[] loads = loadAvg.split("\\s+");
        
        return new CpuMetrics(
            usagePercent,
            Double.parseDouble(loads[0]), // 1min
            Double.parseDouble(loads[1]), // 5min
            Double.parseDouble(loads[2])  // 15min
        );
    }
}
```

---

### 4.4 Data Access Layer (Repository Pattern)

```java
public class NodeRepository {
    private final DataSource dataSource;
    
    public void save(Node node) {
        String sql = """
            INSERT INTO nodes (id, hostname, ip_address, os_distribution, os_version,
                              cpu_count, total_memory_mb, total_disk_gb, status,
                              health_status, last_seen, created_at)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            ON CONFLICT (id) DO UPDATE SET
                last_seen = EXCLUDED.last_seen,
                status = EXCLUDED.status,
                health_status = EXCLUDED.health_status
            """;
        
        try (Connection conn = dataSource.getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            
            stmt.setString(1, node.getId());
            stmt.setString(2, node.getHostname());
            stmt.setString(3, node.getIpAddress());
            stmt.setString(4, node.getOsDistribution());
            stmt.setString(5, node.getOsVersion());
            stmt.setInt(6, node.getCpuCount());
            stmt.setInt(7, node.getTotalMemoryMb());
            stmt.setInt(8, node.getTotalDiskGb());
            stmt.setString(9, node.getStatus().name());
            stmt.setString(10, node.getHealthStatus().name());
            stmt.setTimestamp(11, Timestamp.from(node.getLastSeen()));
            stmt.setTimestamp(12, Timestamp.from(node.getCreatedAt()));
            
            stmt.executeUpdate();
        } catch (SQLException e) {
            throw new RepositoryException("Failed to save node", e);
        }
    }
    
    public Optional<Node> findById(String nodeId) {
        String sql = "SELECT * FROM nodes WHERE id = ?";
        
        try (Connection conn = dataSource.getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            
            stmt.setString(1, nodeId);
            ResultSet rs = stmt.executeQuery();
            
            if (rs.next()) {
                return Optional.of(mapResultSetToNode(rs));
            }
            return Optional.empty();
            
        } catch (SQLException e) {
            throw new RepositoryException("Failed to find node", e);
        }
    }
    
    public List<Node> findAll(NodeFilter filter) {
        // Implementation with dynamic SQL based on filter
    }
}
```

---

### 4.5 SSH Connection Pool

```java
public class SshConnectionPool {
    private final SshClient client;
    private final Map<String, ClientSession> sessionCache;
    private final int maxConnections;
    private final Duration timeout;
    
    public SshConnectionPool(SshConfig config) {
        this.client = SshClient.setUpDefaultClient();
        this.client.start();
        this.sessionCache = new ConcurrentHashMap<>();
        this.maxConnections = config.getMaxConcurrent();
        this.timeout = Duration.ofSeconds(config.getTimeout());
    }
    
    public SshSession connect(String host, int port, String username, String keyPath) 
            throws IOException {
        
        KeyPair keyPair = loadKeyPair(keyPath);
        
        ClientSession session = client.connect(username, host, port)
            .verify(timeout)
            .getSession();
        
        session.addPublicKeyIdentity(keyPair);
        session.auth().verify(timeout);
        
        return new SshSession(session);
    }
    
    public void close() {
        sessionCache.values().forEach(session -> {
            try {
                session.close();
            } catch (IOException e) {
                logger.warn("Failed to close session", e);
            }
        });
        client.stop();
    }
}

public class SshSession implements AutoCloseable {
    private final ClientSession session;
    
    public String execute(String command) {
        try (ByteArrayOutputStream out = new ByteArrayOutputStream();
             ByteArrayOutputStream err = new ByteArrayOutputStream();
             ClientChannel channel = session.createExecChannel(command)) {
            
            channel.setOut(out);
            channel.setErr(err);
            channel.open().verify(Duration.ofSeconds(30));
            channel.waitFor(EnumSet.of(ClientChannelEvent.CLOSED), Duration.ofSeconds(30));
            
            if (channel.getExitStatus() != 0) {
                throw new SshCommandException("Command failed: " + err.toString());
            }
            
            return out.toString();
        } catch (IOException e) {
            throw new SshException("Failed to execute command", e);
        }
    }
    
    @Override
    public void close() throws IOException {
        session.close();
    }
}
```

---

## 5. Database Schema

Same schema as before (unchanged from requirements):

```sql
-- See original architecture document for complete schema
-- 5 tables: nodes, metrics, issues, packages, remediation_history
```

**Driver**: H2 or PostgreSQL JDBC

**Connection Pool**: HikariCP with configuration:
```properties
maximumPoolSize=20
minimumIdle=5
connectionTimeout=30000
idleTimeout=600000
maxLifetime=1800000
```

---

## 6. MCP Server Configuration

### 6.1 Server Initialization

```java
McpSyncServer mcpServer = McpServer.sync(transportProvider)
    .serverInfo("InfrastructureNodeMCP", "1.0.0")
    .capabilities(ServerCapabilities.builder()
        .tools(true)      // Enable tools
        .resources(true)  // Enable resources (optional)
        .prompts(true)    // Enable prompts (optional)
        .logging(true)    // Enable logging
        .build())
    .tools(/* all 15 tools */)
    .immediateExecution(true)  // Preserve thread-locals
    .build();
```

### 6.2 Undertow HTTP Server

```java
public class UndertowServerFactory {
    
    public static Undertow create(
            HttpServletSseServerTransportProvider transportProvider,
            int port) throws ServletException {
        
        Servlet mcpServlet = transportProvider.createHttpServlet();
        
        DeploymentInfo servletBuilder = Servlets.deployment()
            .setClassLoader(UndertowServerFactory.class.getClassLoader())
            .setContextPath("/")
            .setDeploymentName("infrastructure-mcp.war")
            .addServlets(
                Servlets.servlet("mcpServlet", HttpServlet.class,
                    new ImmediateInstanceFactory<>(mcpServlet))
                    .addMapping("/mcp")
            );
        
        ServletContainer container = Servlets.defaultContainer();
        DeploymentManager manager = container.addDeployment(servletBuilder);
        manager.deploy();
        
        HttpHandler servletHandler = manager.start();
        PathHandler pathHandler = new PathHandler()
            .addPrefixPath("/", servletHandler);
        
        return Undertow.builder()
            .addHttpListener(port, "0.0.0.0")  // Bind to all interfaces
            .setHandler(pathHandler)
            .setIoThreads(4)
            .setWorkerThreads(64)
            .build();
    }
}
```

---

## 7. Tool Design (15 MCP Tools)

Same 15 tools as originally specified, but implemented using Java pattern:

### Tool Categories
1. **Node Discovery & Management** (4 tools)
2. **System Metrics** (3 tools)
3. **Package Management** (3 tools)
4. **Health Monitoring** (3 tools)
5. **Issue Remediation** (2 tools)

**Implementation Pattern** (for each tool):
```java
McpServerFeatures.SyncToolSpecification toolSpec = 
    new McpServerFeatures.SyncToolSpecification(
        new McpSchema.Tool(name, description, schemaJson),
        (exchange, arguments) -> {
            // Business logic here
            return new McpSchema.CallToolResult(
                List.of(new McpSchema.TextContent(resultJson)),
                isError
            );
        }
    );
```

---

## 8. Error Handling Strategy

### 8.1 Java Exception Hierarchy

```java
public class McpServerException extends RuntimeException { }

public class SshException extends McpServerException { }
public class SshConnectionException extends SshException { }
public class SshCommandException extends SshException { }

public class RepositoryException extends McpServerException { }

public class ToolExecutionException extends McpServerException { }
```

### 8.2 Tool Error Handling

```java
try {
    // Tool logic
    return successResult(data);
} catch (SshConnectionException e) {
    logger.error("SSH connection failed", e);
    return errorResult("node_unreachable", e.getMessage());
} catch (SshCommandException e) {
    logger.error("Command execution failed", e);
    return errorResult("command_failed", e.getMessage());
} catch (RepositoryException e) {
    logger.error("Database error", e);
    return errorResult("database_error", "Internal error occurred");
} catch (Exception e) {
    logger.error("Unexpected error", e);
    return errorResult("internal_error", "An unexpected error occurred");
}
```

---

## 9. Security Considerations

**SSH Security**:
- Key-based authentication (RSA 2048+, Ed25519)
- No password storage
- SSH agent support via MINA SSHD
- Known hosts verification (optional)
- Connection timeouts

**HTTP Security**:
- CORS configuration (if needed)
- Request size limits
- Rate limiting (if needed for production)
- HTTPS support (via reverse proxy)

**Input Validation**:
- JSON Schema validation (built into MCP SDK)
- Parameter sanitization before SSH commands
- SQL injection prevention (PreparedStatement)

---

## 10. Performance Optimization

**Concurrency**:
- ExecutorService for parallel SSH operations
- CompletableFuture for async metrics collection
- HikariCP for database connection pooling
- Undertow's non-blocking I/O

**Caching**:
- Node metadata cache (Caffeine library)
- Metrics cache (last collected values)
- SSH session reuse (connection pool)

**Database**:
- Indexed columns (node_id, timestamp)
- Batch inserts for metrics
- Prepared statement caching

---

## 11. Testing Strategy

**Unit Tests** (JUnit 5):
```java
@Test
void testDiscoverNode() {
    // Given
    Node node = new Node(...);
    when(sshPool.connect(...)).thenReturn(mockSession);
    when(mockSession.execute("hostname")).thenReturn("web-01");
    
    // When
    Node result = discoveryService.discoverNode("192.168.1.1", 22, "user", "key");
    
    // Then
    assertThat(result.getHostname()).isEqualTo("web-01");
    verify(nodeRepository).save(any(Node.class));
}
```

**Integration Tests**:
```java
@Test
void testMetricsCollectionEndToEnd() {
    // Test with embedded H2 and mock SSH
}
```

**MCP Protocol Tests**:
```java
@Test
void testToolInvocation() {
    // Test tool execution via MCP protocol
}
```

---

## 12. Deployment Model

### 12.1 Build Configuration (Maven)

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <transformers>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                <mainClass>com.example.infra.InfrastructureMcpServer</mainClass>
                            </transformer>
                        </transformers>
                        <finalName>infrastructure-mcp-server</finalName>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 12.2 Package Structure

```
src/main/java/com/example/infra/
├── InfrastructureMcpServer.java (main)
├── config/
│   ├── Config.java
│   └── ConfigLoader.java
├── mcp/
│   ├── ToolFactory.java
│   └── UndertowServerFactory.java
├── service/
│   ├── DiscoveryService.java
│   ├── MetricsCollector.java
│   ├── PackageService.java
│   ├── HealthMonitor.java
│   └── RemediationEngine.java
├── repository/
│   ├── NodeRepository.java
│   ├── MetricsRepository.java
│   ├── IssueRepository.java
│   └── PackageRepository.java
├── infrastructure/
│   ├── SshConnectionPool.java
│   ├── DatabaseService.java
│   └── SshSession.java
└── model/
    ├── Node.java
    ├── SystemMetrics.java
    ├── Issue.java
    └── ...
```

### 12.3 Deployment

**Build**:
```bash
mvn clean package
```

**Run**:
```bash
java -jar target/infrastructure-mcp-server.jar
```

**With custom config**:
```bash
java -Dconfig.path=/etc/infra-mcp/config.yaml \
     -jar infrastructure-mcp-server.jar
```

**Docker** (optional):
```dockerfile
FROM openjdk:17-slim
COPY target/infrastructure-mcp-server.jar /app/server.jar
COPY config.yaml /app/config.yaml
EXPOSE 8080
CMD ["java", "-jar", "/app/server.jar"]
```

---

## 13. Migration and Scalability

**Initial Scale**: 100-1000 nodes with H2

**Migration Path**:
- H2 embedded → PostgreSQL standalone
- Single instance → Multiple instances (load balanced)
- File-based config → Database-driven config
- In-memory cache → Redis cache
- Synchronous tools → Asynchronous tools (with CompletableFuture)

---

## 14. Open Questions for Human Decision

**Q1**: JDK version preference? (Recommended: JDK 11 LTS or JDK 17 LTS)

**Q2**: Database preference? (H2 embedded or PostgreSQL from start?)

**Q3**: Metrics retention period? (Recommended: 30 days)

**Q4**: Health check thresholds? (Approve defaults or customize?)

**Q5**: Collection interval? (Recommended: 5 minutes = 300 seconds)

**Q6**: SSH concurrency limit? (Recommended: 10 concurrent connections)

**Q7**: Additional security requirements? (HTTPS, authentication, etc.)

**Q8**: Deployment environment? (Standalone JAR, Docker, Kubernetes?)

**Q9**: Logging level? (INFO, DEBUG?)

**Q10**: Build all 15 tools or MVP subset first?

---

## 15. Validation Checklist

- [ ] Java technology stack appropriate
- [ ] MCP Java SDK correctly used
- [ ] HTTP/SSE transport properly configured
- [ ] Undertow setup is sound
- [ ] SSH connectivity approach viable
- [ ] Database design sufficient
- [ ] Component architecture clear
- [ ] Security measures adequate
- [ ] Testing strategy complete
- [ ] Deployment model feasible

---

**Document Status**: Ready for Human Validation (Java-based revision)  
**Required Action**: Review, answer questions, approve or request changes

**Technology Stack Summary**:
- ✅ Java 11+ (as required)
- ✅ MCP Java SDK 0.12.1+ (as required)
- ✅ HTTP/SSE transport (as required)
- ✅ Undertow web server (as required)
- ✅ No Spring Framework (as required)
- ✅ Apache MINA SSHD for SSH
- ✅ H2/PostgreSQL for database
- ✅ Maven build system

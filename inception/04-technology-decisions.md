# Technology Decisions Log
## Infrastructure Node Management MCP Server (Java Implementation)

**Version**: 2.0  
**Date**: 2025-11-11  
**Phase**: Inception (Revised)  
**Status**: Draft - Awaiting Human Approval

---

## Decision Log

| # | Decision | Options Considered | Rationale | Trade-offs | Status | Decided By |
|---|----------|-------------------|-----------|------------|--------|------------|
| **TD-1** | **Implementation Language: Java 11+** | Java, Python, TypeScript, Go | **REQUIRED by human**<br>- Enterprise-grade robustness<br>- Strong type safety<br>- Excellent ecosystem<br>- Great for infrastructure | **Pros**: Type-safe, mature, performant<br>**Cons**: More verbose than Python | **APPROVED** | Human Required |
| **TD-2** | **MCP SDK: Java SDK 0.12.1+** | Official Java SDK, Custom implementation | **REQUIRED by human**<br>- Official implementation<br>- Complete protocol support<br>- Active maintenance | **Pros**: Standards-compliant<br>**Cons**: Java ecosystem less mature than Python for MCP | **APPROVED** | Human Required |
| **TD-3** | **MCP Transport: HTTP/SSE** | HTTP/SSE, stdio | **REQUIRED by human**<br>- Network-accessible<br>- Multi-client support<br>- Industry standard | **Pros**: Network-based, scalable<br>**Cons**: More complex than stdio | **APPROVED** | Human Required |
| **TD-4** | **Web Server: Undertow 2.2.17+** | Undertow, Jetty, Tomcat | **REQUIRED by human** (no Spring)<br>- Lightweight<br>- Embeddable<br>- High performance | **Pros**: Fast, low overhead<br>**Cons**: Less feature-rich than Jetty | **APPROVED** | Human Required |
| **TD-5** | **SSH Library: Apache MINA SSHD 2.10+** | MINA SSHD, JSch, Ganymede | - Pure Java<br>- Non-blocking NIO<br>- Active Apache project<br>- Modern API | **Pros**: Async, well-maintained<br>**Cons**: More complex than JSch | **Pending** | AI Proposed |
| **TD-6** | **Database: H2 (embedded)** | H2, PostgreSQL, SQLite | - Zero-config for Java<br>- JDBC standard<br>- Good for < 10K nodes<br>- Easy migration path | **Pros**: Simple, fast enough<br>**Cons**: Not for massive scale | **Pending** | AI Proposed |
| **TD-7** | **Connection Pool: HikariCP** | HikariCP, C3P0, DBCP2 | - Fastest pool<br>- Industry standard<br>- Excellent reliability | **Pros**: Best performance<br>**Cons**: None significant | **Pending** | AI Proposed |
| **TD-8** | **Configuration: YAML (SnakeYAML)** | YAML, Properties, JSON, TOML | - Human-readable<br>- Comments support<br>- Java ecosystem standard | **Pros**: Readable, flexible<br>**Cons**: Parsing can be strict | **Pending** | AI Proposed |
| **TD-9** | **Testing: JUnit 5 + Mockito** | JUnit 5, TestNG, Mockito, EasyMock | - Industry standard<br>- Excellent annotation support<br>- Great ecosystem | **Pros**: Mature, well-documented<br>**Cons**: None significant | **Pending** | AI Proposed |
| **TD-10** | **Logging: SLF4J + Logback** | SLF4J/Logback, Log4j2, JUL | - De facto standard<br>- Flexible configuration<br>- Great performance | **Pros**: Universal, configurable<br>**Cons**: Log4j alternatives exist | **Pending** | AI Proposed |
| **TD-11** | **JSON: Jackson (from MCP SDK)** | Jackson, Gson, JSON-B | - Bundled with MCP SDK<br>- Industry standard<br>- High performance | **Pros**: Fast, feature-rich<br>**Cons**: API complexity | **APPROVED** | Bundled with SDK |
| **TD-12** | **Build Tool: Maven** | Maven, Gradle | **IMPLIED by requirements**<br>- Standard for Java<br>- BOM support<br>- Ubiquitous | **Pros**: Standard, reliable<br>**Cons**: XML verbose, slow | **APPROVED** | Human Requirements |
| **TD-13** | **JDK Version: JDK 11 or 17** | JDK 11 LTS, JDK 17 LTS, JDK 21 LTS | - LTS support<br>- Modern features<br>- MCP SDK compatible | **Pros**: Long-term support<br>**Cons**: JDK 21 has newer features | **Pending** | AI Proposed / Human to Confirm |
| **TD-14** | **Concurrency: ExecutorService + CompletableFuture** | Executors, Virtual Threads, Reactive | - Java standard library<br>- Proven patterns<br>- Good enough | **Pros**: Built-in, well-understood<br>**Cons**: Virtual threads better (JDK 21+) | **Pending** | AI Proposed |
| **TD-15** | **Metrics Collection Interval: 5 minutes** | 1min, 5min, 10min | - Balance freshness vs load<br>- Meets < 5 min requirement<br>- Standard practice | **Pros**: Fresh enough, low overhead<br>**Cons**: Not real-time | **Pending** | AI Proposed / Human to Confirm |
| **TD-16** | **Metrics Retention: 30 days** | 7d, 30d, 90d, 1y | - Balance storage vs history<br>- Sufficient for trending<br>- Reasonable DB size | **Pros**: Good compromise<br>**Cons**: May need longer | **Pending** | AI Proposed / Human to Confirm |
| **TD-17** | **Concurrent SSH Connections: 10** | 5, 10, 20, 50 | - Balance speed vs load<br>- Prevent SSH server limits<br>- Configurable | **Pros**: Fast enough, safe<br>**Cons**: May be slow for 100s of nodes | **Pending** | AI Proposed / Human to Confirm |
| **TD-18** | **SSH Timeout: 30 seconds** | 10s, 30s, 60s | - Allow for slow connections<br>- Prevent hangs<br>- Can retry | **Pros**: Balanced<br>**Cons**: May timeout on slow nodes | **Pending** | AI Proposed |
| **TD-19** | **Retry Strategy: 3 attempts, exponential backoff** | No retry, Fixed, Exponential | - Handle transient failures<br>- Prevents storm<br>- Industry practice | **Pros**: Resilient<br>**Cons**: Slower on persistent failures | **Pending** | AI Proposed |
| **TD-20** | **Health Thresholds** | Various values | CPU Critical: 90%, Warning: 75%<br>Memory Critical: 90%, Warning: 85%<br>Disk Critical: 90%, Warning: 80% | **Pros**: Industry-standard<br>**Cons**: May need tuning | **Pending** | AI Proposed / Human to Confirm |

---

## Open Questions Requiring Human Decision

### Q1: JDK Version
**Question**: Which JDK version should be used?

**Options**:
- ✅ **JDK 11 LTS** (Long-term support until 2026)
  - Stable, mature
  - All needed features available
  - Wider compatibility
- **JDK 17 LTS** (Long-term support until 2029)
  - More modern features
  - Better performance
  - Records, pattern matching, sealed classes
- **JDK 21 LTS** (Latest LTS, support until 2031)
  - Virtual threads (excellent for I/O-bound apps)
  - Latest features
  - Overkill for current needs?

**Recommendation**: JDK 17 LTS (best balance of features and LTS support)

**Your Decision**: _____________________

---

### Q2: Database Choice
**Question**: Use H2 embedded or PostgreSQL from start?

**Options**:
- ✅ **H2 Embedded** (AI recommendation)
  - Zero configuration
  - File-based (./data/inventory.db)
  - Perfect for < 10,000 nodes
  - Easy migration to PostgreSQL later
  - **Connection URL**: `jdbc:h2:./data/inventory`
  
- **PostgreSQL from start**
  - More scalable
  - Better for production
  - Requires separate server
  - More complex setup
  - **Connection URL**: `jdbc:postgresql://localhost:5432/inventory`

**Impact**: Deployment complexity, operational overhead

**Your Decision**: _____________________

---

### Q3: Metrics Retention Period
**Question**: How long should historical metrics be retained?

**Options**:
- 7 days (minimal history)
- ✅ **30 days** (AI recommendation)
- 90 days (longer history)
- 1 year (maximum history)
- Custom: _____ days

**Impact**: Database size (H2 file size or PostgreSQL storage)

**Example**: 1000 nodes × 288 samples/day × 30 days = ~8.6M records (~500MB in H2)

**Your Decision**: _____________________

---

### Q4: Health Check Thresholds
**Question**: Approve proposed thresholds or customize?

**Proposed**:
```yaml
thresholds:
  cpu_critical: 90
  cpu_warning: 75
  memory_critical: 90
  memory_warning: 85
  disk_critical: 90
  disk_warning: 80
```

**Options**:
- ✅ Approve as proposed
- Customize (specify values):
  - CPU: Critical _____%, Warning _____%
  - Memory: Critical _____%, Warning _____%
  - Disk: Critical _____%, Warning _____%

**Your Decision**: _____________________

---

### Q5: Metrics Collection Interval
**Question**: How often should metrics be collected from nodes?

**Options**:
- 1 minute (most frequent, higher load)
- ✅ **5 minutes** (AI recommendation - balanced)
  - 288 data points per day per node
  - Meets "< 5 minute freshness" requirement
  - Reasonable SSH overhead
- 10 minutes (less frequent)
- Custom: _____ seconds

**Impact**: 
- Data freshness
- Network traffic (SSH connections)
- CPU load on nodes
- Database size

**Your Decision**: _____________________

---

### Q6: Concurrent SSH Connections
**Question**: Maximum concurrent SSH connections to nodes?

**Options**:
- 5 (very conservative)
- ✅ **10** (AI recommendation)
  - Reasonable for most SSH servers
  - Fast enough for metrics collection
  - ExecutorService with fixed thread pool
- 20 (faster, more aggressive)
- 50 (maximum speed)
- Custom: _____ connections

**Impact**: Collection speed, SSH server load, network bandwidth

**Example**: 1000 nodes at 10 concurrent = ~100 seconds to collect all

**Your Decision**: _____________________

---

### Q7: SSH Authentication
**Question**: SSH authentication requirements?

**Requirements from initial intent**: Key-based authentication

**Implementation Plan**:
- ✅ SSH keys (RSA 2048+, Ed25519)
- ✅ SSH agent support
- ✅ Per-node key configuration
- ❌ No password storage

**Additional Options**:
- SSH certificate support?
- Integration with external key management (HashiCorp Vault, AWS Secrets Manager)?
- Known hosts verification?

**Your Requirements**: _____________________

**Your Decision**: _____________________

---

### Q8: Deployment Environment
**Question**: Target deployment environment(s)?

**Options**:
- ✅ **Standalone JAR** (java -jar server.jar)
  - Simplest deployment
  - Single file
  - Portable
  
- **Docker Container**
  - Containerized deployment
  - Easier orchestration
  - Requires Docker runtime
  
- **Kubernetes**
  - Cloud-native deployment
  - Auto-scaling
  - More complex
  
- **Multiple** (support all)

**Your Decision**: _____________________

---

### Q9: Server Port and Binding
**Question**: Server port and network binding configuration?

**Proposed**:
```yaml
server:
  port: 8080
  bind_address: "0.0.0.0"  # All interfaces
  endpoint: "/mcp"
```

**Considerations**:
- Port 8080 (standard for HTTP services)
- Bind to 0.0.0.0 (accessible from network)
- Or bind to 127.0.0.1 (localhost only, more secure)

**Options**:
- ✅ Port 8080, bind to 0.0.0.0 (network-accessible)
- Port 8080, bind to 127.0.0.1 (localhost only)
- Custom port: _____, bind to: _____

**Your Decision**: _____________________

---

### Q10: Initial Scope
**Question**: Build all 15 tools or MVP subset first?

**Full Feature Set** (15 tools):
- Node Discovery & Management (4 tools)
- System Metrics (3 tools)
- Package Management (3 tools)
- Health Monitoring (3 tools)
- Issue Remediation (2 tools)

**MVP Subset Option** (8 tools for rapid delivery):
- discover_node
- list_nodes
- get_node_details
- get_node_metrics
- get_node_health
- list_issues
- diagnose_issue
- generate_remediation_plan

**Options**:
- ✅ **All 15 tools** (full feature set as designed)
- **MVP subset** (8 core tools first, then expand)

**Your Decision**: _____________________

---

## Dependencies List (Java)

### Core Dependencies (pom.xml)

```xml
<properties>
    <java.version>17</java.version>
    <maven.compiler.source>${java.version}</maven.compiler.source>
    <maven.compiler.target>${java.version}</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    
    <mcp.version>0.12.1</mcp.version>
    <undertow.version>2.2.17.Final</undertow.version>
    <mina-sshd.version>2.10.0</mina-sshd.version>
    <h2.version>2.2.224</h2.version>
    <hikaricp.version>5.1.0</hikaricp.version>
    <jackson.version>2.16.1</jackson.version>
    <slf4j.version>2.0.13</slf4j.version>
    <logback.version>1.4.14</logback.version>
    <snakeyaml.version>2.2</snakeyaml.version>
    
    <junit.version>5.10.1</junit.version>
    <mockito.version>5.8.0</mockito.version>
    <assertj.version>3.25.1</assertj.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- MCP BOM for version management -->
        <dependency>
            <groupId>io.modelcontextprotocol.sdk</groupId>
            <artifactId>mcp-bom</artifactId>
            <version>${mcp.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- MCP Core SDK -->
    <dependency>
        <groupId>io.modelcontextprotocol.sdk</groupId>
        <artifactId>mcp</artifactId>
        <version>${mcp.version}</version>
    </dependency>
    
    <!-- Undertow HTTP Server -->
    <dependency>
        <groupId>io.undertow</groupId>
        <artifactId>undertow-core</artifactId>
        <version>${undertow.version}</version>
    </dependency>
    <dependency>
        <groupId>io.undertow</groupId>
        <artifactId>undertow-servlet</artifactId>
        <version>${undertow.version}</version>
    </dependency>
    
    <!-- Apache MINA SSHD -->
    <dependency>
        <groupId>org.apache.sshd</groupId>
        <artifactId>sshd-core</artifactId>
        <version>${mina-sshd.version}</version>
    </dependency>
    <dependency>
        <groupId>org.apache.sshd</groupId>
        <artifactId>sshd-common</artifactId>
        <version>${mina-sshd.version}</version>
    </dependency>
    
    <!-- Database -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <version>${h2.version}</version>
    </dependency>
    <dependency>
        <groupId>com.zaxxer</groupId>
        <artifactId>HikariCP</artifactId>
        <version>${hikaricp.version}</version>
    </dependency>
    
    <!-- Optional: PostgreSQL driver -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.1</version>
        <optional>true</optional>
    </dependency>
    
    <!-- Jackson (JSON) -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
        <version>${jackson.version}</version>
    </dependency>
    <dependency>
        <groupId>com.fasterxml.jackson.datatype</groupId>
        <artifactId>jackson-datatype-jsr310</artifactId>
        <version>${jackson.version}</version>
    </dependency>
    
    <!-- Configuration -->
    <dependency>
        <groupId>org.yaml</groupId>
        <artifactId>snakeyaml</artifactId>
        <version>${snakeyaml.version}</version>
    </dependency>
    
    <!-- Logging -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-api</artifactId>
        <version>${slf4j.version}</version>
    </dependency>
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <version>${logback.version}</version>
    </dependency>
    
    <!-- Utilities -->
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.14.0</version>
    </dependency>
    
    <!-- Testing -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>${junit.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>${mockito.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <version>${mockito.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <version>${assertj.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Estimated Total Dependencies
- **Direct dependencies**: ~15
- **Transitive dependencies**: ~40-50
- **Total JAR size**: ~25-30 MB (with shade plugin)

---

## Technology Stack Summary

### Language & Runtime
- **Language**: Java 11+ (recommended: JDK 17 LTS)
- **Concurrency**: ExecutorService + CompletableFuture
- **Build Tool**: Maven 3.8+

### MCP Implementation
- **SDK**: MCP Java SDK 0.12.1+
- **Transport**: HTTP/SSE (HttpServletSseServerTransportProvider)
- **Protocol**: JSON-RPC 2.0
- **Server**: McpSyncServer with synchronous tools

### Infrastructure
- **Web Server**: Undertow 2.2.17+
- **SSH**: Apache MINA SSHD 2.10+
- **Database**: H2 (embedded) or PostgreSQL
- **Connection Pool**: HikariCP 5.1+
- **Configuration**: YAML (SnakeYAML)
- **Logging**: SLF4J + Logback

### Development
- **Testing**: JUnit 5 + Mockito + AssertJ
- **JSON**: Jackson (bundled with MCP SDK)
- **Utilities**: Apache Commons Lang3

### Deployment
- **Package**: Executable JAR (Maven Shade plugin)
- **Distribution**: Standalone JAR file
- **Container**: Optional Docker support

---

## Risk Assessment

| Risk | Impact | Mitigation | Status |
|------|--------|------------|--------|
| SSH connection failures | High | Retry logic, timeout handling, connection pool | Designed in |
| Database performance at scale | Medium | H2 for small scale, PostgreSQL migration path | Planned |
| MCP Java SDK maturity | Low | Official SDK, active development, pinned versions | Manageable |
| Memory usage with Java | Medium | Configure JVM heap, use connection pooling efficiently | Tunable |
| Node OS diversity | Medium | Test on major distros, graceful command handling | Testing required |
| Concurrent SSH bottlenecks | Medium | ExecutorService with configurable pool size | Designed in |

---

## Next Steps After Approval

Once human approves technology decisions:

1. ✅ Create Maven project structure
2. ✅ Set up pom.xml with dependencies
3. ✅ Create configuration templates (config.yaml)
4. ✅ Initialize database schema (SQL scripts)
5. ✅ Set up logging configuration (logback.xml)
6. ✅ Begin Construction Phase

---

## Validation Checklist

- [ ] Java technology stack appropriate
- [ ] All required technologies specified (MCP SDK, Undertow, etc.)
- [ ] Trade-offs documented
- [ ] Open questions addressed by human
- [ ] Dependencies listed with versions
- [ ] Risk assessment complete
- [ ] Technology choices align with requirements
- [ ] Migration paths exist where needed

---

**Document Status**: Ready for Human Validation (Java-based revision)  
**Required Action**: Answer 10 open questions and approve/modify decisions

**Critical Decisions Requiring Approval**:
1. ✅ Java (approved - required by human)
2. ✅ MCP Java SDK (approved - required by human)
3. ✅ HTTP/SSE transport (approved - required by human)
4. ✅ Undertow (approved - required by human)
5. ⏳ JDK version (11, 17, or 21?)
6. ⏳ Database (H2 or PostgreSQL?)
7. ⏳ Metrics retention period
8. ⏳ Health thresholds
9. ⏳ Collection interval
10. ⏳ Initial scope (all 15 tools or MVP?)

# Quick Reference Guide

## 📋 Common Commands

### Building & Running

```bash
# Build the project
./mvnw clean package

# Run the application
./mvnw spring-boot:run

# Run tests
./mvnw test

# Run specific test
./mvnw test -Dtest=ChatControllerTest

# Build without tests
./mvnw clean package -DskipTests
```

### Ollama Management

```bash
# Start Ollama service
ollama serve

# List available models
ollama list

# Pull a model
ollama pull qwen2.5:7b-instruct

# Run a model directly
ollama run qwen2.5:7b-instruct

# Test Ollama API
curl http://localhost:11434/api/tags
```

### Testing the Application

```bash
# Simple test
curl "http://localhost:8081/chat?message=Hello"

# Test with URL encoding
curl "http://localhost:8081/chat?message=What%20time%20is%20it%3F"

# Using --data-urlencode
curl --get http://localhost:8081/chat \
  --data-urlencode "message=Tell me a joke"

# Save response to file
curl "http://localhost:8081/chat?message=Hello" > response.txt

# Verbose output with headers
curl -v "http://localhost:8081/chat?message=Hello"

# Check HTTP status
curl -o /dev/null -s -w "%{http_code}\n" "http://localhost:8081/chat?message=Hello"
```

## ⚙️ Configuration Quick Reference

**File:** `src/main/resources/application.properties`

| Setting | Value | Purpose |
|---------|-------|---------|
| `spring.application.name` | `mcp-client-app` | Application identifier |
| `server.port` | `8081` | Spring Boot server port |
| `spring.ai.ollama.base-url` | `http://localhost:11434` | Ollama endpoint |
| `spring.ai.ollama.chat.model` | `qwen2.5:7b-instruct` | LLM model name |
| `spring.ai.mcp.client.sse.connections.support-tools.url` | `http://localhost:8080` | MCP server endpoint |

## 🔍 Troubleshooting Quick Checks

### Application won't start

```bash
# Check if port is in use
lsof -i :8081

# Check Java installation
java -version

# Check logs for errors
./mvnw spring-boot:run 2>&1 | grep -i error
```

### Ollama connection failed

```bash
# Verify Ollama is running
curl http://localhost:11434/api/tags

# Check if process exists
ps aux | grep ollama

# Test Ollama with a model
ollama run qwen2.5:7b-instruct "Hello"
```

### MCP server connection failed

```bash
# Check MCP server is responding
curl http://localhost:8080

# Check if service is running
ps aux | grep mcp

# Check network connectivity
netstat -tuln | grep 8080
```

### Model not found

```bash
# List installed models
ollama list

# Pull the required model
ollama pull qwen2.5:7b-instruct

# Verify after pulling
ollama list
```

## 📁 Project Structure at a Glance

```
spring-mcp-client/
├── README.md                          # Main documentation
├── SETUP.md                           # Installation guide
├── API.md                             # API reference
├── ARCHITECTURE.md                    # Design documentation
├── CONTRIBUTING.md                    # Contribution guidelines
├── pom.xml                            # Maven configuration
├── mvnw / mvnw.cmd                    # Maven wrapper
├── src/
│   ├── main/
│   │   ├── java/com/example/springmcpclient/
│   │   │   ├── McpClientApplication.java
│   │   │   └── controller/
│   │   │       └── ChatController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/springmcpclient/
│           └── SppringMcpClientApplicationTests.java
└── target/                            # Build output
    ├── classes/
    └── spring-mcp-client-0.0.1-SNAPSHOT.jar
```

## 🔗 Endpoint Summary

| Endpoint | Method | Parameters | Purpose |
|----------|--------|-----------|---------|
| `/chat` | GET | `message` (required) | Send message to LLM with tool support |

## 📊 Response Status Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| 200 | Success | Request processed normally |
| 400 | Bad Request | Missing/invalid message parameter |
| 500 | Internal Error | Ollama/MCP connection issues |
| 503 | Service Unavailable | Dependencies not accessible |

## 🎯 Common Tasks

### Change Port

Edit `application.properties`:
```properties
server.port=8082  # Change from default 8081
```

### Change Ollama Model

Edit `application.properties`:
```properties
spring.ai.ollama.chat.model=llama2  # Change from qwen2.5:7b-instruct
```

Then pull the model:
```bash
ollama pull llama2
```

### Connect to Remote Ollama

Edit `application.properties`:
```properties
spring.ai.ollama.base-url=http://192.168.1.100:11434  # Remote IP
```

### Connect to Remote MCP Server

Edit `application.properties`:
```properties
spring.ai.mcp.client.sse.connections.support-tools.url=http://mcp-server:8080
```

### Enable Debug Logging

Edit `application.properties`:
```properties
logging.level.com.example.springmcpclient=DEBUG
logging.level.org.springframework.ai=DEBUG
```

### Clean Build

```bash
# Remove all compiled classes and build artifacts
./mvnw clean

# Rebuild from scratch
./mvnw clean package
```

### Update Dependencies

```bash
# Maven will automatically check for updates on build
# For explicit updates:
./mvnw dependency:update-snapshots
```

## 🔐 Security Reminders

- Don't commit sensitive configuration to version control
- Use environment variables for production secrets
- Configure proper authentication for production
- Use HTTPS for remote connections in production
- Validate all user inputs

## 🚀 IDE Shortcuts (IntelliJ IDEA)

| Action | Shortcut |
|--------|----------|
| Run application | Ctrl+Shift+F10 (macOS: Cmd+Shift+F10) |
| Debug application | Shift+F9 (macOS: Shift+F9) |
| Run tests | Ctrl+Shift+F10 (macOS: Cmd+Shift+F10) on test file |
| Format code | Ctrl+Alt+L (macOS: Cmd+Alt+L) |
| Find class | Ctrl+N (macOS: Cmd+N) |
| Find in files | Ctrl+Shift+F (macOS: Cmd+Shift+F) |
| Go to declaration | Ctrl+B (macOS: Cmd+B) |
| Show usages | Ctrl+Alt+F7 (macOS: Cmd+Alt+F7) |

## 📚 Documentation Navigation

- **Getting Started?** → Read [README.md](./README.md)
- **Setting up locally?** → Read [SETUP.md](./SETUP.md)
- **Calling the API?** → Read [API.md](./API.md)
- **Understanding the code?** → Read [ARCHITECTURE.md](./ARCHITECTURE.md)
- **Contributing code?** → Read [CONTRIBUTING.md](./CONTRIBUTING.md)

## 🆘 Quick Links

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring AI Documentation](https://spring.io/projects/spring-ai)
- [Ollama Website](https://ollama.ai)
- [MCP Specification](https://modelcontextprotocol.io)
- [Project Repository](#) (to be added)

## 💡 Tips & Tricks

### Testing without running server
```bash
./mvnw test
```

### Generate project from scratch
```bash
# Using Spring Initializr
# Visit https://start.spring.io
# Select: Spring Boot 3.5.13, Java 25, Spring Web
# Add dependencies: Spring AI MCP Client, Ollama Starter
```

### View Spring Boot version
```bash
./mvnw dependency:tree | grep spring-boot-starter-parent
```

### Check Java version compatibility
```bash
java -version
javac -version
```

### Monitor application logs in real-time
```bash
./mvnw spring-boot:run | tee application.log
```

### Kill process on port
```bash
# macOS/Linux
kill -9 $(lsof -ti:8081)

# Windows (PowerShell)
Get-Process -Id (Get-NetTCPConnection -LocalPort 8081).OwningProcess | Stop-Process
```

## 📞 Getting Help

1. Check the troubleshooting section in [SETUP.md](./SETUP.md)
2. Review [API.md](./API.md) for endpoint details
3. Check [ARCHITECTURE.md](./ARCHITECTURE.md) for design questions
4. Search existing issues in the repository
5. Create a new issue with detailed information

---

**Last Updated:** April 2026
**Quick Reference Version:** 1.0


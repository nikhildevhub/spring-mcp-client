# Spring MCP Client

A Spring Boot application that implements an MCP (Model Context Protocol) client, enabling seamless integration with MCP servers and AI language models through Ollama. This client can discover and utilize tools exposed by MCP servers automatically.

## 🎯 Overview

The Spring MCP Client is a lightweight, modern application built with Spring Boot 3.5 that demonstrates how to:
- Connect to MCP servers via Server-Sent Events (SSE)
- Automatically discover and register tools from MCP servers
- Execute LLM queries using Ollama with tool access
- Provide a REST API for chat interactions

## 🚀 Quick Start

### Prerequisites
- Java 25 or higher
- Maven 3.8+
- Ollama running locally on port 11434 (or configured URL)
- MCP server running on port 8080 (or configured URL)

### Installation & Running

1. **Clone or download the project:**
   ```bash
   cd spring-mcp-client
   ```

2. **Build the application:**
   ```bash
   ./mvnw clean package
   ```

3. **Run the application:**
   ```bash
   ./mvnw spring-boot:run
   ```

   The application will start on `http://localhost:8081`

## 📋 Configuration

Configuration is managed through `application.properties`. Key properties:

```properties
spring.application.name=mcp-client-app
server.port=8081

# Ollama LLM Configuration
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.model=qwen2.5:7b-instruct

# MCP Server Configuration
spring.ai.mcp.client.sse.connections.support-tools.url=http://localhost:8080
```

**Configuration Details:**
- `server.port`: Port where this Spring Boot application runs (default: 8081)
- `spring.ai.ollama.base-url`: URL to your Ollama instance
- `spring.ai.ollama.chat.model`: The LLM model to use
- `spring.ai.mcp.client.sse.connections.support-tools.url`: URL to your MCP server providing tools via SSE

## 🔌 API Endpoints

### Chat Endpoint

**Endpoint:** `GET /chat`

**Parameters:**
- `message` (required): The user message to send to the LLM

**Example Request:**
```bash
curl "http://localhost:8081/chat?message=What%20tools%20are%20available%3F"
```

**Response:**
```
The response from the LLM with tool execution results...
```

**How it works:**
1. User sends a message via the `/chat` endpoint
2. Message is sent to Ollama LLM with access to tools from the MCP server
3. If the LLM determines tools are needed, it calls the appropriate tools
4. Tool results are returned to the LLM for final response generation
5. Final response is returned to the user

## 🏗️ Architecture

```
┌─────────────────────┐
│  Spring Boot App    │
│  (This Project)     │
└──────────┬──────────┘
           │
     ┌─────┴──────┐
     │             │
     ▼             ▼
┌──────────┐  ┌──────────┐
│  Ollama  │  │ MCP      │
│  (LLM)   │  │ Server   │
└──────────┘  └──────────┘
```

**Components:**
- **ChatController**: REST endpoint handling user chat requests
- **ChatClient**: Spring AI abstraction for LLM interactions
- **SyncMcpToolCallbackProvider**: Manages tool discovery and execution from MCP server
- **Ollama Integration**: Provides the language model capabilities

Refer the sequence diagram in sequence_diagram.png for detailed interaction flow.



## 📦 Dependencies

### Core Dependencies
- **Spring Boot 3.5.13**: Framework for building web applications
- **Spring AI 1.0.0**: AI integration layer including:
  - MCP Client starter for Server-Sent Events support
  - Ollama model starter for LLM capabilities
- **Spring Web**: REST controller support

### Development Environment
- **Java 25**: Latest Java runtime
- **Maven**: Build and dependency management

## 🔧 Development

### Project Structure
```
src/
├── main/
│   ├── java/com/example/springmcpclient/
│   │   ├── McpClientApplication.java (Main Spring Boot app)
│   │   └── controller/
│   │       └── ChatController.java (REST endpoint)
│   └── resources/
│       └── application.properties (Configuration)
└── test/
    └── java/.../SppringMcpClientApplicationTests.java
```

### Building
```bash
# Clean and build
./mvnw clean package

# Run with Maven
./mvnw spring-boot:run

# Run tests
./mvnw test
```

### IDE Setup
- **IntelliJ IDEA**: Recommended (project is configured for it)
- **Eclipse/VS Code**: Also supported

## 🔐 Prerequisites Setup

### Ollama Setup
1. Install Ollama from https://ollama.ai
2. Run Ollama: `ollama serve`
3. Pull a model: `ollama pull qwen2.5:7b-instruct` (or your preferred model)

### MCP Server Setup
Ensure you have an MCP server running on `localhost:8080` that exposes tools via SSE. The client will automatically discover and register all available tools.

---

**Last Updated:** April 2026  
**Version:** 0.0.1-SNAPSHOT

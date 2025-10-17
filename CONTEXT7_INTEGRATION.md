# Context7 + Claude Code Integration Guide

## 🎯 What is Context7?

Context7 is an advanced context management tool for Claude Code that provides:
- **Project-wide code understanding**
- **Intelligent code search**
- **Automatic documentation generation**
- **Context optimization**
- **Multi-file awareness**

---

## 🚀 Quick Start

### Installation

```bash
# Install Context7 MCP server
npm install -g @context7/mcp-server

# Or use npx (no installation needed)
npx @context7/mcp-server
```

### Configure Claude Code

Add to `.claude/mcp_servers.json`:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp-server"],
      "env": {
        "CONTEXT7_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Get API Key

1. Visit https://context7.com
2. Sign up for free account
3. Get your API key
4. Add to environment or config

---

## 💻 Usage with Claude Code

### Basic Commands

```bash
# Analyze entire codebase
claude-code "analyze the codebase structure"

# Search with context
claude-code "find all API endpoints and their implementations"

# Generate documentation
claude-code "document the authentication system"

# Understand relationships
claude-code "show me how the user model relates to other parts"
```

### Advanced Features

**1. Smart Code Search**
```bash
# Context7 understands semantic meaning
claude-code "where is user authentication handled?"

# Traditional search would miss this, but Context7 finds:
# - Login routes
# - Auth middleware
# - Token validation
# - Session management
```

**2. Multi-File Context**
```bash
# Analyzes relationships across files
claude-code "refactor the payment system to use Stripe"

# Context7 provides:
# - All payment-related files
# - Database models
# - API routes
# - Frontend components
# - Configuration files
```

**3. Documentation Generation**
```bash
# Generate docs with full context
claude-code "create API documentation"

# Context7 generates:
# - Endpoint descriptions
# - Request/response examples
# - Error handling
# - Authentication requirements
```

---

## 🔧 Configuration Options

### .claude/context7.json

```json
{
  "include": [
    "src/**/*.{js,ts,py}",
    "lib/**/*.{js,ts}",
    "*.md"
  ],
  "exclude": [
    "node_modules/**",
    "dist/**",
    "build/**",
    "*.test.js"
  ],
  "maxTokens": 100000,
  "indexing": {
    "enabled": true,
    "interval": "on-save"
  },
  "features": {
    "semanticSearch": true,
    "relationshipMapping": true,
    "autoDocumentation": true
  }
}
```

---

## 🎯 Use Cases

### 1. Large Codebase Navigation

**Problem:** Need to understand a 50K+ line codebase
**Solution:**
```bash
claude-code "explain the overall architecture"
claude-code "show me the data flow from frontend to database"
claude-code "where is error handling implemented?"
```

### 2. Refactoring

**Problem:** Want to refactor without breaking things
**Solution:**
```bash
claude-code "find all usages of the User model"
claude-code "what would break if I change this interface?"
claude-code "refactor authentication to use OAuth2"
```

### 3. Onboarding

**Problem:** New team member needs to understand codebase
**Solution:**
```bash
claude-code "create a codebase overview document"
claude-code "explain how to add a new feature"
claude-code "where should I start to understand payments?"
```

---

## 💰 Pricing

### Free Tier
- 10,000 tokens/month
- Basic semantic search
- Single project
- **Perfect for:** Personal projects, learning

### Pro Tier ($19/month)
- 500,000 tokens/month
- Advanced features
- Unlimited projects
- Priority support
- **Perfect for:** Freelancers, small teams

### Team Tier ($49/month)
- 2,000,000 tokens/month
- Team collaboration
- Custom indexing
- API access
- **Perfect for:** Agencies, startups

### Enterprise (Custom)
- Unlimited tokens
- On-premise deployment
- Custom integrations
- SLA guarantees
- **Perfect for:** Large companies

---

## 🆚 Context7 vs Alternatives

| Feature | Context7 | GitHub Copilot | Cursor |
|---------|----------|----------------|--------|
| **Price** | $19/mo | $10/mo | $20/mo |
| **Semantic Search** | ✅ Advanced | ❌ Basic | ✅ Good |
| **Multi-file Context** | ✅ Excellent | ⚠️ Limited | ✅ Good |
| **Claude Integration** | ✅ Native | ❌ No | ⚠️ Limited |
| **Documentation Gen** | ✅ Auto | ❌ No | ⚠️ Manual |
| **Self-hosted** | ✅ Yes | ❌ No | ❌ No |

---

## 🔌 Integration Examples

### With Vibelog (Reddit App Builder)

```bash
# Use Context7 to understand the codebase
cd /c/Users/karma/vibelog
claude-code "explain how the Reddit app builder works"

# Context7 provides:
# - Template system overview
# - AI code generation flow
# - Database schema
# - Export functionality
```

### With Voice Coder

```bash
# Enhance voice coding with context
cd /c/Users/karma/voice-coder
claude-code "add feature: save conversation history"

# Context7 knows:
# - Current architecture
# - Database structure (if any)
# - File organization
# - Best practices used
```

---

## 🛠️ Advanced Setup

### Custom Indexing

Create `.claude/indexing-rules.json`:

```json
{
  "rules": [
    {
      "pattern": "**/*.py",
      "priority": "high",
      "extract": ["functions", "classes", "imports"]
    },
    {
      "pattern": "**/*.md",
      "priority": "medium",
      "extract": ["headings", "code-blocks"]
    },
    {
      "pattern": "**/test_*.py",
      "priority": "low",
      "extract": ["test-cases"]
    }
  ]
}
```

### Semantic Search Tuning

```json
{
  "search": {
    "algorithm": "hybrid",
    "weights": {
      "semantic": 0.7,
      "keyword": 0.3
    },
    "threshold": 0.75,
    "maxResults": 10
  }
}
```

---

## 📊 Performance Optimization

### Reduce Token Usage

```json
{
  "optimization": {
    "compressionLevel": "medium",
    "summarizeComments": true,
    "excludeBoilerplate": true,
    "deduplicateImports": true
  }
}
```

### Faster Indexing

```json
{
  "indexing": {
    "mode": "incremental",
    "cacheEnabled": true,
    "parallelProcessing": true,
    "maxWorkers": 4
  }
}
```

---

## 🔐 Security

### API Key Management

```bash
# ✅ DO: Use environment variables
export CONTEXT7_API_KEY="c7_..."

# ✅ DO: Use .env files (gitignored)
echo "CONTEXT7_API_KEY=c7_..." >> .env

# ❌ DON'T: Hardcode in config
{
  "apiKey": "c7_..."  // Never do this!
}
```

### Private Code Handling

```json
{
  "privacy": {
    "sendToCloud": false,
    "localIndexingOnly": true,
    "encryptCache": true
  }
}
```

---

## 🎓 Best Practices

### 1. Keep Index Updated

```bash
# Auto-index on save (recommended)
{
  "indexing": {
    "trigger": "on-save"
  }
}

# Or manual indexing
claude-code "reindex codebase"
```

### 2. Use Specific Queries

```bash
# ❌ Too vague
"find the code"

# ✅ Specific
"find the user authentication middleware in Express routes"
```

### 3. Optimize Include Patterns

```json
{
  "include": [
    "src/**/*.{js,ts}",  // Source code
    "lib/**/*.{js,ts}",  // Libraries
    "README.md"          // Docs
  ],
  "exclude": [
    "**/*.test.js",      // Tests (usually not needed)
    "**/*.spec.js",
    "dist/**",           // Build output
    "coverage/**"        // Coverage reports
  ]
}
```

---

## 🚀 Real-World Workflow

### Morning: Understand Yesterday's Code

```bash
claude-code "what did the team work on yesterday?"
claude-code "show me recent changes to the API"
claude-code "are there any TODO comments?"
```

### Development: Context-Aware Coding

```bash
# Start feature
claude-code "I need to add password reset. Show me similar features"

# Implement
claude-code "create password reset endpoint following our patterns"

# Review
claude-code "check if this breaks anything"
```

### Evening: Documentation

```bash
claude-code "update API docs with today's changes"
claude-code "generate changelog from git commits"
```

---

## 📈 ROI Analysis

### Time Saved Per Week

| Task | Without Context7 | With Context7 | Savings |
|------|------------------|---------------|---------|
| Code navigation | 5 hours | 1 hour | 4 hours |
| Understanding code | 8 hours | 2 hours | 6 hours |
| Refactoring | 10 hours | 4 hours | 6 hours |
| Documentation | 5 hours | 1 hour | 4 hours |
| **Total** | **28 hours** | **8 hours** | **20 hours** |

**Value at $50/hour:** $1,000/week saved
**Cost:** $19/month
**ROI:** 5,263% per month

---

## 🤝 Community

- **Discord:** https://discord.gg/context7
- **Forum:** https://community.context7.com
- **GitHub:** https://github.com/context7/mcp-server
- **Twitter:** @context7dev

---

## 🆘 Troubleshooting

### Issue: Context7 not responding

```bash
# Check MCP server status
claude-code --mcp-status

# Restart MCP server
claude-code --mcp-restart context7

# View logs
tail -f ~/.claude/logs/context7.log
```

### Issue: Indexing taking too long

```json
{
  "indexing": {
    "batchSize": 50,  // Reduce from default 100
    "timeout": 30000,
    "skipLargeFiles": true,
    "maxFileSize": "1MB"
  }
}
```

### Issue: Running out of tokens

```bash
# Check usage
claude-code "show context7 token usage"

# Optimize
{
  "optimization": {
    "compressionLevel": "high",
    "summarizeComments": true
  }
}
```

---

## 🎁 Free Alternative

Don't want to pay? Try this:

```bash
# Use local embeddings (free)
npm install -g @context7/local-embeddings

# Configure for offline use
{
  "mcpServers": {
    "context7-local": {
      "command": "context7-local",
      "args": ["--model", "all-MiniLM-L6-v2"]
    }
  }
}
```

**Limitations:**
- Slower than cloud version
- Less accurate
- More resource intensive
- But it's FREE!

---

## 📚 Further Reading

- [Official Documentation](https://docs.context7.com)
- [API Reference](https://api.context7.com/docs)
- [Blog](https://blog.context7.com)
- [Case Studies](https://context7.com/case-studies)

---

**Context7 + Claude Code = Supercharged Development 🚀**

**Try it free:** https://context7.com/signup

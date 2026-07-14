# Awesome Claude Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources, tools, integrations, and projects for Claude Code (Anthropic's AI coding assistant)

Claude Code is Anthropic's official CLI tool that brings Claude's powerful AI capabilities directly to your terminal for software development tasks.

## Contents

- [Official Resources](#official-resources)
- [MCP Servers](#mcp-servers)
- [Tools & Integrations](#tools--integrations)
- [Workflows & Templates](#workflows--templates)
- [Community Projects](#community-projects)
- [Tutorials & Guides](#tutorials--guides)
- [Tips & Tricks](#tips--tricks)
- [Extensions](#extensions)

---

## Official Resources

- [Claude Code Documentation](https://docs.claude.com/claude-code) - Official documentation
- [MCP Documentation](https://modelcontextprotocol.io/) - Model Context Protocol docs
- [Claude API](https://docs.anthropic.com/) - Claude API documentation
- [Anthropic GitHub](https://github.com/anthropics) - Official GitHub organization

---

## MCP Servers

### Development Tools

- **[Stagehand MCP](https://github.com/browserbase/stagehand)** - Browser automation and web scraping with Playwright
  - Automate web interactions
  - E2E testing
  - Data extraction

- **[Zen MCP](https://github.com/zen-browser/zen-mcp)** - Multi-browser code review and analysis
  - Code quality checks
  - Security scans
  - Best practices validation

- **[Context7](https://context7.com)** - Advanced context management
  - Project-wide code understanding
  - Intelligent code search
  - Documentation generation

### Research & Information

- **[SurfSense](https://github.com/surfsense/surfsense)** - Web research and content analysis
  - Intelligent web browsing
  - Content summarization
  - Data extraction

- **[CL4R1T4S](https://github.com/claritas-ai/claritas)** - Research automation platform
  - Academic research
  - Market analysis
  - Competitive intelligence

### Data & APIs

- **[Weather MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/weather)** - Weather data integration
- **[GitHub MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/github)** - GitHub API integration
- **[Slack MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/slack)** - Slack integration

---

## Tools & Integrations

### Free AI Integration

- **[OpenRouter](https://openrouter.ai/)** - Access 100+ AI models with FREE tier
  - Qwen 3 Coder (FREE)
  - Google Gemini 2.0 Flash (FREE)
  - Meta Llama 3.3 70B (FREE)
  - DeepSeek Chat (FREE)

### Development Tools

- **[Free AI Coding Tool](https://github.com/yourusername/free-ai-coder)** - CLI tool using free AI models
  - Zero monthly costs
  - Multiple free models
  - Code generation & review
  - Test generation

- **[Vibelog](https://github.com/yourusername/vibelog)** - Reddit app builder
  - AI-powered code generation
  - Pre-built templates
  - $0 operational costs

### Automation

- **[Playwright](https://playwright.dev/)** - Browser automation
- **[Puppeteer](https://pptr.dev/)** - Headless Chrome automation
- **[Selenium](https://www.selenium.dev/)** - Web testing framework

---

## Workflows & Templates

### Slash Commands

```bash
# Create custom commands in .claude/commands/

# Example: /review-pr
# Reviews pull request with comprehensive analysis
```

### Git Workflows

```bash
# Automated commit messages
.claude/hooks/pre-commit

# PR description generation
.claude/commands/create-pr.md
```

### Testing Workflows

```bash
# Auto-generate tests
/generate-tests

# Run and fix failing tests
/fix-tests
```

---

## Community Projects

### Revenue-Generating Projects

- **AI Web Automation Suite** ($299/mo)
  - Playwright + Stagehand MCP
  - E-commerce automation
  - QA testing automation

- **Multi-AI Code Review Service** ($199/mo)
  - Zen MCP integration
  - 8 AI agents review code
  - Security & quality checks

- **AI Research Platform** ($149/mo)
  - SurfSense + CL4R1T4S
  - Automated research
  - Content generation

### Open Source

- **[Master Dashboard](https://github.com/yourusername/master-dashboard)** - Monitor all systems
  - Real-time monitoring
  - API key tracking
  - Database management
  - Revenue tracking

- **[Reddit App Builder](https://github.com/yourusername/vibelog)** - Build Reddit apps with AI
  - 5 pre-built templates
  - Free AI models
  - SQLite database

---

## Tutorials & Guides

### Getting Started

1. **Installation**
   ```bash
   npm install -g @anthropic/claude-code
   ```

2. **First Project**
   ```bash
   claude-code init
   ```

3. **MCP Server Setup**
   ```bash
   # Add to .claude/mcp_servers.json
   {
     "servers": {
       "stagehand": {
         "command": "npx",
         "args": ["stagehand-mcp"]
       }
     }
   }
   ```

### Advanced Usage

- **[95% Free AI Strategy](https://github.com/yourusername/free-ai-strategy)**
  - Use free models for 95% of tasks
  - Premium models for critical 5%
  - $0-5/month total costs

- **[MCP Integration Guide](https://docs.claude.com/mcp-integration)**
  - Custom server development
  - Tool creation
  - Best practices

---

## Tips & Tricks

### Performance Optimization

```bash
# Use agent mode for complex tasks
/agent search-codebase --pattern "api endpoints"

# Batch operations
/batch-process *.js
```

### Cost Optimization

```bash
# Use free models via OpenRouter
export OPENROUTER_API_KEY="your_key"

# 95% free strategy
- Use Qwen for code generation
- Use Gemini for quick queries
- Use Claude for critical decisions
```

### Productivity Hacks

```bash
# Custom status line
.claude/statusline.md

# Auto-formatting
.claude/hooks/pre-commit

# Template generation
.claude/templates/
```

---

## Extensions

### VS Code Integration

- **Claude Dev** - VS Code extension
- **MCP Explorer** - Browse MCP servers
- **Code Review Assistant** - Automated reviews

### Terminal Tools

- **[Warp](https://www.warp.dev/)** - AI-powered terminal
- **[Fig](https://fig.io/)** - Terminal autocomplete
- **[Open Agent Relay](https://github.com/ShakespeareLabs/open-agent-relay)** - Share bounded local Claude Code capabilities with teammates and agents over a trusted LAN
- **[Starship](https://starship.rs/)** - Shell prompt

---

## Revenue Opportunities

### SaaS Products

- **AI Automation Platform** - $299-999/mo
- **Code Review Service** - $199-499/mo
- **Research Assistant** - $149-399/mo

### Freelance Services

- **Custom MCP Servers** - $500-2,000 per server
- **Automation Setup** - $1,000-5,000 per project
- **Consulting** - $150-300/hour

### Digital Products

- **Templates** - $29-99 each
- **Courses** - $99-499 each
- **Workshops** - $500-2,000 each

---

## Contributing

Contributions welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.

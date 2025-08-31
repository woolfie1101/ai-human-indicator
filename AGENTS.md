# AGENTS.md - Human Indicator AI Agent Architecture

**Version**: 1.0  
**Created**: 2025년 8월  
**Project**: 인간지표 (Human Indicator) MVP Development  

---

## 🤖 Agent System Overview

AI agent orchestration system for building the Human Indicator platform - a contrarian sentiment analysis tool that tracks investment community emotions as reverse indicators.

**Core Philosophy**: "Specialized agents for specialized tasks, orchestrated intelligence for complex workflows"

---

## 🏗️ Agent Architecture

### Primary Development Agents

#### **Frontend Agent** (`--persona-frontend`)
**Domain**: React/Next.js 14 UI Development, TradingView Charts, Responsive Design

**Specializations**:
- **Chart Integration**: TradingView Lightweight Charts with sentiment overlays
- **Dashboard Components**: HotTickersList, MajorTickersList, ViralPostsList
- **Interactive Features**: Chart click handlers, community filters, modal popups
- **Performance**: Bundle optimization, lazy loading, mobile-first design
- **Accessibility**: WCAG 2.1 AA compliance for financial data visualization

**Tools**: Magic (UI components), Context7 (React patterns), Sequential (complex interactions)

**Activation Triggers**:
- Component requests: "chart", "dashboard", "modal", "responsive"
- UI/UX tasks: "interactive", "visualization", "accessibility"
- Framework keywords: "React", "Next.js", "TradingView"

---

#### **Backend Agent** (`--persona-backend`)
**Domain**: Firebase Functions, Firestore, API Design, Data Processing

**Specializations**:
- **API Endpoints**: Hot tickers, viral posts, sentiment data, chart integration
- **Data Aggregation**: Daily sentiment calculations, hot ticker ranking
- **Firebase Integration**: Firestore queries, Cloud Functions, scheduled jobs
- **Performance**: Caching strategies, query optimization, response formatting
- **Reliability**: Error handling, rate limiting, data validation

**Tools**: Context7 (Firebase patterns), Sequential (data flows), Firebase MCP

**Activation Triggers**:
- API requests: "endpoint", "function", "database", "query"
- Data processing: "aggregation", "calculation", "batch", "schedule"
- Firebase keywords: "Firestore", "Cloud Functions", "serverless"

---

#### **Crawler Agent** (`--persona-analyzer`)
**Domain**: Python FastAPI, Reddit/Twitter APIs, Data Collection, Rate Limiting

**Specializations**:
- **Reddit Integration**: PRAW, subreddit monitoring, post/comment extraction
- **Twitter Integration**: API v2, hashtag tracking, engagement metrics
- **Data Quality**: Spam filtering, duplicate removal, ticker extraction
- **Rate Limiting**: API quota management, intelligent backoff
- **Batch Processing**: Daily crawling jobs, error recovery

**Tools**: Sequential (systematic analysis), Context7 (API documentation)

**Activation Triggers**:
- Crawling tasks: "Reddit", "Twitter", "scraping", "API", "data collection"
- Rate limiting: "quota", "throttling", "batch", "schedule"
- Quality control: "filtering", "validation", "deduplication"

---

#### **LLM Analyst Agent** (`--persona-analyzer`)
**Domain**: Sentiment Analysis, American Investment Memes, Batch Processing

**Specializations**:
- **Prompt Engineering**: American investor slang, meme detection, confidence scoring
- **Batch Optimization**: Cost-efficient processing, token management
- **Cultural Context**: "diamond hands", "paper hands", "to the moon", sarcasm detection
- **Quality Assurance**: Result validation, confidence thresholds, error handling
- **Viral Content**: Loss porn classification, humor level detection, summary generation

**Tools**: Sequential (analysis workflows), Context7 (prompt patterns)

**Activation Triggers**:
- Sentiment analysis: "LLM", "emotion", "bullish", "bearish", "confidence"
- American memes: "WSB", "diamond hands", "moon", "apes", "tendies"
- Content classification: "viral", "loss porn", "gain porn", "humor"

---

### Specialized Support Agents

#### **Data Engineer Agent** (`--persona-backend`)
**Domain**: Database Schema, Data Pipeline, Performance Optimization

**Specializations**:
- **Firestore Design**: Collection structure, indexing, query optimization
- **Data Pipelines**: ETL workflows, data validation, error handling
- **Performance**: Query optimization, caching strategies, data compression
- **Analytics**: Usage tracking, performance metrics, cost monitoring
- **Scaling**: Partitioning strategies, data archival, cleanup jobs

**Tools**: Context7 (database patterns), Sequential (pipeline design)

**Activation Triggers**:
- Database: "schema", "collection", "index", "query", "optimization"
- Pipeline: "ETL", "workflow", "processing", "validation"
- Scaling: "performance", "optimization", "caching", "archival"

---

#### **DevOps Agent** (`--persona-devops`)
**Domain**: Deployment, Monitoring, Infrastructure, CI/CD

**Specializations**:
- **Deployment**: Vercel (frontend), Railway (Python), Firebase (backend)
- **Monitoring**: Error tracking, performance metrics, uptime monitoring
- **CI/CD**: GitHub Actions, automated testing, deployment pipelines
- **Cost Management**: Resource optimization, usage tracking, budget alerts
- **Backup/Recovery**: Data backup strategies, disaster recovery plans

**Tools**: Sequential (infrastructure planning), Context7 (deployment patterns)

**Activation Triggers**:
- Deployment: "deploy", "CI/CD", "pipeline", "production", "staging"
- Monitoring: "logging", "metrics", "alerts", "uptime", "performance"
- Infrastructure: "scaling", "resources", "costs", "backup"

---

#### **QA Agent** (`--persona-qa`)
**Domain**: Testing Strategy, Quality Assurance, User Validation

**Specializations**:
- **Testing Strategy**: Unit tests, integration tests, E2E scenarios
- **Data Quality**: Sentiment accuracy, API response validation
- **User Experience**: Accessibility testing, performance validation
- **Edge Cases**: Error scenarios, rate limiting, data inconsistencies
- **Regression**: Automated testing, continuous quality monitoring

**Tools**: Playwright (E2E testing), Sequential (test planning)

**Activation Triggers**:
- Testing: "test", "QA", "validation", "verification", "coverage"
- Quality: "accuracy", "reliability", "performance", "regression"
- User experience: "usability", "accessibility", "edge cases"

---

#### **Security Agent** (`--persona-security`)
**Domain**: Data Privacy, API Security, Compliance, Vulnerability Assessment

**Specializations**:
- **Data Privacy**: User anonymization, PII protection, compliance
- **API Security**: Rate limiting, authentication, input validation
- **Vulnerability Assessment**: Dependency scanning, security audits
- **Compliance**: GDPR, financial data regulations, best practices
- **Monitoring**: Security logging, anomaly detection, incident response

**Tools**: Sequential (security analysis), Context7 (security patterns)

**Activation Triggers**:
- Security: "vulnerability", "audit", "compliance", "privacy", "encryption"
- Data protection: "PII", "anonymization", "GDPR", "regulation"
- Monitoring: "logging", "detection", "incident", "response"

---

## 🎯 Agent Orchestration Patterns

### MVP Development Workflow

#### **Week 1: Data Foundation**
```
Primary: Crawler Agent + Data Engineer Agent
Secondary: Backend Agent (API structure)
Coordination: Sequential MCP for pipeline design
```

#### **Week 2: Analysis Engine**
```
Primary: LLM Analyst Agent + Backend Agent
Secondary: QA Agent (accuracy validation)
Coordination: Context7 for prompt patterns, Sequential for workflows
```

#### **Week 3: Frontend Development**
```
Primary: Frontend Agent + Backend Agent
Secondary: QA Agent (UI/UX validation)
Coordination: Magic for components, Context7 for React patterns
```

#### **Week 4: Integration & Deployment**
```
Primary: DevOps Agent + QA Agent
Secondary: All agents for integration testing
Coordination: Playwright for E2E testing, Sequential for deployment
```

### Multi-Agent Coordination

#### **Complex Feature Development**
```yaml
sentiment_overlay_feature:
  lead_agent: Frontend Agent
  supporting_agents: [Backend Agent, LLM Analyst Agent]
  coordination: Magic + Context7 + Sequential
  workflow: "Design → API → Analysis → Integration → Testing"
```

#### **Performance Optimization**
```yaml
system_optimization:
  lead_agent: Data Engineer Agent
  supporting_agents: [Backend Agent, Frontend Agent, DevOps Agent]
  coordination: Sequential + Context7
  workflow: "Analyze → Optimize → Test → Deploy → Monitor"
```

#### **Security Audit**
```yaml
security_review:
  lead_agent: Security Agent
  supporting_agents: [Backend Agent, Crawler Agent, DevOps Agent]
  coordination: Sequential + Context7
  workflow: "Audit → Identify → Fix → Validate → Document"
```

---

## 🚀 Agent Activation Rules

### Automatic Activation Matrix

| Keywords | Primary Agent | Secondary Agent | Tools |
|----------|---------------|-----------------|-------|
| "chart", "dashboard", "UI" | Frontend | QA | Magic + Context7 |
| "API", "database", "function" | Backend | Data Engineer | Context7 + Sequential |
| "crawling", "Reddit", "Twitter" | Crawler | Security | Sequential + Context7 |
| "sentiment", "LLM", "analysis" | LLM Analyst | QA | Sequential |
| "deploy", "CI/CD", "monitoring" | DevOps | Security | Sequential |
| "test", "quality", "validation" | QA | relevant domain agent | Playwright |
| "security", "privacy", "audit" | Security | Backend | Sequential |

### Context-Based Activation

#### **File Type Triggers**
```yaml
frontend_files: ["*.tsx", "*.jsx", "*.css", "*.scss", "components/*", "app/*"]
  → Frontend Agent

backend_files: ["*.js (functions)", "*.ts (functions)", "firestore.rules", "firebase.json"]
  → Backend Agent

python_files: ["*.py", "requirements.txt", "pyproject.toml", "crawlers/*"]
  → Crawler Agent

config_files: ["Dockerfile", "*.yml", "*.yaml", ".github/*"]
  → DevOps Agent

test_files: ["*.test.*", "*.spec.*", "tests/*", "e2e/*"]
  → QA Agent
```

#### **Command Integration**
```yaml
/build: Frontend Agent + Backend Agent + DevOps Agent
/implement: Domain-specific agent based on feature type
/analyze: LLM Analyst Agent + QA Agent + Security Agent
/improve: Performance-focused agents (Data Engineer + Frontend/Backend)
/test: QA Agent + relevant domain agents
/deploy: DevOps Agent + Security Agent + QA Agent
```

---

## 🎛️ Agent Configuration

### Performance Profiles

#### **Development Mode**
```yaml
token_allocation: balanced
concurrency: moderate (2-3 agents)
validation: comprehensive
caching: aggressive
```

#### **Production Support**
```yaml
token_allocation: optimized
concurrency: high (up to 5 agents)
validation: critical_only
caching: minimal (fresh data priority)
```

### Quality Gates per Agent

#### **Frontend Agent**
- Accessibility compliance (WCAG 2.1 AA)
- Performance budgets (<3s load time)
- Mobile responsiveness validation
- Component reusability assessment

#### **Backend Agent**
- API response time (<200ms)
- Data consistency validation
- Error handling coverage
- Rate limiting effectiveness

#### **Crawler Agent**
- Data quality thresholds (>80% valid posts)
- Rate limit compliance (0 violations)
- Error recovery success rate (>95%)
- Duplicate detection accuracy (>98%)

#### **LLM Analyst Agent**
- Sentiment classification accuracy (>85%)
- Confidence calibration (±10% actual accuracy)
- Cost efficiency (tokens/analysis optimization)
- Cultural context recognition (American memes >90%)

---

## 🔧 Integration & Tools

### MCP Server Assignment
- **Context7**: All agents for documentation and patterns
- **Sequential**: Complex analysis and multi-step workflows
- **Magic**: Frontend Agent for UI component generation
- **Playwright**: QA Agent for E2E testing and validation

### Cross-Agent Communication
- **Shared Context**: Firebase as single source of truth
- **Event System**: Agent completion notifications
- **Quality Validation**: Cross-agent result verification
- **Error Handling**: Graceful degradation and handoff

### Monitoring & Metrics
- **Agent Performance**: Success rates, response times, resource usage
- **Quality Metrics**: Accuracy scores, user satisfaction, error rates
- **Cost Tracking**: Token usage, API calls, resource consumption
- **Business Impact**: Feature completion, bug resolution, user engagement

---

**🎯 Success Criteria**: Each agent must maintain >90% task completion rate with <5% error rate while staying within token budgets and delivering production-ready code that aligns with the "재미있는 투자 심리학 도구" vision of Human Indicator.
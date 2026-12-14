# Research Platform Plan Document

## Executive Summary

This document outlines a comprehensive plan for developing an AI-powered research platform that enables researchers to conduct detailed, precise event-floor research across multiple domains. The platform will leverage pre-configured AI agents with domain-specific guardrails, advanced reasoning capabilities (Aristotle’s thinking framework), and multi-format output generation including timelines, process maps, **mind maps**, and memory graphs.

The platform will also include a dedicated main-screen action for **Fact Verification / Explanation / Bifurcation**. Given a statement or a link to an article from the user, the platform will conduct in-depth validation, provide links from quality sources, and fact-check the material using Aristotle’s thinking framework. The output will include a claim-level verification report, explanations, bifurcation of claims into verified/unverified/contradicted/context-dependent branches, and a mind map of the claim structure.

---

## 1. Project Overview

### 1.1 Vision Statement
Create an intelligent research platform that democratizes access to high-quality, verified research by combining AI agents, domain expertise, and visual knowledge representation.

### 1.2 Core Objectives
- Enable precise, domain-specific research through guided agent configuration
- Provide visual, interactive representations of research findings
- Ensure source accuracy through multi-layer validation
- Support multiple AI backends (OpenAI, local LLMs, custom endpoints)
- **Enable users to submit a statement or article link for in-depth fact verification, explanation, and claim bifurcation**
- **Provide mind maps alongside process maps, timelines, and memory graphs**
- **Use Aristotle’s thinking framework for fact-checking, including dialectical reasoning, first principles, causal analysis, and multi-perspective review**

---

## 2. Functional Requirements

### 2.1 Domain Selection Module

**Top-Level Domains:**
- Science
- Art
- Commerce
- History
- Technology
- Philosophy
- Social Sciences
- Medicine
- Law
- Engineering
- *(Extensible for additional domains)*

**Subdomain Structure:**
- Each domain contains hierarchical subdomains
- Example: Science → Physics → Quantum Mechanics
- Users can select single or multiple domain/subdomain combinations

### 2.2 Main Screen Action Buttons

The main screen will provide two primary actions:

1. **Start Research**
   - Opens the domain/subdomain selection and research query flow
   - Used for exploratory, event-floor, and multi-source research

2. **Verify Statement / Article**
   - Accepts either:
     - A statement entered as text
     - A link to an article or document
   - Conducts fact verification, explanation, and bifurcation through in-depth validation
   - Provides links from quality sources
   - Uses Aristotle’s thinking framework for fact-checking
   - Produces a claim-level verification report and a mind map

**Fact Verification / Explanation / Bifurcation Definition:**
- **Fact Verification:** Validate claims against credible sources and cross-reference facts.
- **Explanation:** Explain what the statement/article means, its context, assumptions, and implications.
- **Bifurcation:** Decompose the input into branches such as:
  - Verified
  - Partially verified
  - Unverified
  - Contradicted
  - Context-dependent
  - Opinion/speculation
  - Outdated or temporally sensitive
- **In-Depth Validation:** Extract claims, classify claim types, score sources, cross-reference evidence, identify contradictions, and produce confidence levels.

### 2.3 Agent Configuration System

**Pre-calculated Agent Instructions (Agents.MD):**

| Component | Description |
|-----------|-------------|
| **Guardrails** | Domain-specific ethical boundaries and limitations |
| **Laws** | Regulatory and legal constraints for the subdomain |
| **Principles** | Foundational methodologies and best practices |
| **Domain Context** | Key terminology, historical context, current state |

**Core Agent Instructions:**

1. **Aristotle’s Thinking Framework**
   - Apply dialectical reasoning
   - Identify first principles
   - Examine causes (material, formal, efficient, final)
   - Consider multiple perspectives
   - **For fact verification: identify claim types, assumptions, counterarguments, and causal claims**

2. **Research Output Requirements**
   - Create comprehensive timeline
   - Generate process map
   - **Generate mind map**
   - Build memory/knowledge graph
   - Produce raw textual research with citations

3. **Source Validation Protocol**
   - Verify source credibility (1–100 scoring)
   - Cross-reference facts across multiple sources
   - Prioritize authoritative sources (without exclusive reliance on brand)
   - Discard low-quality sources
   - Maintain inline citation format

**Additional Recommended Instructions:**
- Identify knowledge gaps and limitations
- Flag contradictory information
- Suggest related research directions
- Include methodology transparency
- Note temporal relevance of findings
- **For fact verification: separate factual claims from opinions, predictions, and rhetorical statements**
- **For fact verification: provide claim-level verdicts and evidence links**

### 2.4 Query Interface

**Input Methods:**
- Text input field
- Voice transcription
- Search history quick-access
- **Statement input for fact verification**
- **Article URL input for fact verification**

**Pre-Search Configuration:**
- Agent selection (if multiple available)
- Model selection (OpenAI, local, custom endpoint)
- Tool configuration (web search, databases)
- Output format preferences
- **Fact verification depth: quick / standard / deep**
- **Claim granularity: sentence-level / paragraph-level / claim-level**
- **Include counterarguments and alternative interpretations**
- **Include source-quality links**

**Chat UI Elements:**
- Real-time agent thinking display
- Progress indicators
- Intermediate results preview
- Settings/configuration panel
- **Claim extraction preview for fact verification**
- **Verdict and confidence display**
- **Mind map preview panel**

### 2.5 Search & Research Engine

**Research Agent Workflow:**

```
Query Received
    ↓
Domain Context Loading
    ↓
Research Planning
    ↓
Iterative Search & Analysis
    ↓
Source Validation & Scoring
    ↓
Cross-referencing
    ↓
Output Generation
    ↓
Timeline + Process Map + Mind Map + Memory Graph
```

**Fact Verification Workflow:**

```
Statement or Article Link Received
    ↓
Fetch and Parse Article (if URL provided)
    ↓
Extract Claims and Claim Types
    ↓
Load Domain Context and Guardrails
    ↓
Aristotle-Based Claim Analysis
    ↓
Search Quality Sources
    ↓
Source Validation & Credibility Scoring
    ↓
Cross-reference and Contradiction Detection
    ↓
Bifurcate Claims into Verdict Branches
    ↓
Generate Explanation and Evidence Links
    ↓
Generate Verification Report + Mind Map
```

**Source Scoring System:**

| Factor | Weight | Description |
|--------|--------|-------------|
| Source Authority | 25% | Publisher reputation, domain expertise |
| Fact Verification | 30% | Cross-reference with other sources |
| Recency | 15% | Publication date relevance |
| Methodology | 20% | Research rigor, citations |
| Consistency | 10% | Agreement with verified facts |

### 2.6 Tool Integration

**Primary Web Search Tools (OpenCode-inspired):**
- SearXNG (privacy-focused meta-search)
- DuckDuckGo API
- Bing Custom Search
- Google Scholar (academic)
- ArXiv API (scientific)

**Additional Tools:**
- Web scraping capabilities
- PDF/document parsing
- **Article URL fetching and readability extraction**
- **Claim extraction and claim classification**
- **Fact-check database connectors**
- Database connectors (PubMed, IEEE, etc.)
- RSS/News feeds
- Academic database APIs

### 2.7 Output & Visualization

**Main Output Panel (Raw Text Format):**
- Comprehensive research narrative
- Inline citations with source links
- Source credibility scores displayed
- Highlighted key findings
- Methodology notes
- **For fact verification: claim-by-claim verdict table**
- **For fact verification: explanation of context, assumptions, and implications**
- **For fact verification: bifurcation summary**
- **For fact verification: quality-source links and confidence levels**

**Side Panel Visualizations:**

#### Timeline Component
- Interactive chronological display
- Event categorization (milestone, discovery, controversy)
- Zoom and filter capabilities
- Click-to-expand event details
- Temporal relationships visualization

#### Process Map
- Visual workflow of research methodology
- Decision points and branching logic
- Cause-effect relationships
- Interactive node exploration

#### Mind Map
- **Hierarchical/radial visualization of the research topic or fact-check claim structure**
- **Root node: original statement, article, or research question**
- **Branches: claims, sub-claims, evidence, counterarguments, context, verdicts**
- **Color-coded verdict branches for fact verification**
- **Interactive expand/collapse, zoom, and pan**
- **Click-to-explore source links and explanations**
- **Supports explanation structure and bifurcation visualization**

#### Memory Graph
- Knowledge graph representation
- Entity relationship mapping
- Concept clustering
- Interactive zoom and pan
- Click-to-explore connections
- Semantic similarity links

---

## 3. Technical Architecture

### 3.1 System Components

```
┌─────────────────────────────────────────────────────────────┐
│ Frontend (React/Next.js)                                    │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │Domain Select│ │ Chat UI     │ │ Visualization Panel     │ │
│ │             │ │             │ │ Timeline / Process Map  │ │
│ │             │ │             │ │ Mind Map / Memory Graph │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Main Screen Actions: Start Research | Verify Statement │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ API Gateway (FastAPI/Node)                                  │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │ Auth/Rate   │ │ Request     │ │ WebSocket Handler       │ │
│ │ Limiting    │ │ Router      │ │ (Real-time updates)     │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Agent Orchestration Layer                                   │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────────────────┐ │
│ │ Agent       │ │ Task Queue  │ │ Tool Registry           │ │
│ │ Manager     │ │ (Redis)     │ │ (Search, Parse, Verify) │ │
│ └─────────────┘ └─────────────┘ └─────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Fact Verification / Claim Analysis / Bifurcation Engine │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ LLM Providers   │ │ Search Tools    │ │ Data Stores     │
│ ┌───────────┐   │ │ ┌───────────┐   │ │ ┌───────────┐   │
│ │ OpenAI    │   │ │ │ SearXNG   │   │ │ │ PostgreSQL│   │
│ │ Anthropic │   │ │ │ DuckDuckGo│   │ │ │ Redis     │   │
│ │ Local LLM │   │ │ │ ArXiv     │   │ │ │ Vector DB │   │
│ │ Custom    │   │ │ │ Custom    │   │ │ │ S3/Blob   │   │
│ └───────────┘   │ │ └───────────┘   │ │ └───────────┘   │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### 3.2 Technology Stack Recommendations

| Layer | Technology Options |
|-------|-------------------|
| **Frontend** | React/Next.js, TailwindCSS, D3.js, React Flow |
| **Mind Map Visualization** | React Flow, D3.js, Markmap, Mermaid, custom radial tree |
| **Backend** | FastAPI (Python) or NestJS (Node) |
| **Agent Framework** | LangChain, CrewAI, or custom |
| **LLM Integration** | LiteLLM (multi-provider), Ollama (local) |
| **Search Tools** | SearXNG, LangChain tools, custom scrapers |
| **Article Parsing** | Readability.js, BeautifulSoup, Trafilatura |
| **Database** | PostgreSQL (relational), Redis (cache/queue) |
| **Vector Store** | Pinecone, Weaviate, or pgvector |
| **Visualization** | D3.js, React Flow, Vis.js |
| **Real-time** | WebSockets, Server-Sent Events |

### 3.3 Data Models

**Research Session:**
```json
{
  "id": "uuid",
  "user_id": "uuid",
  "mode": "research|fact_verification",
  "domains": ["science.physics.quantum"],
  "query": "string",
  "input_type": "text|statement|url",
  "input_url": "string|null",
  "status": "in_progress|completed|failed",
  "created_at": "timestamp",
  "outputs": {
    "raw_text": "string",
    "timeline": {},
    "process_map": {},
    "mind_map": {},
    "memory_graph": {},
    "verification_report": {}
  },
  "sources": [],
  "claims": [],
  "agent_config": {}
}
```

**Source Record:**
```json
{
  "id": "uuid",
  "url": "string",
  "title": "string",
  "credibility_score": 85,
  "validation_status": "verified|pending|rejected",
  "cross_references": ["uuid1", "uuid2"],
  "extracted_facts": [],
  "accessed_at": "timestamp"
}
```

**Claim Record:**
```json
{
  "id": "uuid",
  "session_id": "uuid",
  "claim_text": "string",
  "claim_type": "fact|opinion|prediction|causal|statistical|definition",
  "verdict": "verified|partially_verified|unverified|contradicted|context_dependent|opinion",
  "confidence": 0.0,
  "evidence_links": [],
  "counterarguments": [],
  "explanation": "string",
  "bifurcation_branch": "string"
}
```

---

## 4. User Flow

### 4.1 Primary Research Flow

```
1. User lands on platform
   ↓
2. Selects “Start Research”
   ↓
3. Select domain(s) and subdomain(s)
   ↓
4. System loads pre-calculated agent instructions
   ↓
5. User enters query (text or voice)
   ↓
6. User configures agent settings (optional)
   ↓
7. Agent begins research
   ↓
8. Real-time progress shown in chat UI
   ↓
9. Sources validated and scored
   ↓
10. Output generated:
    - Raw text with citations
    - Interactive timeline
    - Process map
    - Mind map
    - Memory graph
   ↓
11. User explores outputs interactively
   ↓
12. Session saved to history
```

### 4.2 Fact Verification / Explanation / Bifurcation Flow

```
1. User lands on platform
   ↓
2. Selects “Verify Statement / Article”
   ↓
3. User enters a statement or pastes an article link
   ↓
4. System fetches and parses article if a URL is provided
   ↓
5. System extracts claims and classifies claim types
   ↓
6. User configures verification depth and options (optional)
   ↓
7. Agent applies Aristotle’s thinking framework
   ↓
8. Agent searches quality sources and validates credibility
   ↓
9. Claims are cross-referenced and bifurcated
   ↓
10. Output generated:
    - Claim-level verification report
    - Explanation and context
    - Quality-source links
    - Bifurcation branches
    - Mind map of claims and evidence
    - Process map of verification methodology
   ↓
11. User explores verdicts and sources interactively
   ↓
12. Session saved to history
```

### 4.3 Search History Flow

- Display previous searches and fact-check sessions with timestamps
- Quick re-run with same parameters
- View past research outputs and verification reports
- Compare historical results
- Clear/delete history options

---

## 5. Domain-Specific Configuration

### 5.1 Example: Science → Physics → Quantum Mechanics

**Guardrails:**
- Distinguish between established theory and speculation
- Note experimental verification status
- Flag non-peer-reviewed sources
- Include uncertainty quantification

**Principles:**
- Mathematical rigor required
- Empirical evidence prioritization
- Reproducibility considerations
- Theoretical framework context

**Key Sources Priority:**
- Physical Review journals
- Nature Physics
- ArXiv (with peer-review flag)
- Nobel Prize documentation

**Fact Verification Additions:**
- Separate theoretical claims from experimental claims
- Flag interpretations vs. established results
- Require uncertainty and confidence notes

### 5.2 Example: Commerce → Finance → Cryptocurrency

**Guardrails:**
- Financial advice disclaimer required
- Regulatory jurisdiction awareness
- Risk disclosure mandatory
- No investment recommendations

**Principles:**
- Regulatory compliance focus
- Market data freshness critical
- Multiple exchange verification
- Security consideration emphasis

**Fact Verification Additions:**
- Flag time-sensitive market claims
- Require jurisdiction-aware regulatory verification
- Separate factual claims from investment opinions

---

## 6. Development Phases

### Phase 1: Foundation (Weeks 1–4)
- [ ] Project setup and architecture
- [ ] Basic UI framework
- [ ] Main screen action buttons: Start Research / Verify Statement
- [ ] Domain/subdomain selection module
- [ ] Pre-calculated agent instruction system
- [ ] Basic chat interface

### Phase 2: Core Research Engine (Weeks 5–8)
- [ ] LLM provider integration (OpenAI, local)
- [ ] Web search tool integration
- [ ] Source scoring system
- [ ] Agent orchestration
- [ ] Basic output generation
- [ ] Article URL fetching and parsing
- [ ] Claim extraction and claim classification
- [ ] Basic fact verification workflow

### Phase 3: Visualization (Weeks 9–12)
- [ ] Timeline component
- [ ] Process map visualization
- [ ] Mind map component
- [ ] Memory graph implementation
- [ ] Interactive exploration features
- [ ] Real-time progress display
- [ ] Verdict branch visualization for bifurcation

### Phase 4: Enhancement (Weeks 13–16)
- [ ] Voice transcription
- [ ] Search history
- [ ] Advanced settings/configuration
- [ ] Additional tool integrations
- [ ] Performance optimization
- [ ] Advanced fact-check report export
- [ ] Mind map export and sharing

### Phase 5: Polish & Testing (Weeks 17–20)
- [ ] Comprehensive testing
- [ ] Security audit
- [ ] Documentation
- [ ] Beta user feedback integration
- [ ] Production deployment

---

## 7. Non-Functional Requirements

### 7.1 Performance
- Query response initiation: < 2 seconds
- Source scoring: < 500ms per source
- Visualization rendering: < 3 seconds
- Fact verification initiation: < 3 seconds after input
- Mind map rendering: < 3 seconds
- Concurrent users: 100+ (initial)

### 7.2 Security
- API key encryption
- User authentication (OAuth 2.0)
- Rate limiting
- Input sanitization
- Audit logging
- Safe URL fetching and SSRF protection
- Prompt-injection defenses for article content

### 7.3 Scalability
- Horizontal scaling for agent workers
- Caching layer for repeated queries
- Async processing for long research tasks
- Separate workers for article parsing and claim extraction

### 7.4 Reliability
- Graceful degradation on tool failures
- Retry logic for transient errors
- Session persistence
- Automatic checkpointing
- Fallback source retrieval when primary search tools fail

---

## 8. Success Metrics

| Metric | Target |
|--------|--------|
| Research completion rate | > 95% |
| Source validation accuracy | > 90% |
| Fact verification accuracy | > 90% |
| Claim bifurcation completeness | > 90% |
| User satisfaction score | > 4.0/5.0 |
| Average research time | < 5 minutes |
| Visualization engagement | > 70% users interact |
| Mind map engagement | > 70% users interact |

---

## 9. Future Enhancements

1. **Collaborative Research** — Multiple users on same research session
2. **Custom Agent Creation** — User-defined agent instructions
3. **Research Templates** — Pre-configured research workflows
4. **Export Options** — PDF, Markdown, JSON exports
5. **API Access** — Programmatic research queries
6. **Mobile Application** — iOS/Android apps
7. **Advanced Analytics** — Research insights dashboard
8. **Knowledge Base Building** — Persistent personal knowledge graph
9. **Claim-Level Provenance** — Trace each claim to exact source passages
10. **Browser Extension** — Fact-check statements/articles directly from the browser
11. **Real-Time Fact Verification** — Stream verdicts as claims are extracted

---

## 10. Conclusion

This plan provides a comprehensive roadmap for building an AI-powered research platform that combines domain expertise, intelligent agents, and interactive visualizations. The modular architecture allows for iterative development and easy extension to additional domains and tools.

The platform’s key differentiators are:
- **Domain-specific guardrails** ensuring research quality
- **Aristotelian reasoning** for thorough analysis
- **Multi-format output** — text, timeline, process map, **mind map**, and memory graph
- **Source validation** with credibility scoring
- **Flexible AI backend** supporting multiple providers
- **Dedicated fact verification / explanation / bifurcation mode** for statements and article links
- **Claim-level validation with quality-source links and Aristotle-based fact-checking**

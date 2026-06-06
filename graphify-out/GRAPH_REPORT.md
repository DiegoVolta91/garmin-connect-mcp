# Graph Report - .  (2026-06-06)

## Corpus Check
- Corpus is ~13,839 words - fits in a single context window. You may not need a graph.

## Summary
- 309 nodes · 584 edges · 16 communities (12 shown, 4 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.82)
- Token cost: 2,100 input · 950 output

## Community Hubs (Navigation)
- [[_COMMUNITY_GarminClient Core Methods|GarminClient Core Methods]]
- [[_COMMUNITY_Authentication & OAuth Tokens|Authentication & OAuth Tokens]]
- [[_COMMUNITY_Package & Dependencies|Package & Dependencies]]
- [[_COMMUNITY_Health & Wellness Methods|Health & Wellness Methods]]
- [[_COMMUNITY_Project Architecture Docs|Project Architecture Docs]]
- [[_COMMUNITY_Auth Class Implementation|Auth Class Implementation]]
- [[_COMMUNITY_API Endpoints & DTOs|API Endpoints & DTOs]]
- [[_COMMUNITY_TypeScript Config|TypeScript Config]]
- [[_COMMUNITY_Write Operations DTOs|Write Operations DTOs]]
- [[_COMMUNITY_Device & Gear DTOs|Device & Gear DTOs]]
- [[_COMMUNITY_Test Utilities|Test Utilities]]
- [[_COMMUNITY_Git Workflow Commands|Git Workflow Commands]]

## God Nodes (most connected - your core abstractions)
1. `GarminClient` - 121 edges
2. `todayString()` - 26 edges
3. `GarminAuth` - 20 edges
4. `compilerOptions` - 15 edges
5. `garmin-connect-mcp README` - 11 edges
6. `Garmin Connect MCP Server` - 9 edges
7. `dateString` - 7 edges
8. `dateParamSchema` - 7 edges
9. `scripts` - 6 edges
10. `RequestOptions` - 4 edges

## Surprising Connections (you probably didn't know these)
- `garmin-connect-mcp README` --semantically_similar_to--> `Garmin Connect MCP Server`  [INFERRED] [semantically similar]
  README.md → CLAUDE.md
- `DTO Pattern: Explicit Type + Zod Schema` --conceptually_related_to--> `Activities Tools (12)`  [INFERRED]
  CLAUDE.md → README.md
- `registerTool Pattern for MCP Tools` --conceptually_related_to--> `Model Context Protocol (MCP)`  [INFERRED]
  CLAUDE.md → README.md
- `Garmin SSO + OAuth1/OAuth2 Auth Flow` --conceptually_related_to--> `MFA Interactive Setup Flow`  [INFERRED]
  CLAUDE.md → README.md
- `Technical Stack` --references--> `Model Context Protocol (MCP)`  [INFERRED]
  CLAUDE.md → README.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **DTO Type + Zod Schema + registerTool Integration Pattern** — claude_md_dto_pattern, claude_md_register_tool_pattern, readme_mcp_protocol [INFERRED 0.85]
- **OAuth1/OAuth2 Token Cache + Auto-Retry Auth Pattern** — claude_md_auth_flow, readme_mfa_setup, readme_python_garminconnect_ref [INFERRED 0.85]
- **61 Tools Across 7 Fitness/Health Categories** — readme_activities_tools, readme_daily_health_tools, readme_trends_tools, readme_sleep_tools, readme_body_composition_tools, readme_performance_training_tools, readme_profile_devices_tools [EXTRACTED 1.00]

## Communities (16 total, 4 thin omitted)

### Community 1 - "Authentication & OAuth Tokens"
Cohesion: 0.07
Nodes (38): OAuth1Token, OAuth2Token, OAuthConsumer, RequestOptions, TOKEN_DIR, UserProfile, DateParamDto, dateParamSchema (+30 more)

### Community 2 - "Package & Dependencies"
Cohesion: 0.06
Nodes (30): bin, garmin-connect-mcp, garmin-connect-mcp-setup, dependencies, axios, axios-cookiejar-support, @modelcontextprotocol/sdk, oauth-1.0a (+22 more)

### Community 4 - "Project Architecture Docs"
Cohesion: 0.14
Nodes (20): Garmin SSO + OAuth1/OAuth2 Auth Flow, Barrel Exports Pattern, Coding Rules (no comments, console.error, env vars), DTO Pattern: Explicit Type + Zod Schema, Garmin Connect MCP Server, Naming Conventions, Project Directory Structure, registerTool Pattern for MCP Tools (+12 more)

### Community 5 - "Auth Class Implementation"
Cohesion: 0.21
Nodes (4): GarminAuth, ask(), main(), rl

### Community 6 - "API Endpoints & DTOs"
Cohesion: 0.15
Nodes (13): dateString, AnalyzeRunningActivitiesDto, analyzeRunningActivitiesSchema, GetActivitiesByDateDto, getActivitiesByDateSchema, GetActivitiesDto, getActivitiesSchema, GetActivityDto (+5 more)

### Community 7 - "TypeScript Config"
Cohesion: 0.11
Nodes (18): compilerOptions, baseUrl, declaration, esModuleInterop, forceConsistentCasingInFileNames, module, moduleResolution, outDir (+10 more)

### Community 8 - "Write Operations DTOs"
Cohesion: 0.17
Nodes (14): AddWeighInDto, addWeighInSchema, CreateManualActivityDto, createManualActivitySchema, DeleteActivityDto, deleteActivitySchema, GearActivityDto, gearActivitySchema (+6 more)

### Community 9 - "Device & Gear DTOs"
Cohesion: 0.21
Nodes (11): GetDeviceSettingsDto, getDeviceSettingsSchema, GetDeviceSolarDto, getDeviceSolarSchema, GetGearActivitiesDto, getGearActivitiesSchema, GetGearStatsDto, getGearStatsSchema (+3 more)

## Knowledge Gaps
- **85 isolated node(s):** `name`, `version`, `description`, `type`, `garmin-connect-mcp` (+80 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `GarminClient` connect `GarminClient Core Methods` to `Authentication & OAuth Tokens`, `Health & Wellness Methods`, `Auth Class Implementation`, `API Endpoints & DTOs`, `Write Operations DTOs`, `Device & Gear DTOs`, `Date Range Data Methods`, `Test Utilities`, `Activities Tools`, `Date Chunking Utilities`?**
  _High betweenness centrality (0.385) - this node is a cross-community bridge._
- **Why does `GarminAuth` connect `Auth Class Implementation` to `GarminClient Core Methods`, `Authentication & OAuth Tokens`?**
  _High betweenness centrality (0.080) - this node is a cross-community bridge._
- **Why does `dateString` connect `API Endpoints & DTOs` to `Write Operations DTOs`, `Authentication & OAuth Tokens`, `Device & Gear DTOs`?**
  _High betweenness centrality (0.008) - this node is a cross-community bridge._
- **What connects `name`, `version`, `description` to the rest of the system?**
  _86 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `GarminClient Core Methods` be split into smaller, more focused modules?**
  _Cohesion score 0.058653846153846154 - nodes in this community are weakly interconnected._
- **Should `Authentication & OAuth Tokens` be split into smaller, more focused modules?**
  _Cohesion score 0.07142857142857142 - nodes in this community are weakly interconnected._
- **Should `Package & Dependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.06451612903225806 - nodes in this community are weakly interconnected._
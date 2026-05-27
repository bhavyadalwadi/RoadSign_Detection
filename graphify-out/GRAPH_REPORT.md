# Graph Report - RoadSign_Detection  (2026-05-26)

## Corpus Check
- 19 files · ~10,086 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 109 nodes · 90 edges · 19 communities (10 shown, 9 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `67ba1a66`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 10|Community 10]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 12|Community 12]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]

## God Nodes (most connected - your core abstractions)
1. `RoadSign_Detection Project Context` - 16 edges
2. `Primary App` - 15 edges
3. `RoadSign_Detection Architecture` - 14 edges
4. `RoadSign_Detection Workflows` - 10 edges
5. `RoadSign_Detection Coding Rules` - 9 edges
6. `RoadSign_Detection Onboarding` - 6 edges
7. `RoadSign_Detection` - 5 edges
8. `RoadSign_Detection Decision Log` - 3 edges
9. `What this repo does` - 1 edges
10. `Main files` - 1 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities (19 total, 9 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.33
Nodes (5): Main files, RoadSign_Detection, Start here, Status, What this repo does

### Community 2 - "Community 2"
Cohesion: 0.12
Nodes (16): Business Purpose, Critical Dependencies, Current Architecture Themes, Deployment Model, Environments, Important APIs, Important Databases, Important Queues / Events (+8 more)

### Community 3 - "Community 3"
Cohesion: 0.12
Nodes (15): Critical Workflows, Dangerous Code Paths, Databases Used, Dependencies, Failure Modes, Important Source Files, Inbound APIs, Known Technical Debt (+7 more)

### Community 4 - "Community 4"
Cohesion: 0.13
Nodes (14): Auth Flow, Caching Layers, Deployment Topology, End-to-End Request Flows, Event-Driven Architecture, Failover Behavior, Frontend / Backend Interaction, Observability Architecture (+6 more)

### Community 5 - "Community 5"
Cohesion: 0.18
Nodes (10): Debugging, Deployment, Feature Rollout, Incident Response, Local Development, Migrations, Observability Investigation, RoadSign_Detection Workflows (+2 more)

### Community 6 - "Community 6"
Cohesion: 0.2
Nodes (9): API Conventions, Architecture Patterns, Database / Migration Patterns, Error Handling / Logging, Naming / Structure, RoadSign_Detection Coding Rules, State Management, Testing Conventions (+1 more)

### Community 7 - "Community 7"
Cohesion: 0.29
Nodes (6): Critical Entrypoints, First Read, How To Start Reasoning, Local Run Baseline, Module Map, RoadSign_Detection Onboarding

### Community 8 - "Community 8"
Cohesion: 0.5
Nodes (3): Graphify-first repo discovery, Preserve repo separation, RoadSign_Detection Decision Log

### Community 9 - "Community 9"
Cohesion: 0.5
Nodes (3): Critical Entrypoints, Read First, Top-Level Modules

## Knowledge Gaps
- **82 isolated node(s):** `What this repo does`, `Main files`, `Status`, `Start here`, `Business Purpose` (+77 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What connects `What this repo does`, `Main files`, `Status` to the rest of the system?**
  _82 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.12 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.13 - nodes in this community are weakly interconnected._
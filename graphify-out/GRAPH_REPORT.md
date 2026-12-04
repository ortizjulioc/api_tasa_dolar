# Graph Report - api_tasa_dolar  (2026-12-04)

## Corpus Check
- 5 files · ~6,048 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 58 nodes · 56 edges · 12 communities (6 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9404f5cc`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- scripts
- dependencies
- package.json
- compilerOptions
- devDependencies
- scraper.ts
- axios
- cheerio
- cors
- dotenv
- express-rate-limit
- ts-node

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 9 edges
2. `scripts` - 4 edges
3. `axios` - 2 edges
4. `cheerio` - 2 edges
5. `cors` - 2 edges
6. `dotenv` - 2 edges
7. `express` - 2 edges
8. `express-rate-limit` - 2 edges
9. `ts-node` - 2 edges
10. `@types/cors` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (12 total, 6 thin omitted)

### Community 0 - "scripts"
Cohesion: 0.50
Nodes (4): scripts, build, dev, start

### Community 1 - "dependencies"
Cohesion: 0.67
Nodes (3): express, dependencies, express

### Community 2 - "package.json"
Cohesion: 0.25
Nodes (7): author, description, license, main, name, type, version

### Community 3 - "compilerOptions"
Cohesion: 0.17
Nodes (11): src/**/*, compilerOptions, esModuleInterop, module, moduleResolution, outDir, rootDir, skipLibCheck (+3 more)

### Community 4 - "devDependencies"
Cohesion: 0.18
Nodes (11): devDependencies, tsx, @types/cors, @types/express, @types/node, typescript, tsx, @types/cors (+3 more)

### Community 5 - "scraper.ts"
Cohesion: 0.29
Nodes (6): app, limiter, BankData, DolarData, fetchDolarData(), RawEntry

## Knowledge Gaps
- **36 isolated node(s):** `name`, `version`, `description`, `license`, `author` (+31 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `dependencies` connect `dependencies` to `package.json`, `axios`, `cheerio`, `cors`, `dotenv`, `express-rate-limit`, `ts-node`?**
  _High betweenness centrality (0.254) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `devDependencies` to `package.json`?**
  _High betweenness centrality (0.194) - this node is a cross-community bridge._
- **Why does `scripts` connect `scripts` to `package.json`?**
  _High betweenness centrality (0.066) - this node is a cross-community bridge._
- **What connects `name`, `version`, `description` to the rest of the system?**
  _36 weakly-connected nodes found - possible documentation gaps or missing edges._
---
name: most-important-details-for-fusefx-litedb
description: Project-specific implementation details, constraints and pitfalls for LiteDB.FUSE-fx, a FUSE-adjacent LiteDB fork/adaptation that is currently outside the active FUSE-fx core map. Use before changing files in this repository.
---

# Most important details for LiteDB.FUSE-fx

## Repository purpose

LiteDB.FUSE-fx is a FUSE-adjacent fork/adaptation around LiteDB, an embedded .NET NoSQL document database. The repository appears to contain the upstream LiteDB structure plus local FUSE positioning.

This repository is currently excluded from the active FUSE-fx core map. Do not use it to infer active FUSE-fx core architecture unless the current task explicitly targets this repository.

## Documentation layout

- Root `README.md` primarily documents upstream LiteDB behavior.
- Treat upstream documentation separately from any FUSE-specific adaptation work.

## Code structure

- `LiteDB.sln` is the solution entry point.
- Main library project: `LiteDB/LiteDB.csproj` targeting `net4.5`, `netstandard1.3`, and `netstandard2.0`.
- Additional projects include shell, tests, stress tests, benchmarks, and a console app.
- Important namespaces include `LiteDB` and `LiteDB.Engine`.
- Important public types include `LiteDatabase`, `BsonDocument`, `BsonValue`, `EntityMapper`, `BsonSerializer`, and engine/storage classes.

## Dependencies and contracts

- This repository should be treated primarily as an embedded database fork/adaptation.
- If FUSE-specific integration is introduced or changed, verify expectations against `FUSE-fx.RepositoryContract` and `FUSE-fx.ModelDescription`.
- Avoid assuming the repository follows newer FUSE-fx shared-project conventions.

## Known state and pitfalls

- This repository contains substantial upstream-derived code.
- Avoid broad style-only refactoring in upstream-derived code.
- Storage-engine changes are high risk and should be validated with targeted tests and benchmarks.
- Keep this repository out of active core assumptions unless the task explicitly asks for this database backend or adapter.

## Cross-repository map

Active FUSE-fx core repositories and clone URLs:

| Repository | Role | Clone URL |
| --- | --- | --- |
| `FUSE-fx.EntityAnnotations` | Attribute-based entity semantics for relations, lookup/principal/dependent roles, filterability, content, identity, and auto-value metadata. | `https://github.com/SmartStandards/FUSE-fx.EntityAnnotations.git` |
| `FUSE-fx.ModelDescription` | Schema DOM with `SchemaRoot`, `EntitySchema`, `FieldSchema`, `RelationSchema`, indexes, and known values. | `https://github.com/SmartStandards/FUSE-fx.ModelDescription.git` |
| `FUSE-fx.ModelReader` | Reflection reader that converts annotated .NET entity models into `FUSE-fx.ModelDescription` structures. | `https://github.com/SmartStandards/FUSE-fx.ModelReader.git` |
| `FUSE-fx.RepositoryContract` | Central repository contracts, typed/untyped repositories, query/filter objects, schema providers, data stores, and EF support. | `https://github.com/SmartStandards/FUSE-fx.RepositoryContract.git` |
| `FUSE-fx.DynDB-EF` | Entity Framework-backed FUSE repository implementation. | `https://github.com/SmartStandards/FUSE-fx.DynDB-EF.git` |
| `FUSE-fx.DynDB-JSONfs` | JSON filesystem-backed FUSE repository implementation with AFS integration. | `https://github.com/SmartStandards/FUSE-fx.DynDB-JSONfs` |
| `FUSE-fx.DynDB-XLS` | Excel/ClosedXML-backed FUSE repository implementation. | `https://github.com/SmartStandards/FUSE-fx.DynDB-XLS.git` |
| `FUSE-fx.WinForms` | Windows UI controls and presenters for browsing, querying, and editing repository-backed data. | `https://github.com/SmartStandards/FUSE-fx.WinForms.git` |
| `FUSE-fx.ModelDesigner` | Strategic model/schema designer tooling with .NET backend and React schema editor. | `https://github.com/SmartStandards/FUSE-fx.ModelDesigner.git` |

Currently excluded from the active core map: `FUSE-fx.DynDB-SQL`, `FUSE-fx.WordpressHost`, `json-flatfile-datastore.FUSE-fx`, and `LiteDB.FUSE-fx`. Those repositories may still have local skills, but they should not drive assumptions for active core development unless the current task is explicitly inside them.

When a task references another FUSE-fx package, first check whether the sibling repository exists locally, then read its repository-specific skill before inspecting README, docs, solution, and project files. If a referenced FUSE-fx repository is missing locally, suggest cloning it only when the missing source details are necessary for the task.

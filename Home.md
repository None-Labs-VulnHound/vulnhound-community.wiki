# Auto-Docs Project Report vv1.2.0 (v1.2.0)

> **Project Version**: `v1.2.0`
> **Target Branch**: `v1.2.0`
> **Last Updated**: 2026-11-14 03:20:48 UTC (UTC) / 2026-11-14 12:20:48 KST (KST)

## 🎯 1. Program Intent & Implementation Purpose
- **Design Intent**: Automated AI-driven documentation engine to eliminate manual documentation drift.
- **Implementation Purpose**: Automatically analyze codebase and git changes to publish user manuals and specs.

## 🚀 2. Implemented Features
- Dual Mode (CLI Pipeline & Stdio MCP Server)
- Incremental Wiki context reconciliation
- Deploy Mode A/B fallback support

## ⚡ 3. Practical Usage
- Run CLI: `go run main.go -lang en`
- Run MCP: `go run main.go --mcp-server`

## Overview
Repository Path: .

=== Project Files ===
.github/workflows/ci.yml
.github/workflows/release-auto-docs.yml
.gitignore
Dockerfile
LICENSE
README.md
action.yml
cmd/vulnhound/data/seed_cves.json
cmd/vulnhound/main.go
data/seed_cves.json
go.mod
pkg/advisor/gemma4.go
pkg/advisor/gemma4_test.go
pkg/ai/gemma.go
pkg/cwe/catalog.go
pkg/mcp/server.go
pkg/models/types.go
pkg/nvd/parser.go
pkg/rag/engine.go
pkg/rag/vector.go
pkg/secretops/dispatcher.go



## Changed Files
[.github/workflows/release-auto-docs.yml action.yml cmd/vulnhound/main.go]

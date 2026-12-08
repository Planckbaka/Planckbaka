# pi-go — project overview

[Back to profile](../README.md) · [返回中文主页](../README.zh-CN.md)

**Status:** private work in progress. The source stays private. This page is a scope note, not a public release.

**Go · Coding agents · Session management · Protocol compatibility**

pi-go is my private Go port of [pi](https://github.com/earendil-works/pi-mono), a terminal coding-agent harness. The source repository stays private; this page only records scope and engineering focus.

## Purpose

The project aims to make pi-style coding-agent workflows available through a Go CLI and Go client interfaces while preserving upstream behavior. This makes compatibility part of the implementation work: matching a feature name alone does not establish that requests, responses, session operations, or errors behave the same way.

## Implementation scope

| Area | Scope |
| --- | --- |
| CLI | Interactive text, print/JSON output, JSONL RPC, session continuation, and HTML export |
| Agent loop | Model interactions and the `read`, `write`, `edit`, and `bash` tools |
| Sessions | Persistent session trees and session operations |
| Go clients | JSONL RPC and the CBOR session protocol |
| Server library | CBOR session server interfaces; applications supply storage and a runtime |

The session server library is separate from a ready-to-run coding-agent server: a server CLI is not wired up yet.

## Compatibility and validation

Provider transports, session operations, and basic interactive commands have offline regression coverage. A compatibility ledger records evidence and known differences. The repository also provides test, race-test, vet, and broader quality-check commands.

These are distinct validation boundaries:

- **Offline regression:** checks behavior against local fixtures without model credentials.
- **Live-provider acceptance:** requires separate verification against a configured provider.
- **Upstream compatibility:** must be established for each supported interface and scenario.

This overview does not claim complete upstream parity, measured performance improvements, or production deployment. Public readers cannot independently inspect the private test suite yet.

## Current boundaries

- Extensions, package management, parts of the terminal UI, and cloud authentication remain incomplete.
- Linux and macOS are the current test targets; Windows compatibility is not claimed.
- Coding tools operate with the process's permissions. Tool integration is not an OS sandbox.
- Offline coverage does not establish the reliability of every real provider or authentication flow.

## Engineering focus

The project brings together protocol modeling, persistent state, tool execution, and compatibility testing. My focus is making implemented behavior and unfinished scope explicit enough to guide subsequent work and review.

The next useful public evidence would be a reproducible demo, a runnable source release, and links to the compatibility ledger and test results. Those artifacts are not available through this page yet.

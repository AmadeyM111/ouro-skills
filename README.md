# Agent skills

Minimal skill definitions for agents that work with configured MCP services.

## Included

- `pulse-people` — routes factual and analytical people-data requests through a configured Heimdall MCP tool and requires current tool evidence.

## Installation

Copy the required skill directory into the target runtime's skills directory. Configure MCP connectivity, authentication, authorization, data access, audit, and retention in the runtime and source services; they are intentionally not stored here.

## Repository contents

Each skill directory contains only its `SKILL.md`. This repository contains no credentials, endpoints, production data, personal data, model schemas, logs, fixtures, or environment-specific configuration.

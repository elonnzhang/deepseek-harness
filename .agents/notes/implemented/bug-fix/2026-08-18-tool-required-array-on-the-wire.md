# Agent Note: Adapters send an array-valued tool `required`

Status: implemented

English | [中文](2026-08-18-tool-required-array-on-the-wire.zh.md)

## Problem

DeepSeek's function-schema validator dereferences an absent `required` key as null and rejects the request with `null is not of type 'array'`, so any tool whose parameter schema declares no required properties fails the whole call — not just that tool. `parameterSchemaSpecToJsonSchema` omits `required` when no property carries `required: true`, which is every tool with no mandatory argument; the pinned ACP tool-schema snapshots show `get_goal`, `job_list`, `list_agents`, `cordis_inspect_list`, `cordis_inspect_self`, `terminal_list`, and `session_trace` in that state. A profile mounting any one of them cannot reach the model at all.

## Decision

Both adapters that can reach a DeepSeek endpoint normalize tool parameters as they serialize: `dsh-llm-deepseek`'s `requestWithMessages`, shared by the text-only and image-capable entry points, and `dsh-llm-pi-ai`'s `toolsOf` send `required: []` when the harness schema carries no array-valued `required`, and pass a declared array through untouched. `required: []` and an omitted `required` are equivalent JSON Schema, so no tool's argument validation changes; only the bytes on the wire do.

The normalization is unconditional per adapter rather than per route. pi-ai's catalog routes `deepseek` alongside OpenAI and Anthropic, and an OpenAI-compatible `api` repoint can put a DeepSeek-compatible gateway behind any provider id, so a route-conditional rule would have no reliable discriminator.

## Alternatives considered

**Default `required: []` in `parameterSchemaSpecToJsonSchema`.** Rejected because it promotes one provider's validator defect into the canonical tool-schema format that every adapter, session-log request header, and generated catalog carries, against the rule that provider-specific behavior stays in the provider. It also misses the tools it would need to cover: MCP, subagent, and skill-supplied schemas never pass through `defineTool`, and the adapter must normalize them anyway.

**Declare the requiredness at each affected tool.** Rejected because the author-facing parameter DSL expresses requiredness only as a per-property `required: true` annotation, so a tool with no arguments has nothing to annotate, and every future tool without a mandatory argument would reintroduce the 400.

**Extract one shared normalizer into `dsh-llm`.** Rejected for now because it would place a provider-validator workaround in the provider-neutral Service Definition, and the duplicate is three lines in the only two adapters that reach DeepSeek. A third adapter with the same constraint is the trigger to extract.

**Send `required` listing every declared property, as OpenAI strict function calling wants.** Rejected because it changes tool semantics: optional arguments would become mandatory for the model, and tools would reject calls the harness accepts.

## Consequences

Model-visible tool schemas gain a `required: []` that the session log does not store, because the adapter derives it deterministically from the logged schema — the same relationship every other wire detail has, so model-visible input stays reconstructable from the log. The pinned ACP tool-schema snapshots record the pre-serialization harness schemas and are unchanged.

Unit tests in both adapters pin the defaulting and the pass-through of a declared array. No real-API test asserts that DeepSeek accepts a `required: []` tool, so the constraint that motivated the change is not itself covered; an e2e assertion over a no-argument tool would close that gap.

<div align="center">

# Zenvara

### Describe the automation. Zenvara builds it.

**62 connectors · 54 MCP tools · one calm system**

[Website](https://zenvara.ai) · [Documentation](https://docs.zenvara.ai) · [Releases](https://github.com/zenvara-platform/server/releases)

</div>

---

Zenvara is an AI-native automation platform. Tell the chat what you want automated and it writes the pipeline, or write it yourself as YAML. Either way it is compiled and checked before anything runs, and it rolls back its own writes if a step fails. It ships as a single binary for your own servers, or runs on Zenvara Cloud.

If it has an API, a database, files, a queue or a mailbox, Zenvara can automate it: 62 native connectors, plus discovery that turns any OpenAPI, WSDL or GraphQL spec into callable actions without writing code.

## What sets it apart

- **AI agents that work as a team.** Several agents share a chat room, work in parallel, message each other and wait for each other's answers. People can edit the same flow with them, live.
- **Your passwords stay yours.** When an agent needs a credential, it sends a one-time link. You type the secret in your own browser, and it never reaches the transcript, the model or a log.
- **AI that costs nothing at run time.** The AI drafts the flow; the published flow runs as a checked pipeline with no tokens per run. While you build, the assistant starts on the cheapest model and only escalates when it has to. Or keep everything local with Ollama, LM Studio, vLLM or llama.cpp.
- **Managed like software.** Tests for your flows, branches, promotion, revert, backups and a full audit trail.
- **54 MCP tools over the whole platform.** Connect Claude or any MCP client and an agent can build, run, inspect and fix flows, not just trigger them.

## Repositories

| Repository | What is in it |
|---|---|
| [server](https://github.com/zenvara-platform/server) | Releases, installers and issue tracker for the Zenvara server |
| [examples](https://github.com/zenvara-platform/examples) | Working flows, folios, skills and templates, each with a plain-language note (MIT) |
| [sdk](https://github.com/zenvara-platform/sdk) | Build your own connectors in F# or C# (MIT) |
| [cli](https://github.com/zenvara-platform/cli) | `zen`, the command-line tool to install, run and operate Zenvara |

## How it compares

We publish the comparisons ourselves, including the rows where the other tool wins: [n8n](https://zenvara.ai/compare/n8n) · [Apache Airflow](https://zenvara.ai/compare/airflow) · [Kestra](https://zenvara.ai/compare/kestra) · [MuleSoft](https://zenvara.ai/compare/mulesoft) · [Make](https://zenvara.ai/compare/make)

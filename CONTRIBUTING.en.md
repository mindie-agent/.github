# Contributing to MindIE-Agent

[中文](CONTRIBUTING.md)

> [!IMPORTANT]
> **MindIE-Agent has migrated to GitCode**: 👉 **[https://gitcode.com/Ascend/MindIE-Agent](https://gitcode.com/Ascend/MindIE-Agent)**
>
> Please file all Issues and Pull Requests for MindIE-Agent core runtime modules, host plugins, Ascend knowledge corpora, installer scripts, and documentation on GitCode. On GitHub, [`mindie-agent/mindie-agent`](https://github.com/mindie-agent/mindie-agent) is an automated read-only mirror and does not accept PR merges directly.

## Where to File Issues & PRs

| What You Are Working On | Target Repository |
|---|---|
| MindIE-Agent core runtime, CLI/MCP tools (`remote-dev`/`coordinator`/`knowledge`/`profiler`/`sim`/`debugger`/`diagnostics`/`npu-top`/`harness`), 8 native host plugins, Ascend knowledge corpora, installers, and architecture docs | **[`Ascend/MindIE-Agent` (GitCode)](https://gitcode.com/Ascend/MindIE-Agent)** |
| Live NPU benchmark suite, behavioral task oracles, and evaluation runner | [`mindie-agent/mindie-bench` (GitHub)](https://github.com/mindie-agent/mindie-bench) |
| Community catalogue of standalone Agent Skills for Ascend engineering | [`mindie-agent/awesome-mindie-skills` (GitHub)](https://github.com/mindie-agent/awesome-mindie-skills) |
| Local multi-task workspace scaffold for `vllm` and `vllm-ascend` | [`mindie-agent/vllm-ascend-workspace` (GitHub)](https://github.com/mindie-agent/vllm-ascend-workspace) |

## Core Contribution Guidelines

1. **Contribute on GitCode**: See **[`Ascend/MindIE-Agent/CONTRIBUTING.en.md`](https://gitcode.com/Ascend/MindIE-Agent/blob/master/CONTRIBUTING.en.md)** for full development setup and CI gate requirements.
2. **Strict Privacy & Redaction**: Never include secrets, tokens, private IPs, SSH `user@host` strings, local home paths, or raw unredacted transcripts in public commits, knowledge units, or Issue/PR descriptions.
3. **Keep PRs Focused & Verifiable**: Focus each PR on a single concern and describe the motivation, behavior change, and how you tested it.
4. **Respect the User's Environment**: Never modify unrelated user skills, plugins, MCP configurations, or business source checkouts.

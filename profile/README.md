<p align="center">
  <img src="https://raw.githubusercontent.com/mindie-agent/mindie-agent/main/assets/brand/mindie-agent-logo.png" alt="MindIE-Agent logo" width="128" height="128">
</p>

<h1 align="center">MindIE-Agent</h1>

<p align="center">
  <b>面向华为昇腾 NPU 的 Agent 原生 AI 基础设施工程平台</b><br/>
  <i>The Agent-Native AI Infrastructure Platform for Huawei Ascend NPU.</i>
</p>

> [!IMPORTANT]
> **项目整体迁移公告 / Project Migration Notice**
>
> **MindIE-Agent 整个项目已正式迁移并整合至 GitCode 官方单仓**：👉 **[https://gitcode.com/Ascend/MindIE-Agent](https://gitcode.com/Ascend/MindIE-Agent)**
>
> **The MindIE-Agent project has officially migrated and consolidated into a unified repository on GitCode**: 👉 **[https://gitcode.com/Ascend/MindIE-Agent](https://gitcode.com/Ascend/MindIE-Agent)**
>
> - **开发、Issue、PR 与 Release 发布**：请全部前往 **[Ascend/MindIE-Agent (GitCode)](https://gitcode.com/Ascend/MindIE-Agent)**。
> - **GitHub 主仓镜像**：[`mindie-agent/mindie-agent`](https://github.com/mindie-agent/mindie-agent) 已切换为 GitCode `master` 分支的**定时自动只读镜像**（原 v0.1.x 多仓总入口历史归档在 [`archive/v0.1`](https://github.com/mindie-agent/mindie-agent/tree/archive/v0.1) 分支）。
> - **历史多仓整合**：原 v0.1.x 拆分的运行时组件、8 款宿主插件及 9 大领域知识语料仓已全部整合进 GitCode 单仓，原 GitHub 组件仓已隐藏归档为 Private。

<p align="center">
  <a href="https://gitcode.com/Ascend/MindIE-Agent"><img src="https://img.shields.io/badge/Primary_Repo-GitCode_Ascend%2FMindIE--Agent-E63946?style=flat-square" alt="GitCode Primary Repo"></a>
  <a href="https://github.com/mindie-agent/mindie-agent"><img src="https://img.shields.io/badge/GitHub-Auto_Mirror-24292F?style=flat-square" alt="GitHub Auto Mirror"></a>
  <a href="https://gitcode.com/Ascend/MindIE-Agent/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-MulanPSL--2.0-2563EB?style=flat-square" alt="License MulanPSL-2.0"></a>
  <a href="https://gitcode.com/Ascend/MindIE-Agent/blob/master/docs/architecture.md"><img src="https://img.shields.io/badge/Ascend_NPU-910B_(A2)_%7C_910C_(A3)_%7C_950DT_(A5)-C7000B?style=flat-square" alt="Ascend NPU"></a>
</p>

<p align="center">
  <a href="https://gitcode.com/Ascend/MindIE-Agent"><b>🚀 前往 GitCode 主仓 (Primary Home)</b></a> ·
  <a href="https://github.com/mindie-agent/mindie-agent"><b>🪞 GitHub 自动镜像 (Mirror)</b></a> ·
  <a href="https://gitcode.com/Ascend/MindIE-Agent/issues"><b>💬 提交 Issue</b></a> ·
  <a href="https://github.com/mindie-agent/mindie-bench"><b>🧪 MindIE Bench</b></a> ·
  <a href="https://github.com/mindie-agent/awesome-mindie-skills"><b>🧰 Awesome MindIE Skills</b></a> ·
  <a href="https://github.com/mindie-agent/vllm-ascend-workspace"><b>🗂️ vLLM-Ascend Workspace</b></a>
</p>

---

## ⚡ 30 秒快速上手 / 30s Quickstart

打开你正在使用的 **Claude Code**、**OpenAI Codex CLI**、**Google Antigravity**、**Kimi CLI**、**OpenCode**、**DSH**、**WorkBuddy** 或 **OMP**，直接发送：

```text
帮我安装并配置 MindIE-Agent（https://gitcode.com/Ascend/MindIE-Agent），自动接入当前客户端并运行一次 mindie doctor 环境体检。
```

*(English: `Please install and configure MindIE-Agent from https://gitcode.com/Ascend/MindIE-Agent for my current client and run mindie doctor.`)*

或者通过命令行一键安装（详见 [GitCode 主仓 README](https://gitcode.com/Ascend/MindIE-Agent#quickstart)）：

```bash
curl -fsSL https://gitcode.com/Ascend/MindIE-Agent/releases/latest/download/install.sh -o install.sh
sh install.sh --host auto
```

---

## 🗺️ 仓库导航 / Repository Map

| 仓库 / Repository | 平台 / Host | 定位与说明 / Role & Status |
|---|---|---|
| **[`Ascend/MindIE-Agent`](https://gitcode.com/Ascend/MindIE-Agent)** | **GitCode（官方主仓 / Primary）** | **统一单仓（Monorepo）**：包含全部核心组件（`remote-dev`、`coordinator`、`knowledge`、`profiler`、`sim`、`debugger`、`diagnostics`、`npu-top`、`harness`）、8 大原生客户端插件与 535 单元昇腾领域知识语料。所有开发、Issue、PR 与 Release 均在此进行。 |
| [`mindie-agent/mindie-agent`](https://github.com/mindie-agent/mindie-agent) | GitHub（自动镜像 / Mirror） | GitCode `Ascend/MindIE-Agent` `master` 分支的定时自动只读镜像；原 v0.1.x 多仓历史保留在 [`archive/v0.1`](https://github.com/mindie-agent/mindie-agent/tree/archive/v0.1) 分支。 |
| [`mindie-agent/mindie-bench`](https://github.com/mindie-agent/mindie-bench) | GitHub（公开配套 / Companion） | 真机基准与行为级评测框架（Live NPU behavioral benchmark suite & runner）。 |
| [`mindie-agent/awesome-mindie-skills`](https://github.com/mindie-agent/awesome-mindie-skills) | GitHub（公开配套 / Companion） | 昇腾 AI Infra 精选 Agent Skills 目录（`vLLM-Ascend` / `AscendC` / `Triton`）。 |
| [`mindie-agent/vllm-ascend-workspace`](https://github.com/mindie-agent/vllm-ascend-workspace) | GitHub（公开配套 / Companion） | `vllm` + `vllm-ascend` 本地多任务 Git Worktree 开发与测试脚手架。 |

> **说明 / Note**：原 v0.1.x 拆分的 26 个独立组件、插件与知识语料仓已全部整合进 **[`Ascend/MindIE-Agent`](https://gitcode.com/Ascend/MindIE-Agent)**，对应历史 GitHub 仓库已转为私有归档。

# 参与贡献（Contributing to MindIE-Agent）

[English](CONTRIBUTING.en.md)

> [!IMPORTANT]
> **MindIE-Agent 主仓库已迁移至 GitCode**：👉 **[https://gitcode.com/Ascend/MindIE-Agent](https://gitcode.com/Ascend/MindIE-Agent)**
>
> 请将所有 MindIE-Agent 核心代码、宿主插件、知识语料、架构文档的 Issue 与 Pull Request 直接提交至 GitCode 官方主仓。GitHub 的 [`mindie-agent/mindie-agent`](https://github.com/mindie-agent/mindie-agent) 仅作为只读自动镜像，不直接合入 PR。

## 仓库职责速查表

| 你想贡献或修改的内容 | 请提交到该仓库 |
|---|---|
| MindIE-Agent 核心运行时、CLI/MCP 工具（`remote-dev`/`coordinator`/`knowledge`/`profiler`/`sim`/`debugger`/`diagnostics`/`npu-top`/`harness`）、8 款宿主插件、昇腾领域知识语料、安装脚本与架构文档 | **[`Ascend/MindIE-Agent` (GitCode)](https://gitcode.com/Ascend/MindIE-Agent)** |
| 真机基准套件、行为级判分器（Oracle）与评测运行器 | [`mindie-agent/mindie-bench` (GitHub)](https://github.com/mindie-agent/mindie-bench) |
| 昇腾 AI Infra 独立 Agent Skills 精选目录 | [`mindie-agent/awesome-mindie-skills` (GitHub)](https://github.com/mindie-agent/awesome-mindie-skills) |
| `vllm` / `vllm-ascend` 本地多任务开发工作区脚手架 | [`mindie-agent/vllm-ascend-workspace` (GitHub)](https://github.com/mindie-agent/vllm-ascend-workspace) |

## 提交贡献的基本准则

1. **优先前往 GitCode 主仓提交**：完整贡献流程与 CI 门禁详见 **[`Ascend/MindIE-Agent/CONTRIBUTING.md`](https://gitcode.com/Ascend/MindIE-Agent/blob/master/CONTRIBUTING.md)**。
2. **严守隐私脱敏红线**：任何公开提交、知识单元、测试样例或 Issue/PR 描述中，严禁包含密钥、Token、内网 IP、SSH 用户名/主机名、个人主目录路径或未脱敏的原始会话记录。
3. **小步快跑，职责单一**：每个 PR 聚焦解决一个具体问题，并写明背景、改动点与验证方式。
4. **尊重用户本地环境**：绝不篡改用户无关的全局配置、其他插件、MCP 服务或业务源码仓库。

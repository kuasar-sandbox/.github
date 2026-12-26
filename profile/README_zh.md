[English](https://github.com/kuasar-sandbox/.github/blob/main/profile/README.md) | [简体中文](https://github.com/kuasar-sandbox/.github/blob/main/profile/README_zh.md)

# Kuasar Sandbox

**面向有状态 AI Agent 的自托管 MicroVM 沙箱。**

在自己的 Linux 基础设施上，通过具有独立 Guest 内核的 MicroVM 执行 Agent 生成的代码。使用内存快照暂停、恢复沙箱时保留进程内存和文件，复用模板，并按需加载镜像与快照数据。支持 E2B Python SDK，可部署在单节点或多节点集群，也适用于 Serverless 和强化学习工作负载。

[**用 Docker 快速体验**](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/quickstart_zh.md) · [**E2B SDK 示例**](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/sandboxes_zh.md) · [运行 Workbench E2B 演示](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/test/demo/DEMO_zh.md) · [稳定版发布](https://github.com/kuasar-sandbox/kuasar-sandbox/releases/latest)

**[v0.4.0](https://github.com/kuasar-sandbox/kuasar-sandbox/releases/tag/release-v0.4.0)：** 单节点部署的 Live Export 支持在远程 Checkpoint 尚未完整复制时启动沙箱。目标端完成本地化前应保持源端可用，适用范围及升级要求详见发布说明。

- 在 Agent 多轮任务之间保留状态，包括进程内存及可写磁盘状态。
- 从可复用的只读模板创建独立沙箱，按需加载数据。
- 在自己的基础设施上管理节点资源、网络隔离及出入口。

Docker 快速体验可在具备 KVM 的 Linux 主机上运行真实 MicroVM；SDK 访问需要配置服务。如果项目对你有帮助，欢迎给[主仓点个 Star](https://github.com/kuasar-sandbox/kuasar-sandbox)，关注后续进展。

## 从这里开始

- [项目总览与源码工作区](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/README_zh.md)
- [系统架构](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/architecture_zh.md)
- [部署](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/deployment_zh.md)与[性能测量方法](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/performance_zh.md)
- [使用问题与设计讨论](https://github.com/kuasar-sandbox/kuasar-sandbox/discussions)
- [私密安全报告](https://github.com/kuasar-sandbox/kuasar-sandbox/security)

## 仓库

| 仓库 | 职责 |
| --- | --- |
| [kuasar-sandbox](https://github.com/kuasar-sandbox/kuasar-sandbox) | 项目入口、系统设计、跨组件验证、演示和聚合发布 |
| [orchestrator](https://github.com/kuasar-sandbox/orchestrator) | 兼容 E2B 的节点服务与多节点控制面 |
| [sandboxer](https://github.com/kuasar-sandbox/sandboxer) | MicroVM 生命周期、快照与恢复、Guest 控制和按需数据加载 |
| [accelerator](https://github.com/kuasar-sandbox/accelerator) | 数据访问、存储、加密、内容组织和缓存基础设施 |
| [connector](https://github.com/kuasar-sandbox/connector) | 高密 eBPF 网络、隔离和沙箱级网络身份 |
| [guest-runtime](https://github.com/kuasar-sandbox/guest-runtime) | Guest 内核、Runtime Bundle 和镜像构建工具 |

五个组件仓保持松耦合：它们共同构成完整的 Kuasar Sandbox 平台，同时保留独立的构建、部署、发布和演进路径。

## 参与贡献

请先阅读[组织贡献指南（英文）](https://github.com/kuasar-sandbox/.github/blob/main/CONTRIBUTING.md)。选择实际拥有变更的仓库，保持 PR 聚焦；变更跨越仓库边界时，互相链接 companion PR。

安全漏洞不得通过公开 Issue 报告，请遵循[安全策略](https://github.com/kuasar-sandbox/kuasar-sandbox/security/policy)。

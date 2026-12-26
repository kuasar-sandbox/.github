[English](https://github.com/kuasar-sandbox/.github/blob/main/profile/README.md) | [简体中文](https://github.com/kuasar-sandbox/.github/blob/main/profile/README_zh.md)

# Kuasar Sandbox

**Self-hosted MicroVM sandboxes for stateful AI agents.**

Run agent-generated code in independent Guest kernels on your own Linux infrastructure. Keep an agent's process memory and files across pause/resume with memory snapshots, reuse templates and load image and snapshot data on demand. Kuasar Sandbox supports the E2B Python SDK, single-node or multi-node deployment, and also serves serverless and reinforcement-learning workloads.

[**Get started with Docker**](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/quickstart.md) · [**E2B SDK examples**](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/sandboxes.md) · [Run the Workbench E2B demo](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/test/demo/DEMO.md) · [Stable releases](https://github.com/kuasar-sandbox/kuasar-sandbox/releases/latest)

**[v0.4.0](https://github.com/kuasar-sandbox/kuasar-sandbox/releases/tag/release-v0.4.0):** Live Export on standalone nodes can start a sandbox from a remote checkpoint before the entire copy arrives. Keep the source available until the intended consumers finish localizing; see the release notes for scope and upgrade requirements.

- Preserve agent state between turns, including process memory and writable disk state.
- Start independent sandboxes from reusable read-only templates, loading data as needed.
- Manage node resources, network isolation, ingress and egress on your own infrastructure.

The Docker Quick Start runs a real MicroVM on a Linux host with KVM; SDK access requires a configured service. If Kuasar Sandbox is useful to your work, [star the main repository](https://github.com/kuasar-sandbox/kuasar-sandbox) to follow its development.

## Start here

- [Project overview and source workspace](https://github.com/kuasar-sandbox/kuasar-sandbox)
- [Architecture](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/architecture.md)
- [Deployment](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/deployment.md) and [performance methodology](https://github.com/kuasar-sandbox/kuasar-sandbox/blob/main/docs/performance.md)
- [Questions and design discussions](https://github.com/kuasar-sandbox/kuasar-sandbox/discussions)
- [Private security reporting](https://github.com/kuasar-sandbox/kuasar-sandbox/security)

## Repositories

| Repository | Responsibility |
| --- | --- |
| [kuasar-sandbox](https://github.com/kuasar-sandbox/kuasar-sandbox) | Project entry point, system design, cross-component validation, demos, and aggregate releases |
| [orchestrator](https://github.com/kuasar-sandbox/orchestrator) | E2B-compatible node service and multi-node control plane |
| [sandboxer](https://github.com/kuasar-sandbox/sandboxer) | MicroVM lifecycle, snapshot and restore, guest control, and on-demand data loading |
| [accelerator](https://github.com/kuasar-sandbox/accelerator) | Data access, storage, encryption, content organization, and cache infrastructure |
| [connector](https://github.com/kuasar-sandbox/connector) | High-density eBPF networking, isolation, and sandbox-level network identity |
| [guest-runtime](https://github.com/kuasar-sandbox/guest-runtime) | Guest kernel, runtime bundle, and image-building tools |

The five component repositories are loosely coupled: they form the complete Kuasar Sandbox platform together, while retaining independent build, deployment, release, and evolution paths.

## Contributing

Start with the [organization contribution guide](https://github.com/kuasar-sandbox/.github/blob/main/CONTRIBUTING.md). Choose the repository that owns the change, keep pull requests focused, and link companion pull requests when a change crosses repository boundaries.

Security vulnerabilities must not be reported in public issues. Follow the [security policy](https://github.com/kuasar-sandbox/kuasar-sandbox/security/policy) instead.

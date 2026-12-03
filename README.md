# mg-director

独立 AI MG 动画导演系统。当前交付 D0 架构设计，面向全文语义理解、连续视觉叙事、版本化导演数据和实际画面验收。日常生产以数据创作为主。

本轮仅提交设计文档，生产入口、IR Schema、安装器及渲染流水线均待后续阶段实现。

## 阅读入口

- [架构与语义导演流程](docs/architecture.md)
- [真实依赖审计与接口设计](docs/integration.md)
- [导演中间数据契约](docs/director-ir.md)
- [Luna 生产、重复管理与画面验收](docs/production.md)
- [D0–D5 实施计划、退出条件与风险](docs/roadmap.md)

首次评审建议先读接口审计，再审阅架构与 IR。所有外部协议结论绑定固定 commit，开放 PR 的能力保留候选状态。当前尚未完成本项目的跨仓库运行联调。

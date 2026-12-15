---
name: precise-edit
description: "已并入 /trusted-change。保留为手动兼容入口：只执行改码过程中的范围与边界约束。"
argument-hint: "[任务]"
disable-model-invocation: true
---

# /precise-edit 已并入 /trusted-change

本技能不再单独维护流程。代码改动的完整流程（契约、实现、独立审查、证据交付）见 `trusted-change`。

启用本技能时，只执行 `trusted-change` 阶段二的约束：

- 只改已声明范围，越界先停并说明。
- 小步推进，不顺手重构、不顺手格式化。
- 不修改既有测试预期来跑绿。
- 发现前提不成立，停下反馈，不自行换方案。
- 改动完成后走 `trusted-change` 阶段三与阶段四。

推荐直接使用 `/trusted-change`。

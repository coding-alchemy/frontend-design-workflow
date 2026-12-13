# frontend-design-workflow

面向模型的前端设计 Skill，支持已有页面优化、新页面设计、参考图风格迁移、只读评估，以及使用记录回顾。页面运行、操作和验证取决于宿主工具与任务授权。

## 使用方式

让模型读取 [SKILL.md](skills/frontend-design-workflow/SKILL.md)，说明要处理的页面、目标、保留约束和允许的操作。

> 读取 `skills/frontend-design-workflow/SKILL.md`。优化订单列表的名称与金额层级，保留品牌、技术栈和现有筛选功能，完成后走通筛选。

独立使用时，完整复制 `skills/frontend-design-workflow/`，包含参考和许可，再让模型读取副本的 `SKILL.md`。

## 文档

- [使用文档](docs/frontend-design-workflow-usage.md)涵盖复制步骤、请求示例、验收方式和反馈权限。
- [项目实现文档](docs/frontend-design-workflow-implementation.md)说明整个项目的架构、页面工作流、反馈与来源管理，附录保留历史需求和设计。
- [页面改善与结果验证](docs/frontend-design-workflow-implementation.md#10-页面改善与结果验证)记录了订单页对照和纸灯页实测。[此前的审批与验收](docs/frontend-design-workflow-implementation.md#11-审批实施与验收记录)可在附录查阅。产品变化见[变更记录](CHANGELOG.md)。

历史验收覆盖 Chrome 中代表订单页的视觉对照、窄屏、关键操作和多页订单 PDF。跨浏览器表现、实体打印、真人效率与偏好仍待验证。

## 来源与许可

项目自有内容采用 Apache 2.0。第三方材料沿用各自的许可和通知。 [项目许可](LICENSE) · [来源清单](SOURCES.md) · [随包归属](skills/frontend-design-workflow/licenses/ATTRIBUTION.md)

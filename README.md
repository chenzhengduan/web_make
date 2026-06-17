# web_make

`web_make` 是一个组件功能演示平台，用来沉淀、验证和展示不同技术栈下的功能组件。

这个项目的初心不是做一个普通文档站，而是做一个可以真实运行的功能实验台：

- 按功能分类组织 Demo，方便查找和复用
- 支持 React、Vue 等不同技术栈混合展示
- 每个功能 Demo 都能独立维护、独立演示
- 最终作为一套静态站统一部署

第一阶段采用 **React 主平台 + 多 Demo App + 一套静态部署** 的方案。React 负责目录、分类、路由和统一展示；Vue 等其他技术栈的 Demo 作为独立应用构建，并通过 iframe 嵌入主平台。

## 文档

- [项目初心](docs/vision.md)
- [组件功能演示平台设计](docs/superpowers/specs/2026-06-17-component-demo-platform-design.md)

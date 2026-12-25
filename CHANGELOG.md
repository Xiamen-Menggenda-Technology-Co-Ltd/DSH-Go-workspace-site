# 更新日志

## 0.6.4-desktop.16 — 2026-12-25（适配 DSH 0.3 / React 19）

- **修复 DSH 0.3 `directoryPicker` 冲突启动报错**：移除 `cordis.patch.yml` 中不再兼容 DSH `0.2.3-alpha.3+` / `0.3.x` 的 `directory-picker` 覆盖与重复 `directory-picker-mobile-host` 注册，解决 `service "directoryPicker" has been registered at <BrowseDirectoryPicker>` 报错。
- **全面适配 React 19 客户端运行时**：升级 `react` / `react-dom` 对等依赖至 `^19.3.1`，在 `client`、`mobile-layout` 与 `question-fixes` 三个前端产物中外置 `react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`，复用宿主 React 19，彻底移除打包的 React 18 内部运行时。
- **适配 DSH 0.3 服务端与网关 API 变更**：兼容 `webserver/entry-url` 入口事件与 `webServer` `peer` / `connection.admit()` 鉴权、`models/catalog` 模型目录接口、`session/control` 批量 `projection.changes` 帧、`schedule/edit` 与 `target.sessionId` 自动化任务格式，以及 `shell.bottom` / `shell.leading` / `isolation` 模块与 `[data-slot-item]` 样式，同时保留 DSH `0.2.x` 回退兼容。
- **验证与分发说明**：已在隔离 DSH `0.3.0-rc.5`（Node 24 + React 19.3.1）环境完成真实安装、React 19 面板渲染、局域网配对与 Native API 桥接回归验证；本版本通过 GitHub Releases（`plugin-v0.6.4-desktop.16`）提供 `.tgz` 安装包与对应源码归档。插件与 Android App 独立发布，本次不发布 APK。

## 0.6.4-desktop.15 — 2026-12-16（适配 DSHarness Go v1.1.0）

- **交互式提问（`questions`）协议补齐**：新增 `GET /api/v1/chat/sessions/:id/questions` 与 `POST /api/v1/chat/sessions/:id/questions/:qid/answer`，在 `$events` 桥接层支持 `question/request` 瀑布事件与答案回传，未知交互事件改为安全透传不中断事件流。
- **Liquid Glass 液态玻璃控制面板**：升级桌面互联面板与 GO 账号弹窗样式（毛玻璃折射背景、高光描边、胶囊分页条与渐变主按钮），与 DSHarness Go v1.1.0 视觉统一。
- **原生桥接协议版本升级**：`PLUGIN_VERSION` 升至 `1.1.0`，附带新增交互式提问单元测试（4 个核心套件 57/57 通过）。

## 0.6.4-desktop.14 — 2026-10-18 公开预览

- 兼容新版 DSH 使用 browserPeer 的电脑端桥接，保留旧 operator 回退。
- 手机联机模式可读取当前电脑的真实插件列表和状态。
- 新增电脑自动化任务的查询、编辑、删除接口，按会话访问权限过滤，并检测编辑并发冲突。
- 同步远程会话消息、附件读取与工作区桥接修复。

插件与 Android App 独立发布；本次不发布 APK。已安装版本的更新需要重新加载插件后台。


## 0.6.4-desktop.13 — 2026-10-18 公开预览

以电脑客户端 settings-relay-20261017 安装包为基准。

- 统一的本地局域网和 GO 账号入口。
- 密码登录、忘记密码及 App 扫码登录入口。
- 同账号远程连接与独立的首次设备授权。
- 保留局域网配对、诊断和设备撤销能力。

2026-10-18 发布 npm 公共安装包，并核对注册表 latest 标签、安装包完整性与公开下载。保留开发预览标记；本次不代表全平台或实体手机验收。

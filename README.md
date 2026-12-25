<p align="center">
  <b>DSH Go-workspace</b> · DSHarness Go 桌面端互联插件（适配 DSH 0.3 / React 19 · Liquid Glass 视觉 + 交互式提问协议）
</p>

<p align="center">
  <a href="https://github.com/Xiamen-Menggenda-Technology-Co-Ltd/DSH-Go-workspace-site/releases/tag/plugin-v0.6.4-desktop.16"><img alt="release version" src="https://img.shields.io/badge/release-0.6.4--desktop.16-0EA5E9?style=flat-square&logo=github&logoColor=white&labelColor=1E293B"></a>
  <a href="https://github.com/mionio233-collab/dsharness-go/releases/latest"><img alt="DSHarness Go v1.1.0" src="https://img.shields.io/badge/DSHarness%20Go-v1.1.0%2B-2563EB?style=flat-square&logo=android&logoColor=white&labelColor=1E293B"></a>
  <a href="https://dsharnessgo.xmmgd.top/"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91-dsharnessgo.xmmgd.top-6366F1?style=flat-square&labelColor=1E293B"></a>
</p>

# DSH Go-workspace

**[DSHarness Go](https://github.com/mionio233-collab/dsharness-go)** 的电脑端互联插件。支持局域网 HTTPS 配对、设备管理、GO 账号登录、App 扫码登录、同账号远程连接、交互式提问（`questions`）实时同步，以及电脑插件 / 自动化任务远程管理。

- 官方网站：<https://dsharnessgo.xmmgd.top/>
- 配套手机端：<https://github.com/mionio233-collab/dsharness-go/releases/latest>

---

## 快速安装

当前版本为 **`0.6.4-desktop.16`**（适配 **DSH 0.3 / React 19** 并保留 DSH `0.2.x` 兼容回退；原生桥接协议 `v1.1.0`，适配 DSHarness Go Android `v1.1.0+`）。

### DSH Web / CLI 安装（推荐，直接安装 GitHub Release 最新版）

```sh
dsh plugin --profile web add https://github.com/Xiamen-Menggenda-Technology-Co-Ltd/DSH-Go-workspace-site/releases/download/plugin-v0.6.4-desktop.16/dsh-go-workspace-0.6.4-desktop.16.tgz
```

也可先前往 [GitHub Releases (`plugin-v0.6.4-desktop.16`)](https://github.com/Xiamen-Menggenda-Technology-Co-Ltd/DSH-Go-workspace-site/releases/tag/plugin-v0.6.4-desktop.16) 下载 `dsh-go-workspace-0.6.4-desktop.16.tgz`，再用本地路径安装（例如 `dsh plugin --profile web add /path/to/dsh-go-workspace-0.6.4-desktop.16.tgz`）；待 npm 仓库同步后亦可直接通过 `dsh plugin --profile web add dsh-go-workspace` 获取。

### DeepSeek Harness Desktop

在客户端管理的 profile 中安装 `dsh-go-workspace-0.6.4-desktop.16.tgz`（或在 npm 同步后于客户端插件页搜索 `dsh-go-workspace` 升级），更新后重载插件后台即可生效。

---

## 核心能力（`0.6.4-desktop.16`）

- **DSH 0.3 & React 19 原生适配**：移除与 DSH 0.3 冲突的旧版 `directoryPicker` 补丁，客户端完整外置并复用宿主 React 19 运行时，同时适配 `models/catalog`、`webserver/entry-url`、`peer/admit` 鉴权、批量 `projection.changes` 与新版自动化调度接口。

- **Apple Liquid Glass 桌面控制面板**：控制面板与 GO 账号弹窗全面升级毛玻璃磨砂折射材质、胶囊分页条与天蓝渐变主按钮，自动适配 DSH 浅色与深色主题。
- **交互式提问（`questions`）完整同步**：新增 `GET /api/v1/chat/sessions/:id/questions` 与 `POST /api/v1/chat/sessions/:id/questions/:qid/answer` 接口，电脑端 Agent 发起选择/拍板问题时，手机端实时弹出卡片并可直接回传答案。
- **双模连接**：支持**局域网 HTTPS 扫码配对**与**同账号加密中继连接**（首次连接独立核对安全码），无需公网 IP。
- **工作区与能力桥接**：完整桥接电脑端工作区、会话历史、附件、模型供应商、已安装插件列表与自动化任务编辑/删除。

---

## 连接指南

1. 在电脑端 DSH 左侧栏打开 **「DSHarness Go 互联插件」**。
2. **局域网模式**：选择「本地局域网」，开启访问并打开配对窗口，在手机端「连接电脑」扫码配对。
3. **账号远程模式**：在「GO 账号登录」中使用密码或 App 扫码登录；手机端登录同一已验证账号，选择该电脑并核对安全码后允许访问。

---

## 反馈与许可

- 问题反馈：请参考 [反馈模板](feedback.md) 并前往 [GitHub Issues](https://github.com/Xiamen-Menggenda-Technology-Co-Ltd/DSH-Go-workspace-site/issues/new/choose)（切勿附带二维码、配对码、令牌或私有路径）。
- 更新日志：详见 [CHANGELOG.md](CHANGELOG.md)。
- 对应源码与许可归档：安装包包含 Apache-2.0 与 AGPL-3.0-only 组件；本版本对应源码与构建输入见 [dsh-go-workspace-0.6.4-desktop.16-corresponding-source.tar.gz](https://github.com/Xiamen-Menggenda-Technology-Co-Ltd/DSH-Go-workspace-site/releases/download/plugin-v0.6.4-desktop.16/dsh-go-workspace-0.6.4-desktop.16-corresponding-source.tar.gz)。

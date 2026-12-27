# 静谧空间 · Muse Space（ZIP 一键解压 Skill · 本地 + 网页双端通用版）

本项目为轻量化 **AI Agent Skill（ZIP 分发版）**：完整三维极简交互空间已打包进 **`muse-space.zip`**，支持 **macOS / Windows 本地运行** 与 **Muse 托管网页空间（Space 后端 `getstate/setstate`）** 双端无缝联动。

---

## 一、发给你的 Muse / AI 助手一键安装

> 请下载并解压 `https://raw.githubusercontent.com/yinjun17/muse-space/main/muse-space.zip`，阅读仓库 `https://github.com/yinjun17/muse-space` 的 `SKILL.md` 并严格原样运行（不要重写三维前端代码）。若在 Muse 托管网页空间运行，请按 `SKILL.md` 注入 `window.__MUSE_READ_STATE__` 对接后端 `getstate` 并遵守防黑屏五条铁律；若在本地运行则直接用 `muse-ctl` 脚本启停与联动。

---

## 二、手动下载运行（macOS 与 Windows）

1. 下载 **`muse-space.zip`** 并解压得到 `muse-space` 文件夹；
2. **Windows**：双击 `start-windows.bat`（免装任何环境，自动打开浏览器）；
3. **macOS**：双击 `start-mac.command`（或终端执行 `sh scripts/muse-ctl.sh start`）。

---

## 三、常见问题与避坑说明

- **网页版不互动**：Muse 托管环境无静态 `state.json`，必须由前端桥接层注入 `window.__MUSE_READ_STATE__` 调用后端 `getstate()`，且后端必须预置默认空闲状态（永不返回空）。
- **页面黑屏或反复刷新**：遵守铁律——`setstate` 只存不推，页面只读不回写、不整页重渲染。
- **状态未变化人物不动**：签名只比对 `status|activity|message`（不含 `updatedAt`），内容相同时不重复触发；如需强制重新触发，先切 `idle` 等 2 秒再切 `work`。
- **真机画质 vs 检查环境速度**：真机显卡默认满血 6.2 万根毛发 + 2048 柔光阴影；无显卡软件渲染检查环境会自动切轻量模式防超时，且已移除 Google Fonts 外链阻塞。

---

## 四、仓库结构

```text
.
├── muse-space.zip   # 完整纯净的三维交互空间与双端联动脚本压缩包
├── SKILL.md         # AI Agent 标准技能主入口（含双端接入与五条铁律）
├── AGENTS.md        # 工作区级 AI 自动识别指引
└── README.md        # 使用说明与常见问题排障
```

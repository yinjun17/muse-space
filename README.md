# 静谧空间 · Muse Space（ZIP 一键解压 Skill 版）

本项目为轻量化 **AI Agent Skill（ZIP 分发版）**：完整三维极简交互空间已打包进 **`muse-space.zip`**，大幅降低仓库文件数与 AI 上下文占用，支持 **macOS、Windows 与 Linux** 解压即用。

---

## 一、发给你的 Muse / AI 助手一键安装

直接把下面这句话发给你的 AI 助手即可自动下载、解压、启动并开启干活/空闲动作联动：

> 请下载 `https://github.com/yinjun17/muse-space` 里的 `muse-space.zip` 并阅读 `SKILL.md`，直接解压 `muse-space.zip` 后运行里面的 `muse-ctl` 脚本启动三维空间（不要自行修改三维代码），以后每当我叫你干活时切换为 `work` 状态，空闲时切换为 `idle` 状态。

---

## 二、手动下载运行（macOS 与 Windows）

1. 点击下载本仓库里的 **`muse-space.zip`** 并解压得到 `muse-space` 文件夹；
2. **Windows 用户**：进入 `muse-space` 文件夹，直接双击 **`start-windows.bat`**（调用系统自带 PowerShell 启动并自动打开浏览器，免装任何环境）；
3. **macOS 用户**：进入 `muse-space` 文件夹，直接双击 **`start-mac.command`**（或在终端执行 `sh scripts/muse-ctl.sh start`）。

浏览器打开 `http://127.0.0.1:8765/` 即可体验。

---

## 三、仓库内容

```text
.
├── muse-space.zip   # 完整纯净的三维交互空间与跨平台联动脚本压缩包
├── SKILL.md         # AI Agent 标准技能主入口（自动解压与动作联动指令）
├── AGENTS.md        # 工作区级 AI 自动识别指引
└── README.md        # 使用说明文档
```

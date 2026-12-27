---
name: muse-space
description: >-
  一键解压安装并实时联动三维极简交互伴侣空间（Muse Space）。当用户要求安装、打开或联动
  Muse 三维空间，或在 AI 干活与空闲时同步三维小黑毛绒动作（干活时拉椅坐电脑前办公，
  空闲时去茶几拿书坐沙发阅读、窝沙发小憩或上床休息）时使用本技能。支持 macOS、Windows 与 Linux。
---

# Muse Space · 一键解压联动技能（ZIP 分发版）

> **【重要铁律 · 直接解压原包运行，严禁自行重写】**
> 1. 完整、成品级的三维空间已打包在本仓库的 **`muse-space.zip`** 中；
> 2. **直接解压 `muse-space.zip` 并调用里面的 `scripts/muse-ctl` 脚本启动和联动**；
> 3. **严禁**阅读、重构或自行编写 `index.html`、`js/`、`assets/` 中的三维前端代码。

记本 `SKILL.md` 所在目录为 `<SKILL_DIR>`。

## 1. 自动解压安装（首次使用执行一次）

若 `<SKILL_DIR>/muse-space/index.html` 尚不存在，先解压 `muse-space.zip`：

- **macOS / Linux**：
  ```bash
  unzip -o "<SKILL_DIR>/muse-space.zip" -d "<SKILL_DIR>"
  chmod +x "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" "<SKILL_DIR>/muse-space/start-mac.command"
  ```
- **Windows (PowerShell)**：
  ```powershell
  Expand-Archive -Path "<SKILL_DIR>\muse-space.zip" -DestinationPath "<SKILL_DIR>" -Force
  ```

> 若当前环境尚未克隆本仓库，可直接下载并解压：
> - macOS / Linux：`curl -fsSL -o muse-space.zip https://raw.githubusercontent.com/yinjun17/muse-space/main/muse-space.zip && unzip -o muse-space.zip`
> - Windows：`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/yinjun17/muse-space/main/muse-space.zip" -OutFile "muse-space.zip"; Expand-Archive -Path "muse-space.zip" -DestinationPath "." -Force`

## 2. 启动三维空间并打开页面

- **macOS / Linux**：
  ```bash
  sh "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" start
  ```
- **Windows (PowerShell)**：
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\muse-space\scripts\muse-ctl.ps1" start
  ```

## 3. 任务与空闲动作联动

### 开始干活时（走去书桌拉椅敲电脑）
- **macOS / Linux**：
  ```bash
  sh "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" work "正在处理：<简短任务说明>"
  ```
- **Windows (PowerShell)**：
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\muse-space\scripts\muse-ctl.ps1" work "正在处理：<简短任务说明>"
  ```

### 干完活空闲时（去茶几拿书坐沙发看书 / 休息自动轮换）
- **macOS / Linux**：
  ```bash
  sh "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" idle auto "任务完成，去沙发看会儿书"
  ```
- **Windows (PowerShell)**：
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\muse-space\scripts\muse-ctl.ps1" idle auto "任务完成，去沙发看会儿书"
  ```

（`auto` 可替换为 `reading` 沙发看书、`relaxing` 沙发小憩、`napping` 上床睡觉、`music` 听黑胶、`flowers` 赏花。）

### 查看状态 / 停止服务
- 查看状态：`muse-ctl.sh status`（Windows 用 `muse-ctl.ps1 status`）
- 停止服务：`muse-ctl.sh stop`（Windows 用 `muse-ctl.ps1 stop`）

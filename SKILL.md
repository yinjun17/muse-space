---
name: muse-space
description: >-
  一键解压安装并实时联动三维极简交互伴侣空间（Muse Space），同时兼容本地运行（macOS / Windows / Linux）
  与 Muse 托管网页空间（Space 后端 getstate/setstate）。当用户要求安装、打开或联动 Muse 三维空间，
  或在 AI 干活与空闲时同步三维小黑毛绒动作（干活时拉椅坐电脑前办公，空闲时去茶几拿书坐沙发阅读、
  窝沙发小憩或上床休息）时使用本技能。
---

# Muse Space · 一键解压联动技能（本地 + 网页双端通用版）

> **【重要铁律 · 直接解压原包运行，严禁自行重写】**
> 1. 完整、成品级的三维空间已打包在本仓库的 **`muse-space.zip`** 中；
> 2. **直接解压 `muse-space.zip` 并原样托管/运行**，**严禁**阅读、重构或自行编写 `index.html`、`js/`、`assets/` 中的三维前端代码。

记本 `SKILL.md` 所在目录为 `<SKILL_DIR>`。

## 1. 自动解压安装（首次使用执行一次）

- **macOS / Linux**：
  ```bash
  unzip -o "<SKILL_DIR>/muse-space.zip" -d "<SKILL_DIR>"
  chmod +x "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" "<SKILL_DIR>/muse-space/start-mac.command"
  ```
- **Windows (PowerShell)**：
  ```powershell
  Expand-Archive -Path "<SKILL_DIR>\muse-space.zip" -DestinationPath "<SKILL_DIR>" -Force
  ```
- **未克隆时直接下载解压**：
  - macOS / Linux：`curl -fsSL -o muse-space.zip https://raw.githubusercontent.com/yinjun17/muse-space/main/muse-space.zip && unzip -o muse-space.zip`
  - Windows：`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/yinjun17/muse-space/main/muse-space.zip" -OutFile "muse-space.zip"; Expand-Archive -Path "muse-space.zip" -DestinationPath "." -Force`

## 2. 联动接入方式（按运行环境二选一）

### 方式 A：Muse 托管网页空间（Space 后端模式）
1. 后端实现 `getstate()` 与 `setstate(input)`，预置默认空闲状态 `{ status: 'idle', activity: 'reading', message: '', updatedAt: 0 }`（永不返回空）；
2. 在前端桥接层注入读状态函数（页面将直读后端，不再请求 `state.json`）：
   ```js
   window.__MUSE_READ_STATE__ = async () => await getstate();
   // 或页面初始化后调用：window.museLink.setStateReader(async () => await getstate());
   ```
3. 切状态调用：
   - 接任务：`setstate({ status: 'work', activity: 'working', message: '正在处理：…' })`
   - 交付空闲：`setstate({ status: 'idle', activity: 'reading', message: '任务完成，去看书' })`

### 方式 B：本地电脑运行（macOS / Windows / Linux）
- **启动空间**：
  - macOS / Linux：`sh "<SKILL_DIR>/muse-space/scripts/muse-ctl.sh" start`
  - Windows：`powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\muse-space\scripts\muse-ctl.ps1" start`
- **开始干活**：`muse-ctl` 传入 `work "正在处理：…"`
- **空闲休息**：`muse-ctl` 传入 `idle auto "任务完成，去沙发看会儿书"`（可选 `reading` / `relaxing` / `napping` / `music` / `flowers`）

## 3. 防黑屏五条铁律与常见问题排障

1. **黑屏 / 整页反复刷新**
   - **原因**：后端 `setstate` 主动向页面推送状态，或页面订阅/回写状态触发整页重渲染。
   - **铁律**：`setstate` 只存不推；页面只读不回写、不订阅整页重渲染。
2. **网页版不互动 / 一直「等待读取」**
   - **原因**：Muse 托管空间没有静态 `state.json`，未注入 `window.__MUSE_READ_STATE__` 时会请求 `state.json` 失败；或 `getstate()` 返回空值；或旧版只认 `working` 不认 `work`。
   - **解决**：确保后端预置默认状态且永不返回空，注入 `window.__MUSE_READ_STATE__`；本版已同时兼容 `work / working`，且失败时自动降频为 15 秒慢速重试，恢复后切回 1.2 秒不断链。
3. **角色卡在原动作不动**
   - **原因**：状态签名只比对 `status|activity|message`（不含 `updatedAt`），连续写入相同内容按设计不重复触发动作；或标签页在后台暂停了轮询。
   - **解决**：切回前台自动补读；若需强制重新触发，先切 `idle` 等 2 秒再切 `work`（或更换 `message`）。
4. **空间页自动校验超时**
   - **解决**：已移除 Google Fonts 外链阻塞，并内置软件渲染（SwiftShader / llvmpipe）自动降载，真机显卡仍保持满血 6.2 万根立体毛发。
5. **家具摆放与原版不一致**
   - **解决**：严禁自行重写或修改 `index.html`、`js/furniture.js`、`js/muse.js`，必须原样运行压缩包文件。

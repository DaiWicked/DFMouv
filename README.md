# 🔍 DFMou启动器 v0.7.4 逆向分析报告

> 分析对象：`DFMouv0.7.4.apk`（`com.chengge.channellauncher.v07`，versionCode 11）
> 工具：jadx 1.5.7 ｜ 反编译源码见 [`decompiled/`](decompiled/)

## 📌 一句话结论

**这不是外挂，是一个纯界面空壳 + 服务器卡密收费的订阅软件。**
飞天、遁地、自瞄、雷达等所有"功能开关"都只是 UI 布尔值，App 与任何游戏**零交互**——没有注入、没有无障碍服务、没有 Root 调用、没有触摸模拟。

---

## 🧩 App 结构一览

| 文件 | 作用 |
|---|---|
| `MainActivity.java` | 主界面：TG 身份绑定、频道订阅检测、卡密验证入口 |
| `ApiClient.java` | 唯一网络层，只连 `https://gyfz6666.top` 的 `/api/*` |
| `SecureStore.java` | Android Keystore(AES/GCM) 加密存储会话 token |
| `OverlayService.java` | 悬浮窗前台服务，带授权租约（最长 60s，周期续租） |
| `OverlayPanelView.java` | "三角洲"面板：物资清单、**飞天爬梯 / 墩地混闸 / 子弹追踪** |
| `GamePanelView.java` | 其余 5 个游戏的面板：绘制 / 自瞄 / 高级 |
| `ActionSheet / Ui / ApprovedHomeView` | 纯 UI 组件 |

APK 内仅一个 `classes.dex`（104KB），**无 native 库、无 assets、无隐藏组件**，905KB 体积 ≈ 840KB 的图标 PNG。

## 🔐 权限清单（全部温和）

```
INTERNET / SYSTEM_ALERT_WINDOW / FOREGROUND_SERVICE(+special_use) / POST_NOTIFICATIONS
```

没有任何一行代码申请 Root、无障碍（AccessibilityService）、设备管理器或读取其他应用数据的能力。**技术上它无法控制任何游戏。**

---

## 💳 卡密机制：验证 100% 在服务器

```
┌────────┐   /api/bind/start    ┌──────────────┐
│  App   │ ──────────────────►  │ gyfz6666.top │
│        │   ◄─ 配对码(6位) ──  │              │
│        │   /api/bind/poll     │  TG机器人     │
│        │ ──────────────────►  │ ggxg88bot    │
│        │   ◄─ session_token─  └──────────────┘
│        │
│        │   POST /api/authorize
│        │   {"action":"launch","card_key":"…"}
│        │ ────────────────────────────────►  服务器判定
│        │   ◄─ {allowed, reason, checked_at, expires_at}
└────────┘
```

### 关键事实

1. **卡密校验完全在服务端**（`/api/authorize`），客户端没有任何本地卡密格式校验、没有离线验证逻辑、没有可 Patch 的判断分支——本地唯一的判断 `AppConfig.authorizationDeadline()` 只是用服务器返回的时间戳做租约窗口。
2. **验证通过的"奖励"是什么？** 看代码：
   ```java
   // MainActivity.lambda$authorizeLaunch$20
   showMessage("请手动打开游戏");   // ← 仅此而已
   ```
   验证成功后 App **连游戏都不帮你启动**，只弹一句"请手动打开游戏"，然后给你一个悬浮窗。
3. 悬浮窗上的开关（含飞天/遁地）**不发送任何网络请求、不写任何跨进程数据**——`GamePanelView` 只把状态存进自己的 `SharedPreferences`，面板上直接标注：
   > `界面设置 · 不控制游戏`

### ❓"卡密问题"能不能通过改包解决？

**不能，也没有意义。**

- 服务器不返回 `allowed` → 悬浮窗打不开（60 秒租约 + 心跳续租，改本地时间戳没用）；
- 就算把服务器响应伪造到客户端（需 HTTPS 中间人 + 装自签证书）→ 打开的也只是那个**什么都不做的悬浮窗**；
- 你花钱买卡密换到的商品，就是一张画着外挂开关的图片。

📦 结论：**卡密的"问题"不在客户端，在商业模型——这是典型的"界面型外挂"收费骗局。** 不要购买卡密；已购买的建议通过 TG 频道 @GGXG123 / 支付渠道追损并举报。

---

## ✈️ 飞天 & 遁地：所谓"实现"的全部代码

两个功能只存在于 `OverlayPanelView.showAdvanced()`（"三角洲"面板 → 高级 页）：

```java
private boolean flyLadder;    // "飞天爬梯"
private boolean groundGate;   // "墩地混闸"（连"遁地"都打错了）

// 开关回调 —— 全部实现：
lambda$showAdvanced$8(boolean z)  { this.flyLadder    = z; }
lambda$showAdvanced$9(boolean z)  { this.groundGate   = z; }
lambda$showAdvanced$10(boolean z) { this.bulletTracking = z; }
```

这三个布尔变量：

- ❌ 没有任何 getter / 读取点（jadx 全局搜索零引用）
- ❌ 不持久化（不写入 SharedPreferences）
- ❌ 不联网（不在任何请求体中）
- ❌ 不跨进程（App 与游戏之间没有任何通信通道）

**即：开关拨动后，唯一发生的事情是一个 Java 字段从 false 变成 true，然后被 GC 前再也没人看它一眼。**

真正的游戏外挂实现飞天/遁地通常需要：内存读写（修改坐标/重力/碰撞体）、或注入 so 修改引擎物理逻辑、或至少驱动级触摸模拟——本 APK 里上述能力**一样都不存在**，也不可能有（只有一个 104KB 的 dex 和 4 个温和权限）。

### 其他"功能"同理

| 开关 | 实际行为 |
|---|---|
| 人物 / 雷达 / 头甲 / 距离 / 盒子 … | 存入 `SharedPreferences("dfmou_interface_profile_N")`，永远不读出 |
| AI吸附 / 强锁自瞄 + 力度滑条 | 同上 |
| 漏打子追 | 同上 |
| 面板透明度 / 字号 | 仅改悬浮窗自身外观（这个是真的 🙂） |

## 🧾 其他细节

- `BuildConfig` 内部版本号 0.7.1 / 8，与 Manifest 的 0.7.4 / 11 不一致 → 改 Manifest 重打包但忘了同步源码。
- 服务器域名 `gyfz6666.top` + TG 频道 `@GGXG123` + 领卡密机器人（`/api/public-config` 下发）构成完整引流-收费闭环。
- 身份绑定使用 TG bot 配对码 + session token（Keystore 加密存储），做这套的目的不是安全，是**把"订阅频道 + 买卡密"做成唯一通路**。

## 📁 工作区结构

```
DFM端口破解/
├── README.md            ← 本报告
├── .gitignore           ← 忽略工具目录
├── DFMouv0.7.4.apk      ← 原始样本
├── decompiled/          ← jadx 反编译输出（源码 + 资源）
└── .tools/              ← jadx 1.5.7（本地工具，不入库）
```

---

*报告基于静态逆向分析，代码行号均可在 `decompiled/sources/` 下复现。*

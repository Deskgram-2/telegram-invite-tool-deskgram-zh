# Deskgram 2 邀请模块

邀请模块用于把准备好的 Telegram 用户批量邀请进群组或频道。它把线程控制、限额、FloodWait 保护、验证和账号分配整合在一个流程里，适合作为受众收集之后的下一步。

[Deskgram 2 中文总览](https://github.com/Deskgram-2/deskgram-2-telegram-automation-zh) | [官网](https://deskgram2.com/) | [Telegram Bot](https://t.me/DG2welcomebot) | [Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=cn)
## 交互式 Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Finvite&lang=cn)

在浏览器中体验这个模块: [打开 Web Preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Finvite&lang=cn)

如果你想先判断这个模块是否适合当前场景，可以先打开 web preview，在浏览器里看看界面结构，再决定是否继续安装和配置。



## 界面截图

![邀请模块界面](assets/screenshots/invite__main__zh.png)

![目标用户列表](assets/screenshots/invite__target-list__zh.png)

![邀请验证](assets/screenshots/invite__verification__zh.png)

## 模块简介

| 参数 | 内容 |
|---|---|
| 核心任务 | 批量邀请用户加入 Telegram 群组和频道 |
| 受众来源 | 预先准备好的用户名列表或受众基础 |
| 安全层 | FloodWait 控制、限额、验证、账号轮换 |
| 适用场景 | 群组增长、频道增长、私域导入 |
| 关联模块 | 受众收集、账号面板、代理管理 |

## 模块能力

- 批量邀请用户加入群组和频道；
- 支持公开和私有邀请场景；
- 在多个账号之间分配邀请负载；
- 使用排除规则和黑名单；
- 验证用户是否已成功加入；
- 保留日志和统计数据。

## 快速开始

1. 选择目标群组或频道。
2. 导入接收者列表。
3. 配置线程、限额和延迟。
4. 需要时启用验证和安全规则。
5. 分配账号并启动任务。

## 邀请前后常见的衔接模块

- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh)，如果要先整理出适合邀请的用户基础；
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh)，如果账号需要先完成分组和准备；
- [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh)，如果在负载下需要更稳定的基础设施；
- [加群模块](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)，如果邀请只是社区增长链条中的一环；
- [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)，如果你要持续观察启动、失败和整体执行进度。

## 适合在什么情况下使用

- 当受众基础已经提前准备好；
- 当邀请需要分摊到多个账号；
- 当 FloodWait 保护和清晰统计都很重要；
- 当邀请是受众收集之后的自然下一步。

## 相比手动邀请更方便的地方

| 手动方式 | Deskgram 2 邀请模块 |
|---|---|
| 逐个邀请速度很慢 | 支持多线程工作流 |
| Flood 限制难以跟踪 | 限额和保护可提前配置 |
| 缺少统一的任务视图 | 内置统计和日志 |
| 排除规则维护麻烦 | 支持黑名单和手动排除 |
| 多账号扩展很混乱 | 天然适合账号网格 |

## 适用场景

- 在 [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh) 之后，基于准备好的受众基础做群组或频道增长；
- 在 [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh) 和 [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh) 完成准备后，再启动邀请流程；
- 把邀请作为更大社区增长链条中的第二步，并与 [加群模块](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh) 形成衔接；
- 在大规模邀请时利用多账号分摊负载，同时保留限额和验证可见性。

## 该选哪个：邀请模块还是私信群发

| 如果你的目标是 | 更适合哪个 |
|---|---|
| 直接把用户导入群组或频道 | `邀请模块` |
| 先做直接触达和沟通 | [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh) |
| 基于已整理的受众基础推动社区增长 | `邀请模块` |
| 先建立更柔和的预热沟通层 | [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh) |

## 该选哪个：邀请模块还是批量订阅

| 如果你的目标是 | 更适合哪个 |
|---|---|
| 把外部用户直接导入群组或频道 | `邀请模块` |
| 先让自己的账号进入目标环境 | [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh) |
| 做两步式增长路线 | 先批量订阅，再邀请 |
| 只想先准备环境，不想碰外部用户 | [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh) |

## 场景 FAQ

### 什么时候更适合先订阅或先准备账号，而不是直接启动邀请？

当账号网格还比较新、环境不稳定，或者增长路线并不只是一个单步动作时，更适合先做 [批量订阅](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh) 或其他基础准备，再进入邀请流程。

### 什么时候邀请更适合作为私聊之后的第二步？

当用户需要先建立上下文，或者这批受众还比较冷的时候。此时 [私信群发](https://github.com/Deskgram-2/telegram-direct-messaging-deskgram-zh) -> 邀请 往往比直接发邀请更自然。

### 邀请效果通常最受什么影响？

最常见的影响因素是受众质量、账号状态、限额、基础设施，以及邀请是否被放进合理的更大工作流里，而不是孤立执行。

## 相关仓库

- [Deskgram 2 中文总览](https://github.com/Deskgram-2/deskgram-2-telegram-automation-zh)
- [受众收集](https://github.com/Deskgram-2/telegram-audience-parser-deskgram-zh)
- [账号面板](https://github.com/Deskgram-2/telegram-account-manager-deskgram-zh)
- [代理管理](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram-zh)
- [加群模块](https://github.com/Deskgram-2/telegram-join-groups-deskgram-zh)
- [任务管理器](https://github.com/Deskgram-2/telegram-task-manager-deskgram-zh)

## FAQ


### 可以先查看界面再决定是否安装吗？

可以。这个 README 里已经有直接的 web preview 链接，你可以先在浏览器中打开模块，看看界面和结构，再决定是否继续安装和配置账号。

### 常见的接收者格式有哪些？

通常使用 `@username`、`username` 或数字 Telegram ID。

### 遇到 FloodWait 应该怎么办？

把限额和延迟设置得更保守，并在需要时启用账号轮换。

### 邀请基础最好从哪里来？

最自然的方式是使用受众收集模块整理好的基础。


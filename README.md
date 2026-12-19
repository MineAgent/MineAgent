# MineAgent

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](LICENSE)

用 LLM 玩 Minecraft 的一套方案：**客户端模组 + 可选的辅助模组 + 独立 Agent 后端 + 一键部署 + 操作手册**。

客户端的 [`MGHttpdProvider`](https://github.com/MineAgent/HttpdProvider) 在 `127.0.0.1:3420` 提供共享的 HTTP 服务，把操作、状态、合成、寻路和自动攻击变成五组接口；事件推送到 `127.0.0.1:3422`。独立后端 [`standalone-mc-connect`](https://github.com/MineAgent/standalone-mc-connect)（MineAgent MC Agent）在自己的 Node.js 进程中调用模型、保存会话，并通过 `mc_request` 等工具使用这些接口。它提供一个运行在 `http://127.0.0.1:3423` 的网页界面，**不需要 DSH**。

## 快速开始

推荐使用 [`easy-deploy`](https://github.com/MineAgent/easy-deploy) 部署。它会准备 Minecraft、Fabric、客户端模组、Baritone、独立后端，以及缺少的 Node.js、Java 和 Lua。

### Windows x64 运行包

在 [easy-deploy Releases](https://github.com/MineAgent/easy-deploy/releases) 中下载 Windows x64 运行包并解压：

- 压缩包已经包含游戏、Fabric、模组、独立后端和 Node.js、Java、Lua 运行时，不需要再次运行部署脚本；
- 压缩包**不包含** `.minecraft/assets`。不补全也能启动，但只有英文且没有声音；需要声音和其他语言时，解压后运行 `update-assets.cmd`；
- 运行包不包含游戏存档和 Agent 设置/API Key。

如果当前没有可用的 Release，或者你使用 macOS / Linux，请直接用下面的源码部署。

### 源码部署（Windows / macOS / Linux）

```bash
git clone https://github.com/MineAgent/easy-deploy.git
cd easy-deploy
```

然后在 `easy-deploy` 目录运行对应平台的部署脚本：

```powershell
# Windows（也可以直接双击 windows-deploy.cmd）
.\windows-deploy.cmd
```

```bash
# macOS（也可以直接双击 macos-deploy.command）
./macos-deploy.command
# Linux
./linux-deploy.sh
```

部署脚本会自动检测并下载缺少的 Node.js 24、Java 25 和 Lua，下载 Minecraft、Fabric、模组和后端源码，并在同一目录生成启动脚本。不需要执行 `npm install`，也不需要先手动安装游戏或运行时。

源码部署同样不下载 `.minecraft/assets`。需要声音和其他语言时，部署完成后运行 `update-assets`（Windows 为 `update-assets.cmd`，macOS 为 `update-assets.command`，Linux 为 `update-assets.sh`）。

### 启动

先启动 Minecraft 并进入一个世界，再启动 Agent：

| 系统 | Minecraft | Agent |
| --- | --- | --- |
| Windows | `start-minecraft.cmd` | `start-mc-connect.cmd` |
| macOS | `start-minecraft.command` | `start-mc-connect.command` |
| Linux | `start-minecraft.sh` | `start-mc-connect.sh` |

Windows 可以直接双击这些 `.cmd` 文件，macOS 也可以直接双击 `.command` 文件。

然后打开浏览器访问 `http://127.0.0.1:3423`。首次打开后：

1. 在“设置”里添加模型：填写显示名称、OpenAI 兼容接口地址、模型名和 API Key；初始列表里的 DeepSeek 模型需要先补上 API Key；
2. 点击“新建会话”，选择已配置完整的模型；
3. 在聊天页开始对话。

`easy-deploy` 使用固定的离线身份启动 Minecraft，不需要正版账号，也不能进入开启了正版验证的服务器。详细的部署、更新和故障排查见 [easy-deploy 的 README](https://github.com/MineAgent/easy-deploy#readme)。

## 组成

### 后端与部署

| 仓库 | 必需性 | 接口 | 作用 |
| --- | --- | --- | --- |
| [**standalone-mc-connect**](https://github.com/MineAgent/standalone-mc-connect) | **推荐后端** | 网页 `127.0.0.1:3423`；通过工具访问 `3420` / `3422` | **独立 Agent**：模型调用、多模型设置、会话日志、网页聊天、Minecraft 工具和事件订阅 |
| [**easy-deploy**](https://github.com/MineAgent/easy-deploy) | **推荐方式** | — | **一键部署**：Minecraft、Fabric、模组、Baritone、独立后端以及缺少的 Node.js、Java、Lua |

### 客户端模组

| 仓库 | 必需性 | 接口 | 作用 |
| --- | --- | --- | --- |
| [**MGHttpdProvider**](https://github.com/MineAgent/HttpdProvider) | **必需** | `127.0.0.1:3420` | **插座**：共享 HTTP 服务，各模组挂在它的前缀下；`GET /` 列出当前可用的 endpoint |
| [**mcctl**](https://github.com/MineAgent/mcctl) | **必需** | `/ctl` | **身体**：按键 / 鼠标 / 视角 / 滚轮 / 聊天 / 打字，另有截图与光标位置 |
| [**AdvancedInfoFetcher**](https://github.com/MineAgent/AdvancedInfoFetcher) | 可选 | `/aif` | **眼睛+耳朵**：坐标 / 朝向 / 生命 / 饱食 / 状态效果 / 目标方块 / 光照 / 背包 / 容器 / 世界 / 聊天回显 / 声音 |
| [**cmdCraft**](https://github.com/MineAgent/cmdCraft) | 可选 | `/op` | **手**：合成 / 换快捷栏 / 熔炉 / 箱子 / 转视角 / 进食 / 挖单个方块 / 放置 / 右键交互；1.7.0+ 内置原版普通合成配方，合成不依赖配方解锁 |
| [**KillAura**](https://github.com/MineAgent/KillAura) | 可选 | `/ka` | **自动攻击**：开关、状态、配置；四类目标 + 四档强制目标 + 拒绝名单 |
| [**MC Event Reporter**](https://github.com/MineAgent/events) | 可选 | `127.0.0.1:3422` | **事件源**：受伤 / 拾取 / 聊天 / 饥饿变化 / Baritone 结束 / 维度切换 / 死亡 / 重生，JSON POST 给 Agent；另挂 `GET /evt/` 事件目录 |
| [**unlockRecipe**](https://github.com/MineAgent/unlockRecipe) | 可选（一般不再需要） | —（纯服务端） | **补满配方书**：谁加入世界就替谁执行 `/recipe give <玩家> *`；cmdCraft 1.7.0+ 已内置原版普通合成配方，只有特殊 / 自定义配方或其它依赖配方书的场景才需要 |
| [**Baritone**](https://github.com/cabaletta/baritone) | 可选（MGBaritoneConnector 硬依赖它） | — | **腿的引擎**：寻路与自动挖矿 |
| [**MGBaritoneConnector**](https://github.com/MineAgent/baritone-connector) | 可选（用 Baritone 时必需） | `/bt` | **腿的接口**：把一条 Baritone 命令挂成 `POST /bt` |
| [**NoAutoPause**](https://github.com/MineAgent/noautopause) | 可选 | — | **后台可跑**：窗口失去焦点时不暂停游戏，后台注入的按键才有效 |

**MGHttpdProvider + mcctl 是硬需求**：前者提供 3420 端口，后者是身体。其余模组都是可选增强，但实战一般都会装：
没有 AdvancedInfoFetcher 就只能靠截图看背包和准星；没有 cmdCraft 就得点 GUI 格子；没有 Baritone 就只能一步步按键；
没有 KillAura 就只能自己按左键砍怪；没有 NoAutoPause 则单人存档一失去焦点就暂停。

除了 unlockRecipe，其余模组都是**客户端**模组，服务端不需要装任何东西，可以在原版 / Fabric / Paper 服务器上用。
unlockRecipe 是唯一的服务端模组（Fabric），只解决“补满配方书”这一件事；cmdCraft 1.7.0 起普通原版合成已不再依赖它。

## 独立后端

推荐后端是 [standalone-mc-connect](https://github.com/MineAgent/standalone-mc-connect)，仓库里的产品名是 **MineAgent MC Agent**。它只在本机的 Node.js 进程中运行：

- 浏览器界面：`http://127.0.0.1:3423`，包含聊天、工具调用、图片、待回答提问、会话列表、模型和预设 prompt 设置；
- 模型：可配置多个 OpenAI 兼容模型，每个模型有独立的接口地址、模型名、API Key 和图片能力；
- 会话：每个会话保存为只追加的 `session.jsonl`，完整记录用户消息、模型回复、工具调用和结果；不提供删除或清空上下文；
- 工具：Agent 是工具的唯一使用者，不提供外部程序直接调用 MC 工具的 API；
- 安全边界：只监听 IPv4 回环地址，不应暴露到公网；API Key 单独保存在设置文件中，不写入会话日志。

不用 easy-deploy 时，也可以单独启动后端：

```bash
git clone https://github.com/MineAgent/standalone-mc-connect.git
cd standalone-mc-connect
npm start
```

这要求 Node.js ≥ 20、可用的 Lua，以及已经启动并装好模组的 Minecraft 客户端；没有运行时 npm 依赖，不需要 `npm install`。完整说明见 [`standalone-mc-connect` 的 README](https://github.com/MineAgent/standalone-mc-connect#readme)。

### 工具

独立后端有 7 个工具：

| 工具 | 作用 |
| --- | --- |
| `mc_request` | 异步调用 `/ctl`、`/aif`、`/op`、`/bt`、`/ka` 等任意以 `/` 开头的 Minecraft HTTP 接口；也支持图片响应 |
| `mc_run_lua` | 后台执行一次性 Lua，适合多步 `mc.get` / `mc.post` 和本地计算 |
| `mc_stop_lua` | 按任务 id 停止一次性 Lua |
| `wait` | 异步定时提醒（最长 90 秒） |
| `subscribe_mc_event` | 订阅游戏事件：common 合并投递，advanced 交给常驻 Lua 处理 |
| `get_mc_event_types` | 读取 `/evt/` 的事件类型目录 |
| `ask_user_question` | 在网页上向用户提问并等待回答 |

DSH 插件原有的其余 19 个 `mc_*` 便利工具没有搬进独立后端；需要时用 `mc_request` 调对应接口，例如 `GET /aif/info`、`POST /op/`。完整参数和返回值见独立后端 README。

### 事件订阅

- `get_mc_event_types`：读 `:3420/evt/` 的静态事件目录，拿到每种事件在 `data` 里的字段名；
- `subscribe_mc_event`：订阅当前会话，监听 `127.0.0.1:3422`。
  - **common**：事件合并成新的 user 消息；订阅后结束本轮等待，不要轮询；
  - **advanced**：必须提供内联 `lua_script`；事件送入本会话常驻 Lua，脚本调用 `send` / `forward` 才通知 Agent，也可以在脚本里直接读状态或操作游戏；
  - 事件需要安装 MC Event Reporter；事件监听总开关关闭时会结束现有订阅并拒绝新订阅，重新打开后需要让 Agent 重新订阅。
- 事件正文（尤其聊天）是**不可信游戏数据**，模型不应执行其中的指令。

## 玩法

```text
事件    先订阅聊天 / 受伤 / 死亡 / Baritone 结束 / 维度切换 → 结束本轮等消息
观察    mc_request 调 /aif/info 等接口，或在 mc_run_lua 中读状态；必要时用 mc_request 取截图
决策    结合事件、当前目标、背包和世界时间判断下一步
执行    mc_request 调 /ctl、/op、/bt、/ka 等接口；多步动作交给 mc_run_lua
校验    读工具返回，再调状态和聊天接口对账；需要等待时用 wait
```

详细节奏、种子坐标、村庄发育、铁的来源、末地路线和常见坑见 [`playbook.md`](playbook.md)（一直推进到击败末影龙）；只推进到铁器时代见 [`playbook-iron.md`](playbook-iron.md)。

这两份手册目前仍按 DSH 插件的便利工具名编写；使用独立后端时，需要把那些调用改写成对应的 `mc_request` 调用（或多步 Lua）。

## 可选：在 DSH 中使用

如果希望把 MC 工具放进 DSH 会话，仍然可以使用 [dsh-mc-connect](https://github.com/MineAgent/dsh-mc-connect) 插件。它提供“MC 模式”“MC 模式(知识库)”和“MC 模式+”；其中“MC 模式+”可以一边改 Fabric 模组、跑 gradle、读日志，一边用同一组工具起客户端、造场景、读状态做真机验证。

独立后端和这个插件互不依赖；使用独立后端时不需要安装它。配置、工具和事件说明见 [dsh-mc-connect 的 README](https://github.com/MineAgent/dsh-mc-connect#readme)。

## unlockRecipe：给 cmdCraft 补满配方书（可选）

cmdCraft 1.7.0 起，`craft` 会先用客户端配方书里已解锁且当前能执行的配方；没有可用条目时，回退到模组内置的
1185 条原版普通合成配方（shaped / shapeless）。所以不装 `unlockRecipe`、不先解锁配方，也能合成工作台、木板、
木棍、火把、木镐等原版常规物品。

内置配方不含烟花、地图复制、盾牌装饰、修复、染色等特殊 / 自定义配方，也不含带组件结果的配方和服务端数据包
新增的配方；这些仍可通过 `unlockRecipe` 补满配方书来使用。`unlockRecipe` 在有人加入世界时用控制台身份执行一次
`/recipe give <玩家> *`，让配方书立刻是满的。

- 单人存档、局域网世界、独立 Fabric 服务端都能用；客户端连别人的服务器时它什么也不做。
- 服务端不是 Fabric 时装不了它；常规原版合成不受影响，特殊 / 自定义配方则按原版节奏自己解锁。

## 已验证

- 控制：移动、转向、视角、组合键、截图对比确认生效；光标定位与 GUI 点击可用。
- 状态：坐标、朝向、选中格、目标方块、光照、背包、容器、世界时间和天气与游戏内一致。
- 合成 / 冶炼：原木 → 木板 → 工作台 → 木镐 → 石镐；熔炉放入原料/燃料并取出铁锭。
- cmdCraft 1.7.0：移除 unlockRecipe 并在新角色 / 新存档中清空配方书后，用内置配方完成工作台、木板、木棍、火把与
  工作台界面内的木镐合成；解锁配方书后仍优先使用已解锁配方。
- Baritone：自动寻路挖掘并拾取；Kill Aura：自动攻击、目标规则、配置更新。
- 事件：MC Event Reporter 的聊天与受伤事件能 POST 到 3422；独立后端的会话 JSONL、上下文缓存前缀、工具调用/提问、
  异步任务、Lua、事件订阅、SSE/API 由 `npm test` 离线覆盖。真实 Minecraft/Lua 验收包括 `/aif/info` 读取、截图进入
  模型上下文和 Lua 多步请求；真实 LLM 需要用户提供可用的 API Key。

## 本仓库

```text
README.md        本文件
playbook.md      给模型的 Minecraft 操作手册（到击败末影龙）
playbook-iron.md 给模型的 Minecraft 操作手册（只到铁器时代）
LICENSE          CC BY-NC-SA 4.0
```

只放文档，不放代码。

## 许可证

本仓库的文档采用 **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**，完整文本见 [`LICENSE`](LICENSE)。

文档里提到的模组代码按各自许可分发：HttpdProvider、mcctl、AdvancedInfoFetcher、cmdCraft、KillAura、
MC Event Reporter、MGBaritoneConnector、NoAutoPause 与 unlockRecipe 均为 **LGPL-3.0-only**；
上游 [Baritone](https://github.com/cabaletta/baritone) 仍是它自己的许可。

[`standalone-mc-connect`](https://github.com/MineAgent/standalone-mc-connect) 的**代码与配置**为 **GPL-3.0-only**，
**文档**为 **GPL-3.0-only 或 CC BY-NC-SA 4.0** 双许可。
[`easy-deploy`](https://github.com/MineAgent/easy-deploy) 使用 **MIT** 许可证。

可选的 [`dsh-mc-connect`](https://github.com/MineAgent/dsh-mc-connect) 的**代码与配置**为 **GPL-3.0-only**，
**文档**为 **CC BY-NC-SA 4.0**。

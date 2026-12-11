# My Demo — 多人在线射击对战（Lockstep 帧同步）

Unity 客户端 + .NET 8 UDP 服务端的多人俯视角射击对战项目。网络层只传输入：位置、血量、伤害全部由各端用同一套确定性逻辑本地算出来，服务端不模拟任何游戏状态。

| | |
|---|---|
| 客户端 | Unity 2022.3.62f1（内置渲染管线），Input System 1.14.2 |
| 服务端 | .NET 8 控制台程序，UDP + Google.Protobuf 3.21.12 |
| 同步 | 15Hz 逻辑帧，客户端预测 + 权威确认 + 回滚重放 |
| 协议 | Protobuf；包格式 `MsgID(4) + Length(4) + Payload`，UDP 传输 |

## 功能

- **登录与房间**：账号登录、创建/加入/离开房间、房间列表、房主开始游戏（每房最多 4 人，最多 100 个房间）
- **帧同步对战**：移动、冲刺、跳跃、开火、换弹、命中判定、死亡 3 秒复活、K/D 计分板
- **预测与回滚**：本地指令立即生效，收到权威帧后比对，不一致就回滚到该帧之前的快照并重放；表现层（特效、动画、镜头）不回滚
- **断线重连**：登录后自动询问服务器，命中未结束的对局就重进房间，用整局权威帧日志快进到当前帧
- **对局录像与回放**：服务端与客户端各录一份 `.rpl`，大厅可回放最新一局，回放中可切换跟随视角
- **单机模式**：直接打开 Main 场景即可试玩，不需要服务器

## 快速开始

### 服务端

```bash
cd Server_MyDemo
dotnet run
```

- 监听 UDP `7777`；心跳超时 15 秒，每 5 秒扫描一次
- 控制台命令：`Q` 退出，`S` 打印服务器状态
- `TestBuild.bat` 是 restore + build 的自检脚本
- 账号库是 `Data/users.json`（口令存 MD5），按**程序所在目录**解析，也就是 `bin/Debug/net8.0/Data/users.json`。csproj 里没有配置复制规则，首次运行前要手动把文件复制到输出目录，否则账号库为空、所有登录都会失败；启动时会打印实际读取的路径
- 没有注册接口，新账号直接写进 `users.json`

### 客户端

1. 用 Unity 2022.3.62f1 打开项目根目录
2. Build Settings 里已按 `Login → Lobby → Room → Main` 排好四个场景
3. 打开 `Assets/Scenes/Login.unity` 点 Play；登录界面可以改服务器 IP（默认 `127.0.0.1:7777`）
4. 登录 → 大厅创建或加入房间 → 房主点开始游戏

### 单机模式

直接打开 `Assets/Scenes/Main.unity` 点 Play：跳过登录和房间，本地伪造会话（1 个机器人座位，固定种子 `20261029`），走的是同一条 lockstep 链路。

## 操作

| 输入 | 作用 |
|---|---|
| W A S D | 移动（相对相机方向） |
| Shift | 冲刺 |
| 空格 | 跳跃 |
| 鼠标位置 | 瞄准方向（屏幕射线与场景/地面的交点） |
| 鼠标左键 | 开火 |
| R | 换弹 |
| 局内菜单 | 恢复 / 退出回大厅 |

## 同步机制

- 逻辑帧 15Hz（66ms/帧），渲染按任意帧率插值显示
- 客户端把每帧操作量化成一条 `PlayerCommand`（移动轴 -127..127、瞄准角 0..65535、按钮位），带生效帧号上报
- 服务端顺序封帧：某帧全员指令齐了立即封；超过 200ms 仍缺就给缺席座位补空指令，绝不卡全场
- 客户端本地预测执行 → 收到权威帧后比对 → 不一致则回滚重放；预测最多超前 8 帧，服务器断流时停在这里不空转
- 掉线座位按空指令封帧；全员掉线 30 秒后回收中继；重连端拿整局权威帧日志快进（50 帧一块）
- 确定性来源：Q16.16 定点数、角度 uint16 环绕、种子 RNG、玩家按 PlayerId 排序、命中平局按 PlayerId 裁决、碰撞按 `i<j` 配对、查表不依赖字典遍历顺序

### 关键常量

| 常量 | 值 | 说明 |
|---|---|---|
| `TICK_RATE` | 15（66ms/帧） | 逻辑帧率 |
| `FRAME_TIMEOUT_MS` | 200 | 封帧超时，超时补空指令 |
| `MAX_PREDICTION_FRAMES` | 8 | 客户端预测超前上限 |
| `START_GRACE_MS` | 3000 | 开赛宽限（仅服务端） |
| `MAX_FUTURE_WINDOW` | 64 | 服务端拒收过于超前的指令 |
| `RECONNECT_READY_TIMEOUT_MS` | 15000 | 重连端迟迟不就绪则按掉线处理 |
| `RECONNECT_GRACE_MS` | 30000 | 全员掉线后中继保留时长 |
| `HISTORY_CHUNK_FRAMES` | 50 | 重连历史分块大小 |

### 战斗数值

| 项目 | 数值 |
|---|---|
| 血量 / 单发伤害 | 100 / 10 |
| 射程 | 50 米 |
| 弹匣 / 换弹 | 30 发 / 23 帧（≈1.5 秒） |
| 开火冷却 | 2 帧（8 发/秒） |
| 复活等待 | 45 帧（3 秒） |
| 走路 / 冲刺 | 5 / 8 米每秒 |
| 世界边界 | ±500 米 |

## 目录结构

```
Assets/
  Code/
    Base/            单例、事件总线、对象池、场景入口（GameEntry / GameInitializer）
    Gameplay/        相机、输入、武器与特效表现
    Lockstep/
      Core/          确定性逻辑层（LogicWorld / LogicPlayer / FP / RNG / 竞技场）
      Client/        预测、确认、回滚（LockstepClient）与帧同步常量
      Session/       会话抽象、输入采样、离线中继
      Network/       lockstep 协议收发
      Presentation/  逻辑 → 表现（LockstepGameDriver / PlayerView）
      Reconnect/     断线重连
      Replay/        录像与回放
    Network/         UDP 连接、消息分发、Protobuf 生成代码
    Offline/         单机模式入口
    UI/              登录 / 大厅 / 房间 / 计分板 / 局内菜单 / 回放视角
  Scenes/            Login、Lobby、Room、Main
Server_MyDemo/       服务端源码副本（见下）
Docs/                重构说明与可行性报告
```

`Server_MyDemo/` 是独立服务端仓库的源码副本（取自其 `dc8f5cc` 提交），放进本仓库是为了在一个 IDE 里同时看两端代码。它与原仓库不会自动同步；逻辑层 `Lockstep/` 和 `messages.proto` 在两端各有一份，改动需要手动同步到两边。

## 协议与代码生成

MsgID 分段：1–2 心跳，10–20 房间，50–51 游戏控制，70–71 登录，90–95 lockstep（指令上报、封帧广播、重连问答、历史帧下发）。

两端各有一份 `messages.proto`，内容一致，只是换行符不同（客户端 LF、服务端 CRLF）。重新生成用 `Server_MyDemo/generate_proto.bat`（protoc 21.1，脚本里的 protoc 路径是硬编码的绝对路径），生成结果在 `Server_MyDemo/GeneratedCodes/Messages.cs`；客户端对应的是 `Assets/Code/Network/ProtoBuf/GeneratedCodes/Messages.cs`。改协议要两边都改并重新生成。

## 录像与回放

- 目录：`%LOCALAPPDATA%\LockstepDemo\Replays`
- 服务端封帧即落盘：`match_<时间>_<房间>.rpl`；客户端在确认帧时落盘：`client_<时间>.rpl`
- 文本格式：文件头 `LOCKSTEP_REPLAY 1` + `seed` / `tick` / `seats` + 座位表，之后每行一帧，结尾 `end`。两端格式相同，客户端可以读服务端录像
- 大厅的回放按钮播放该目录下最新的一份 `.rpl`，回放中可切换跟随视角

## 已知限制

- **状态哈希校验没有接入**：`LogicWorld.ComputeStateHash()` 和 `HASH_INTERVAL` 都在，但没有调用方，逻辑漂移只能靠肉眼发现
- **帧广播没有重传**：`S2C_LockstepInputs` 丢一包就会永久卡在缺帧上，客户端没有缺帧补齐请求
- **没有对局结束条件**：`S2C_GameOver` 客户端有处理器，服务端从不发送，只能从局内菜单退出
- **没有版本握手**：两端协议或逻辑版本不一致时不会提前拒绝，只表现为同步错乱
- **客户端没有断线检测**：心跳只发不收，掉线要等服务端 15 秒扫描后才会被发现
- **两端配置已经出现分歧**：`INPUT_DELAY_FRAMES` 客户端是 0、服务端副本是 2（服务端并未使用该常量），`START_GRACE_MS` 只存在于服务端。改逻辑层代码或常量时要手动同步两边
- **账号口令明文传输、MD5 存储**，只适合本地演示

## 相关文档

- `Docs/LockstepRefactor/README.md`：lockstep-only 重构说明
- `Server_MyDemo/README_Protobuf.md`：Protobuf 代码生成指南
- `Docs/多人在线FPS对战系统_可行性分析报告.docx` 与汇报 PPT：文档沿用「FPS」称呼，实际实现是俯视角射击

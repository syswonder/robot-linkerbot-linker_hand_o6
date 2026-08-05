# robot-linkerbot-linkerhando6

*[English](./README.md)*

**独立 LinkerHand O6** 五指灵巧手(六轴,CAN 总线)的 Robonix 整机部署 —— 没有
机械臂、没有移动底盘、没有相机。通过 pilot 用语音或文字指挥灵巧手跳舞、摆手势。

本仓库只做**装配**:部署清单、手体模型(`soma.yaml` + URDF)与本机配置。原语与
技能各自独立成仓,由清单的 `url:` 在构建时拉取到 `rbnx-boot/cache/`。

## 能做什么

| 能力 | 工具 | 指令示例 |
|---|---|---|
| 手指舞,四套舞步 | `gesture_dance` | "跳个舞" / "手指摆动 5 秒" |
| 命名静态手势 | `make_gesture` | "握拳" / "比个 OK" / "比个三" |
| 列出手势库 | `list_gestures` | "你会哪些手势?" |
| 单轴位置 / 速度 / 力矩 | 手部原语的契约 | (编程调用) |

九个手势 —— `open_palm`、`fist`、`ok`、`thumbs_up`,以及一到五的计数手势
`one`..`five` —— 中英文别名都可用。四套舞步:`wave`、`ripple`、`open_close`、
`random`。

它无法伸手、抓取、搬运,也看不见东西:本部署没有机械臂也没有相机。`soma.yaml`
的 `cannot_do` 明确写了这些,以免 pilot 尝试物体操作。

## 包

| 段 | 名称 | 仓库 |
|---|---|---|
| `primitive` | `o6_hand` | [primitive-linkerbot-o6-rbnx](https://github.com/syswonder/primitive-linkerbot-o6-rbnx) |
| `skill` | `hand_dance` | [skill-hand-dance-rbnx](https://github.com/syswonder/skill-hand-dance-rbnx) |

原语持有 CAN 总线,提供六个 `robonix/primitive/hand/*` 契约。技能是纯消费者:通过
atlas 发现原语并经 gRPC 驱动。LinkerHand SDK 没有发布到 PyPI,已 vendored 进原语
包,因此构建除了拉取这两个包之外不需要额外联网。

## 前置条件

- **硬件**:一只 LinkerHand O6 灵巧手,以及已接线通电的 USB-CAN 适配器。
- **`robonix-cli`**(`rbnx`)在 `PATH` 上,且 robonix 源码树已注册(在该树执行
  `rbnx setup`)。
- **Python 环境**,含 `python-can`、`numpy`、`grpcio`、`grpcio-tools`、`mcp`、
  `fastmcp`。两个包默认使用 `$HOME/miniconda3/envs/bb_d1_robonix/bin/python3`,可
  分别用 `LINKERHAND_O6_PYTHON` / `HAND_DANCE_PYTHON` 覆盖。
- **一个 LLM 端点**供 pilot 使用。复制 `.env.example` 为 `.env`,填入
  `VLM_BASE_URL` / `VLM_API_KEY` / `VLM_MODEL`。不需要图像输入 —— 本部署没有相机,
  模型只作文本规划器。

## CAN 配置

**启动前**先把总线拉起,波特率 1 Mbps:

```bash
sudo ip link set can0 up type can bitrate 1000000
ip -br link show can0          # 确认接口存在且已 up
```

接口未启用时原语会自行拉起,但那需要提权(`PREFLIGHT_SUDO_PASS`,见
`.env.example`)。推荐事先拉起:这样整个部署都不需要特权。

启动前请关掉总线上其他一切控制器 —— LinkerHand 的 ROS/ROS2 SDK、动捕手套、厂商
GUI。同一条 CAN 总线上两个写入方会互相抢手。

## 配置

所有可调项都在 `robonix_manifest.yaml`:

- `hand_type` —— `right`(CAN id `0x27`)或 `left`(`0x28`)。取错则灵巧手不会
  应答,init 会在回读状态时失败。
- `can_iface` / `baudrate` —— 默认 `can0`、1 Mbps。

技能没有配置项(`config: {}`)—— 舞步、时长、手势名与保持时长都是逐次调用的参数。

## 构建与运行

```bash
rbnx build -f robonix_manifest.yaml     # 拉取两个包并执行各自的 codegen
rbnx boot  -f robonix_manifest.yaml     # 拉起整套栈,直到 Ctrl-C
```

然后在另一个终端:

```bash
rbnx caps -v                # 列出所有能力及其 provider 状态
rbnx tools                  # pilot 可调用的 MCP 工具
rbnx chat                   # 与机器人对话
```

`rbnx shutdown` 用于拆除由 `rbnx boot` 拉起的栈。

改动某个包仓的代码后,必须清掉缓存检出,否则起来的仍是旧副本:

```bash
rbnx clean -f robonix_manifest.yaml --cache
rbnx build -f robonix_manifest.yaml
```

## 手体模型

`soma.yaml` 描述唯一的身体部件 —— 灵巧手 —— 以 `hand_base_link` 为根,列出六个
驱动轴以及服务它们的契约。该文件原样提供给 pilot 作为 LLM 的身体上下文。

`urdf/linkerhand_o6_right.urdf` 是独立的右手模型,由 BeingBeyond D1 整机 URDF
派生而来 —— D1 装的正是同一只 Linker 六轴手:去掉机械臂、头部与底座连杆,并把
`hand_base_link` 提升为根。关节名与原语通过 `hand/info` 上报的轴名一致。远端关节
是 `mimic` —— 六个驱动器,每个远端连杆机械地随其近端关节运动。厂商的 Python 与
ROS2 SDK 都没有提供 O6 的 URDF,所以这份是派生而非导入。

`soma.yaml` 里的 footprint 是手掌基座自身的静态凸包,不是可行驶底盘;soma 会校验
footprint 包住原点,而本部署没有底盘。

## 仓库结构

```
robonix_manifest.yaml     # 部署什么,用什么配置
soma.yaml                 # 提供给 pilot 的手体模型
urdf/
  linkerhand_o6_right.urdf
  meshes/right_hand/*.STL
.env.example              # LLM 端点 + 可选的 CAN 提权密码
```

`rbnx-boot/`(拉取的包与运行日志)已被 git 忽略。

## 量纲

所有手部数值都按轴归一化到 **[0, 1]**:位置 `0` = 张开,`1` = 闭合;速度与力矩
上限 `0` = 最小,`1` = 最大。O6 固件的 0–255 原始值 —— 以及其位置值反向的极性
—— 都在原语包内部完成换算。

## 安全

- 首次运行前先固定好灵巧手;跳舞时五指会同时运动。
- 首次开合前用 `set_joint_torque_limits` 降低力矩上限,避免夹伤手指或损坏指节。
- 每段舞蹈结束时、出错时、以及关停时,手都会被命令到完全张开 —— 绝不会停在半握
  状态。`make_gesture` 不带保持时长时会有意保持姿态,再调用一次 `open_palm` 松开。
- 栈运行期间,手和物体请远离手指。

## 许可

MulanPSL-2.0

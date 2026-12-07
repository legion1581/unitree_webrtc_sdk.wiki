# Porting from unitree_sdk2py

`unitree_webrtc_sdk` keeps the module layout, class names, method names, arguments and return values of `unitree_sdk2py`. Porting a high-level DDS program usually takes three edits:

1. Replace the import prefix `unitree_sdk2py` with `unitree_webrtc_sdk`.
2. Replace `ChannelFactoryInitialize(0, "eth0")` with a `RobotConnection` and `ChannelFactoryInitialize(conn)`.
3. Drop the IDL type imports. Messages are dicts with attribute access, and the type argument is ignored.

## Side by side

DDS (`unitree_sdk2py`):

```python
import time
from unitree_sdk2py.core.channel import ChannelFactoryInitialize, ChannelSubscriber
from unitree_sdk2py.idl.unitree_go.msg.dds_ import SportModeState_
from unitree_sdk2py.go2.sport.sport_client import SportClient

ChannelFactoryInitialize(0, "eth0")

def on_state(msg: SportModeState_):
    print(msg.position, msg.imu_state.rpy)

sub = ChannelSubscriber("rt/sportmodestate", SportModeState_)
sub.Init(on_state, 10)

sport = SportClient()
sport.SetTimeout(10.0)
sport.Init()
sport.StandUp()
for _ in range(40):
    sport.Move(0.3, 0, 0)
    time.sleep(0.05)
sport.StopMove()
```

WebRTC (`unitree_webrtc_sdk`):

```python
import time
from unitree_webrtc_sdk import RobotConnection
from unitree_webrtc_sdk.core.channel import ChannelFactoryInitialize, ChannelSubscriber
from unitree_webrtc_sdk.go2.sport.sport_client import SportClient

conn = RobotConnection("192.168.123.161", aes_key="<32 hex chars>").connect()
ChannelFactoryInitialize(conn)

def on_state(msg):                                   # msg is a Msg (dict + attributes)
    print(msg.position, msg.imu_state.rpy)

sub = ChannelSubscriber("rt/sportmodestate")         # forwarded as rt/lf/sportmodestate
sub.Init(on_state, 10)

sport = SportClient()
sport.SetTimeout(10.0)
sport.Init()
sport.StandUp()
for _ in range(40):
    sport.Move(0.3, 0, 0)
    time.sleep(0.05)
sport.StopMove()

conn.close()
```

## Module map

| unitree_sdk2py | unitree_webrtc_sdk |
|---|---|
| `unitree_sdk2py.core.channel` | `unitree_webrtc_sdk.core.channel` (also exported from the package root) |
| `unitree_sdk2py.rpc.internal` | `unitree_webrtc_sdk.rpc.internal` |
| `unitree_sdk2py.comm.motion_switcher.motion_switcher_client` | `unitree_webrtc_sdk.comm.motion_switcher.motion_switcher_client` |
| `unitree_sdk2py.go2.sport.sport_client` / `sport_api` | `unitree_webrtc_sdk.go2.sport.sport_client` / `sport_api` |
| `unitree_sdk2py.go2.vui.vui_client` | `unitree_webrtc_sdk.go2.vui.vui_client` |
| `unitree_sdk2py.go2.robot_state.robot_state_client` | `unitree_webrtc_sdk.go2.robot_state.robot_state_client` |
| `unitree_sdk2py.go2.obstacles_avoid.obstacles_avoid_client` | `unitree_webrtc_sdk.go2.obstacles_avoid.obstacles_avoid_client` |
| `unitree_sdk2py.go2.video.video_client` | `unitree_webrtc_sdk.go2.video.video_client` |
| `unitree_sdk2py.idl.*` | not needed (messages are `Msg` dicts) |

Clients that are not in the official Python SDK live next to these under `unitree_webrtc_sdk.go2.*`: `audiohub`, `bashrunner`, `config`, `utrack`, `programming_actuator`, `fourg`, `gpt`, `pet`, `remote_connection`, `lidar`, `wireless_controller`. Some of them follow the C++ SDK classes of the same name (`ConfigClient`, `BashRunnerClient`, `UtrackClient`).

## Topic names

| DDS topic | Over WebRTC |
|---|---|
| `rt/lowstate` | Translated to `rt/lf/lowstate`, a low-rate copy of `LowState_` |
| `rt/sportmodestate` | Translated to `rt/lf/sportmodestate`, a low-rate copy of `SportModeState_` |
| `rt/wirelesscontroller` | Same name. Publishing works (virtual remote). |
| `rt/utlidar/switch`, `rt/uwbstate`, `rt/servicestate`, ... | Same name, if the bridge forwards it |
| `rt/lowcmd` | Not available |

Only topics the robot's bridge forwards are reachable. The full list for a firmware is on its Topics page, for example [Go2 1.1.15 Topics](Go2-1.1.15-Topics).

## Behaviour differences

| Topic | DDS | WebRTC |
|---|---|---|
| Setup | `ChannelFactoryInitialize(domain, interface)` | `ChannelFactoryInitialize(conn)`, or pass `connection=` to each object |
| Default RPC timeout | 1 s | 5 s (`RobotConnection(request_timeout=...)`, or `SetTimeout` per client) |
| Long actions | Client times out unless you raise the timeout | Clients raise the timeout for actions the robot answers late (gestures, dances) |
| Message type | IDL dataclass | `Msg` (dict with attribute access) |
| State topic rate | `rt/sportmodestate` and `rt/lowstate` at full rate | Low-rate `lf` copies |
| Handler thread | DDS listener thread | Connection's event-loop thread; no blocking client calls inside it |
| Async API | none | `Async*Client` twins of every client |
| Several robots | one DDS domain per process | one `RobotConnection` per robot, see [Multi-Robot](Multi-Robot) |
| Lease (`enableLease`) | supported | Accepted and ignored |

## What is not available over WebRTC

- **Low-level control.** `rt/lowcmd` is not forwarded, so `LowCmd_` motor control cannot be done over WebRTC. Use DDS on the robot's Ethernet for that.
- **Full-rate state.** `rt/lowstate` and `rt/sportmodestate` arrive only as their low-rate `lf` copies.
- **Services outside the bridge's list.** The bridge forwards a fixed set of RPC services. Others, for example `slam_operate`, cannot be reached. The firmware overview page lists the reachable services, for example [Go2 1.1.15](Go2-1.1.15#services).
- **Raw point clouds.** `rt/utlidar/cloud` and similar DDS topics are not forwarded. The lidar is available as the compressed voxel map (see [Go2 1.1.15 Lidar](Go2-1.1.15-Lidar)).
- **Leases.** `WaitLeaseApplied` and lease ids are not used.

## Firmware differences you will meet when porting

These are firmware facts, not WebRTC limits, but they affect old Go2 sport code:

- On Go2 firmware 1.1.15 the only motion mode is `mcf`. `MotionSwitcherClient().SelectMode("normal")` returns `7004`.
- The legacy `SwitchGait`, `BodyHeight`, `FootRaiseHeight`, `TrajectoryFollow` and `GetState` calls do not exist or do nothing on `mcf`. Read state from `rt/sportmodestate` instead. See [Go2 1.1.15 Sport](Go2-1.1.15-Sport).
- Flips and AI modes use the `20xx` api_ids on `mcf` (for example `BackFlip` is 2043).

## Extensions

Methods that `unitree_sdk2py` does not have are marked *extension* on the firmware pages, for example `SportClient.RageMode`, `VuiClient.SetLed` and `MotionSwitcherClient.SetDefaultMode`. Every client also has `CallApi(apiId, parameter)` for raw api_ids.

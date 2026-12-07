# Go2

API reference for Unitree **Go2** (Air, Pro, EDU) on its latest firmware.

## Requirements

| | |
|---|---|
| Connection | `LocalAP`, `LocalSTA` or `Remote`; see [Getting Started](Getting-Started#connection-methods) |
| AES key | **Required** for `LocalAP` and `LocalSTA`: the robot's AES-128 key as 32 hex chars (`aes_key=`). See [The AES key](Getting-Started#the-aes-key). |
| Peers | One WebRTC client at a time. Close the Unitree app first, otherwise `connect()` raises `RobotBusyError`. |
| Motion mode | `mcf`, the only mode. `sport` is served only while `mcf` is active (the default at boot). |
| `RobotConnection(robot=...)` | `"Go2"` (the default) |

```python
from unitree_webrtc_sdk import RobotConnection, ChannelFactoryInitialize

conn = RobotConnection("192.168.123.161", aes_key="<32 hex chars>").connect()   # STA
# conn = RobotConnection(method="LocalAP", aes_key="<32 hex chars>").connect()  # robot hotspot, 192.168.12.1
ChannelFactoryInitialize(conn)
```

Every client below exists as a blocking class (`SportClient`) and an async twin with the same methods (`AsyncSportClient`). Every client accepts `connection=` as its first argument and needs `Init()` before use. The pages document the blocking signatures.

## Services

The bridge forwards exactly these RPC services (`rt/api/<service>/request`). Services that are not in this list (for example `slam_operate`) cannot be reached over WebRTC.

| Service | Client class | Module | Page | In unitree_sdk2py |
|---|---|---|---|---|
| `sport` | `SportClient` | `go2.sport.sport_client` | [Sport](Go2-Sport) | yes (+ extensions) |
| `motion_switcher` | `MotionSwitcherClient` | `comm.motion_switcher.motion_switcher_client` | [Motion Switcher](Go2-Motion-Switcher) | yes (+ extensions) |
| `vui` | `VuiClient` | `go2.vui.vui_client` | [VUI](Go2-VUI) | yes (+ extensions) |
| `audiohub` | `AudioHubClient` | `go2.audiohub.audiohub_client` | [Audio Hub](Go2-Audio-Hub) | no |
| `videohub` | `VideoClient` | `go2.video.video_client` | [Video](Go2-Video) | yes |
| `robot_state` | `RobotStateClient` | `go2.robot_state.robot_state_client` | [Robot State](Go2-Robot-State) | yes |
| `obstacles_avoid` | `ObstaclesAvoidClient` | `go2.obstacles_avoid.obstacles_avoid_client` | [Obstacles Avoid](Go2-Obstacles-Avoid) | yes |
| `config` | `ConfigClient` | `go2.config.config_client` | [Config](Go2-Config) | no (C++ SDK) |
| `bashrunner` | `BashRunnerClient` | `go2.bashrunner.bashrunner_client` | [Bash Runner](Go2-Bash-Runner) | no (C++ SDK) |
| `assistant_recorder` | `AssistantRecorderClient` | `go2.bashrunner.bashrunner_client` | [Bash Runner](Go2-Bash-Runner#assistantrecorderclient) | no |
| `uwbswitch` | `UtrackClient` | `go2.utrack.utrack_client` | [UWB Tracking](Go2-UWB-Tracking) | no (C++ SDK) |
| `programming_actuator` | `ProgrammingActuatorClient` | `go2.programming_actuator.programming_actuator_client` | [Programming Actuator](Go2-Programming-Actuator) | no |
| `fourg_agent` | `FourGClient` | `go2.fourg.fourg_client` | [4G](Go2-4G) | no |
| `gpt` | `GptClient` | `go2.gpt.gpt_client` | [GPT](Go2-GPT) | no |
| `pet` | `PetClient` | `go2.pet.pet_client` | [Pet](Go2-Pet) | no |
| `rm_con` | `RemoteConnectionClient` | `go2.remote_connection.remote_connection_client` | [Remote Connection](Go2-Remote-Connection) | no |
| `gas_sensor` | none | | | no. The bridge lists it, but no service answers it; requests time out. |

All module paths are relative to `unitree_webrtc_sdk.`.


### Common service behaviour

| Behaviour | Services |
|---|---|
| Answer api_id 1 (`GetServerApiVersion`) with their version string; unknown api_ids give `3203`; no-reply requests get no response | `motion_switcher`, `robot_state`, `config`, `obstacles_avoid`, `uwbswitch` |
| Do not answer api_id 1 or unknown api_ids at all (client timeout `3104`); some reply even when `noreply` is set | `vui`, `audiohub`, `videohub`, `bashrunner`, `assistant_recorder`, `programming_actuator`, `fourg_agent`, `gpt`, `rm_con` |
| Answer every request, including unknown api_ids, with code 0 and a status in the payload | `pet` |

## Topics

| Topic | Content | Page |
|---|---|---|
| `rt/lowstate` → `rt/lf/lowstate` | IMU, motors, battery, foot force (low rate) | [Topics](Go2-Topics#rtlowstate) |
| `rt/sportmodestate` → `rt/lf/sportmodestate` | Body state and current motion mode (low rate) | [Topics](Go2-Topics#rtsportmodestate), [Sport](Go2-Sport#current-motion-mode) |
| `rt/multiplestate` | Volume, brightness, speed level, avoidance/UWB switches | [Topics](Go2-Topics#rtmultiplestate) |
| `rt/servicestate` | Service status reports | [Robot State](Go2-Robot-State) |
| `rt/utlidar/voxel_map_compressed`, `rt/utlidar/robot_pose`, `rt/utlidar/lidar_state`, `rt/utlidar/switch` | Lidar voxel map, odometry, lidar status, on/off | [Lidar](Go2-Lidar) |
| `rt/uwbstate`, `rt/uwbswitch` | UWB tag state, follow switch | [UWB Tracking](Go2-UWB-Tracking) |
| `rt/wirelesscontroller` | Virtual remote (publish) | [Wireless Controller](Go2-Wireless-Controller) |
| `rt/audiohub/player/state` | Audio player state | [Audio Hub](Go2-Audio-Hub) |
| `rt/selftest` | Self-test output | [Bash Runner](Go2-Bash-Runner) |
| `rt/gptflowfeedback`, `rt/pet/flowfeedback` | Assistant answers | [GPT](Go2-GPT), [Pet](Go2-Pet) |

The complete list, with fields, is on [Topics](Go2-Topics). Camera and audio are media tracks: [Media](Go2-Media).

## Not available over WebRTC

- `rt/lowcmd` (low-level motor control) and the full-rate `rt/lowstate` / `rt/sportmodestate`.
- RPC services outside the list above, for example `slam_operate`.
- The motion modes `normal`, `ai` and `advanced` (`SelectMode` returns `7004`), and with them `SwitchGait`, `BodyHeight`, `FootRaiseHeight`, `TrajectoryFollow` and a working `GetState`.

## Examples

The repository's `examples/go2/` folder has one script per area: `sport_client.py`, `vui_client.py`, `audiohub_client.py`, `front_camera.py`, `lidar_stream.py`, `lowstate.py`, `obstacles_avoid_client.py`, `robot_state_client.py`, `wireless_controller.py`. `examples/common/` covers async use, several robots and fault reports.

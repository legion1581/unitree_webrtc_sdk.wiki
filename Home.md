# unitree_webrtc_sdk

`unitree_webrtc_sdk` is a Python SDK for Unitree robots that talks to the robot over **WebRTC** instead of DDS.

Its client classes mirror [`unitree_sdk2py`](https://github.com/unitreerobotics/unitree_sdk2_python) one-to-one: the same module paths, class names, method names, arguments and return values. A request is the same `Request_` JSON that the DDS SDK sends. The SDK carries it over the robot's `webrtc_bridge` data channel and uses the pip package [`unitree_webrtc_connect`](https://github.com/legion1581/unitree_webrtc_connect) as transport.

You can therefore use the SDK API from any machine that can reach the robot: over the robot's Wi-Fi hotspot, over your LAN, or over the Internet through Unitree's cloud relay. No Ethernet cable, DDS domain or network-interface setup is needed.

| | |
|---|---|
| Implemented robots | **Go2** |
| Planned | G1, R1, H2, As2 |
| Python | 3.10 or newer |
| Transport | `unitree_webrtc_connect >= 2.3.0` |

## Install

```sh
pip install unitree-webrtc-sdk
```

Optional extras:

| Extra | Installs | Needed for |
|---|---|---|
| `audio` | `pydub` (also needs `ffmpeg` on the system) | Uploading mp3/ogg/... with `AudioHubClient`. WAV files work without it. |
| `video` | `opencv-python` | The live-view example. `VideoStream` itself does not need OpenCV. |

```sh
pip install "unitree-webrtc-sdk[audio,video]"
```

## Thirty-second example

```python
from unitree_webrtc_sdk import RobotConnection, ChannelFactoryInitialize
from unitree_webrtc_sdk.go2.vui.vui_client import VuiClient

conn = RobotConnection("192.168.123.161", aes_key="<32 hex chars>").connect()
ChannelFactoryInitialize(conn)          # DDS: ChannelFactoryInitialize(0, "eth0")

vui = VuiClient()
vui.Init()
print(vui.GetVolume())                  # (0, 5)
conn.close()
```

## Robots

The SDK targets the latest firmware of every robot.

| Robot | Status | Docs |
|---|---|---|
| Go2 (Air / Pro / EDU) | supported | [Go2](Go2) |
| G1 | planned | |
| R1 | planned | |
| H2 | planned | |
| As2 | planned | |

## General pages

These pages apply to every robot.

- [Getting Started](Getting-Started): connection methods, `RobotConnection`, the AES key, blocking and async clients, logging.
- [Core API](Core-API): reference for `RobotConnection`, the common client methods, `Msg`, errors and logging.
- [Topics and Streams](Topics-and-Streams): `ChannelSubscriber` / `ChannelPublisher`, message objects, threading rules.
- [Porting from unitree_sdk2py](Porting-from-unitree_sdk2py): side-by-side DDS and WebRTC code, and what is not available.
- [Multi-Robot](Multi-Robot): several robots from one program, async concurrency.

## Return-value convention

Like `unitree_sdk2py`, every request method returns the RPC status code (`0` = success), and every getter returns `(code, value)`. A non-zero code is either a transport/client error (`31xx`), a server error (`32xx`) or a service-specific code. `rpc_error_description(code)` turns any of them into text. See each robot's *Error Codes* page, for example [Go2 Error Codes](Go2-Error-Codes).

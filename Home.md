# unitree_webrtc_sdk

`unitree_webrtc_sdk` is a Python SDK for Unitree robots that talks to the robot over **WebRTC** instead of DDS.

Its client classes mirror [`unitree_sdk2py`](https://github.com/unitreerobotics/unitree_sdk2_python) one-to-one: the same module paths, class names, method names, arguments and return values. A request is the same `Request_` JSON that the DDS SDK sends. The SDK carries it over the robot's `webrtc_bridge` data channel and uses the pip package [`unitree_webrtc_connect`](https://github.com/legion1581/unitree_webrtc_connect) as transport.

You can therefore use the SDK API from any machine that can reach the robot: over the robot's Wi-Fi hotspot, over your LAN, or over the Internet through Unitree's cloud relay. No Ethernet cable, DDS domain or network-interface setup is needed.

| | |
|---|---|
| Implemented robots | **Go2** (firmware 1.1.15) |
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

## Choose your firmware

The API documentation is written per robot firmware, because services, api_ids and behaviour change between releases. Pick the firmware your robot runs. The Unitree app shows the installed firmware version in the robot's settings.

| Robot | Firmware | Status | Docs |
|---|---|---|---|
| Go2 | 1.1.15 | current | [Go2 firmware 1.1.15](Go2-1.1.15) |

## General pages

These pages apply to every robot and firmware.

- [Getting Started](Getting-Started): connection methods, `RobotConnection`, the AES key, blocking and async clients, logging.
- [Core API](Core-API): reference for `RobotConnection`, the common client methods, `Msg`, errors and logging.
- [Topics and Streams](Topics-and-Streams): `ChannelSubscriber` / `ChannelPublisher`, message objects, threading rules.
- [Porting from unitree_sdk2py](Porting-from-unitree_sdk2py): side-by-side DDS and WebRTC code, and what is not available.
- [Multi-Robot](Multi-Robot): several robots from one program, async concurrency.

## Return-value convention

Like `unitree_sdk2py`, every request method returns the RPC status code (`0` = success), and every getter returns `(code, value)`. A non-zero code is either a transport/client error (`31xx`), a server error (`32xx`) or a service-specific code. `rpc_error_description(code)` turns any of them into text. See the firmware's *Error Codes* page.

## Adding a firmware to the docs

Each firmware has its own set of pages, named `<Robot>-<firmware>-<Area>` (for example `Go2-1.1.15-Sport`), plus a landing page `<Robot>-<firmware>`. To document a new firmware:

1. Copy every `Go2-1.1.15*.md` file to the new prefix, for example `Go2-1.1.16*.md`.
2. In the copies, replace `1.1.15` with the new version and edit what changed.
3. Add a row to the table above and mark the old row as `previous`.
4. In `_Sidebar.md`, add a new `<details>` block (a commented template is already there) and change the old block from `<details open>` to `<details>`.

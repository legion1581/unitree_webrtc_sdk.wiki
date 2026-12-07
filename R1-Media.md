# Media · R1

Live camera video over the WebRTC video track.

| Class | Module | Direction | On R1 |
|---|---|---|---|
| `VideoStream` | `unitree_webrtc_sdk.media` | robot → you | Head camera, H.264 1280×720, decoded to `av.VideoFrame` |
| `AudioReceiver` | `unitree_webrtc_sdk.media` | robot → you | **Not available**: no microphone frames arrive |
| `AudioPlayer` | `unitree_webrtc_sdk.media` | you → robot | **Not available**: the audio is not played |

R1 does not run the service that carries the WebRTC audio tracks, so `AudioReceiver.Start()` and `AudioPlayer.Play()` succeed but nothing is received or played. To play sound on R1, use:

- [`AudioClient.TtsMaker`](R1-Audio) for speech,
- [`AudioHubClient.UploadAudioFile`](R1-Audio-Hub) and `PlayByUUID` for your own audio files,
- [`AudioClient.PlayWavFile`](R1-Audio) for WAV files already on the robot.

## VideoStream

```python
VideoStream(connection=None, queue_len=1)
```

The class is the same as on Go2; see [Go2 Media](Go2-Media#videostream) for the full method table (`Start`, `Read`, `ReadFrame`, `frames()`, `Stop`, context manager). The robot sends video only after `Start()` switches the video channel on; `Stop()` switches it off. Decoding uses `aiortc` / PyAV, which the transport installs; `Read()` also needs numpy.

```python
import cv2
from unitree_webrtc_sdk import RobotConnection, ChannelFactoryInitialize
from unitree_webrtc_sdk.media import VideoStream

conn = RobotConnection.from_env(robot="R1").connect()
ChannelFactoryInitialize(conn)

with VideoStream() as stream:
    while True:
        img = stream.Read(timeout=2)            # BGR numpy array, 1280x720
        if img is None:
            continue
        cv2.imshow("r1", img)
        if cv2.waitKey(1) & 0xFF == 27:         # Esc
            break
cv2.destroyAllWindows()
conn.close()
```

For single snapshots, use `VideoClient.GetImageSample()` ([Video](R1-Video)).

## Low-level access

`RobotConnection.add_frame_listener("video", cb)` and `set_media_channel("video", on)` are the primitives behind `VideoStream`. See [Core API](Core-API#media-low-level).

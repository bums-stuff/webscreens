# WebScreens

WebScreens is a simple screen recorder that runs in Microsoft Edge or Google Chrome. It can record your screen with optional system audio, microphone and camera.

## Files

| File | What it is |
|---|---|
| `WebScreens.html` | The whole app in one file. Open it in Edge or Chrome. |
| `WebScreens.exe` | A 64-bit Windows launcher that opens the app in its own window. It needs Edge or Chrome. |
| `logo.png` | The app logo. |

## How to record

1. Open `WebScreens.exe` or `WebScreens.html`.
2. Switch on **System audio**, **Microphone** or **Camera** if you want them. They're off by default. The screen is always recorded.
3. Click **Start recording** and choose what to share. For system audio, also turn on audio sharing in that window.
4. Click **Stop**, then **Save recording**. The file is MP4 if your browser supports it, otherwise WebM.

Save before you close the app or start another recording, or the recording is lost.

With the camera on, your face appears in the top-left corner of the video.

## Video size

Click the screen icon next to **Settings**. Choose Match screen, 1080p, 720p, 480p, Vertical, Square or 4:3, or enter your own width and height. Black bars fill any space when the shapes don't match.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Alt + R | Start recording |
| Alt + P | Pause or resume |
| Alt + S | Stop |
| Alt + D | Save recording |
| Alt + , | Open or close Settings |

You can change these in **Settings**. They only work while the WebScreens window is focused. In a normal browser tab, Alt + D may jump to the address bar instead.

## Themes

Settings includes System, Light, Dark, Ocean, Forest and Sunset. You can also make your own by naming it and picking colors.

## Troubleshooting

- **Windows protected your PC:** the `.exe` isn't code-signed. If you trust where you got it, click **More info**, then **Run anyway**.
- **Recording won't start:** allow screen, microphone and camera access when asked, or switch off a device you don't have.
- **No system audio:** turn on audio sharing in the share window. Not every browser and share type supports it.

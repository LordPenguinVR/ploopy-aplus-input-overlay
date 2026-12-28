# Ploopy A+ for OBS Input Overlay

**Version 1.0** — December 2026

![Ploopy A+ overlay](images/overlay.png)

![Overlay in a game](images/ingame.png)

Texture and config for the [Ploopy A+](https://github.com/ploopyco/aplus-trackball) trackball in the [Input Overlay](https://github.com/univrsal/input-overlay) OBS plugin.

Shows the eight buttons and a green dot that follows the trackball. Pressed buttons turn blue and stay in place.

## Install

1. Install [Input Overlay](https://obsproject.com/forum/resources/input-overlay.552/) for OBS (v5 or newer).
2. Unzip this release. Keep `ploopy_keymap.png` and `ploopy_keymap.json` in the same folder.
3. In OBS, add a source and choose **Input Overlay**.
4. Set **Overlay image** to `ploopy_keymap.png`.
5. Set **Overlay config** to `ploopy_keymap.json`.
6. Click **Refresh**, then **OK**.

Use both files from this release together. The JSON only lines up with this image.

## Buttons

Mapped for the default right-handed A+ keymap.

| Button | Action | Shows in OBS |
|---|---|---|
| Top left | Back (mouse button 4) | Yes |
| Top middle left | Forward (mouse button 5) | Yes |
| Top middle right | Drag scroll | No |
| Top right | Right click | Yes |
| Middle left | Left click | Yes |
| Middle right | Middle click | Yes |
| Bottom left circle | Gesture (hold, then move the ball) | No |
| Bottom right circle | Control layer | No |

Drag scroll, gesture, and the control layer never send a click to Windows. They only change what the trackball does, so Input Overlay cannot light them up on the default firmware.

To show one of those, change it in [VIA](https://ploopyco.github.io/aplus-trackball/appendices/via/) to a real mouse button or a keyboard key, then set that element's `code` in `ploopy_keymap.json`.

## Mouse dot

The green dot sits in the ring and moves with the ball. `mouse_radius` in the config is `220`, which reaches the inside of the ring. Raise it if you want the dot to travel further.

## Files

| File | Role |
|---|---|
| `ploopy_keymap.png` | Texture atlas (device, button states, movement dot) |
| `ploopy_keymap.json` | Input Overlay config (schema version 5.0.8) |

## License

MIT. The Ploopy name and A+ product belong to Ploopy.

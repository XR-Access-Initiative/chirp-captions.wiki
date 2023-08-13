The following caption options are available in Chirp. There are common options that apply to all positioning modes, and options that are specific to each positioning mode. Caption options can be set in the Editor using the inspector or during runtime via a script.

## Common Options

| Option | Description |
| ---| --- |
| Font Asset | TextMeshPro font asset the caption font. |
| Font Size | Size of the font in points. |
| Font Color | Color of the caption font. |
| Outline Width | Width of the caption outline or border. Set to `0` for no outline. |
| Outline Color | Color of the caption outline. |
| Background Material | The material that is applied to the caption background. Set to `None` for no background. |
| Reduced Motion | Global option to reduce animations and motion in caption renderers. |
| Extend Duration | Number of seconds that captions should stay on screen after the caption's original duration. |

## Rendering Mode Options

### Head Locked

| Option | Description |
| --- | --- |
| Lag | Delay with which captions follow the user's view. |
| X Axis Tilt | Adjust how head locked captions are tilted along the horizontal axis. |
| Default Caption Distance | Distance at which captions appear from the user's head. |
| Canvas Scale | Scale factor that is applied to the Canvas component on which captions are rendered. |
| Lock Z Rotation | If enabled, captions do not tilt along the Z axis to match the user's head tilt. |
| Caption Layer Name | The Unity layer name that is applied to captions. This needs to match the name of the layer that is manually created when Chirp is added to a project. |
| Reposition Delay | Delay after which captions are re-positioned to fit the [Safe Area](https://github.com/XR-Access-Initiative/chirp-captions/wiki/Concepts#safe-area) when a new caption is added. |
| Caption Move Duration | Duration of animation when captions are re-positioned. |
| Caption Gap | Gap between two separate captions. |
| Reserved Space Lines | Number of lines that are left blank at the bottom of the Safe Area. This is to accommodate new captions without frequent re-positioning. |
| Show Source Label | If enabled, the CaptionSource component's source label is displayed before each caption for speaker identification. |
| Show Indicator Arrows | If enabled, arrows appear on either side of each caption to indicate where the caption's source is located. |
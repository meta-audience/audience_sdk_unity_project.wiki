## Description
> If game developers want to move audience camera, they can:
>   1. Make a class which inherits CameraMoveAlgorithmBase.
>   2. Calculate the world coordinates.
>   3. Set the rotation/position to the audience cameras by calling `MoveCameras(rotation, position)`.
>
> Game developers can do these calculations in Update(), LateUpdate() or FixedUpdate(), etc...  
> Please refer to examples: `DefaultDockCameraAlgorithm.cs` or `DefaultFollowCameraAlgorithm.cs`.

# protected void MoveCameras(Quaternion rotation, Vector3 position, bool allowSceneSettingsOffset)

## Description
> Move cameras to specific world space rotation and position.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Quaternion  | rotation|
> | Vector3  | position|
> | Boolean | allowSceneSettingsOffset |
>
> * rotation : Input the rotation of the camera in world space.  
> * position : Input the position of the camera in world space.  
> * allowSceneSettingsOffset : Make the camera to a specific position and rotation and keep the scene setting offset (rotation and position) on the audience website after moving.

## Error Code & Message
> None

## Example
```C#
public class DefaultFollowCameraAlgorithm : CameraMoveAlgorithmBase
{
        protected override void Start()
        {
            base.Start();
            if (this._followTarget) {
                this.MoveCameras(this._followTarget.rotation, this._followTarget.position, false);
                // Do something init move algorithm
            }
        }

        private void FixedUpdate()
        {
            if (this._followTarget)
            {
                // Calculate target rotation and position then call MoveCameras.
                this.MoveCameras(rotation, position, false);
                this._lastRotation = rotation;
                this._lastPosition = position;
            }
        }
}
```

## Description
> If game developers want to move audience camera, they can:
>   1. Extend CameraMoveAlgorithmBase.
>   2. Calculate the world coordinates.
>   3. Set the information to the audience camera by calling `MoveCameras(rotation, positon)`.
>
> Game developers can do these calculations in Update(), LateUpdate() or FixedUpdate(), etc...  
> You can refer to example : `DefaultDockCameraAlgorithm.cs` or `DefaultFollowCameraAlgorithm.cs`.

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
> * rotation : Input the rotation of the Transform in world space.  
> * position : Input the position of the Transform in world space.  
> * allowSceneSettingsOffset : Make the camera to a specific position and rotation and keep the scene setting offset (rotation and position) on the audience Websiste after moving.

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

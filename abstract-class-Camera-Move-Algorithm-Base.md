## Description
> Game developers can extend this interface to define how to move streaming cameras.

# protected void MoveCameras(Quaternion rotation, Vector3 position, bool allowSceneSettingsOffset)

## Description
> Move streaming cameras to the new world coordinates and assign the new amount of rotation.  
> parameter allowSceneSettingsOffset Move the camera to a specific position and rotation and   
> let the camera retain the scene setting offset (rotation and position) on the audience Websiste after it has been moved.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Quaternion  | rotation|
> | Vector3  | position|
> | Boolean | allowSceneSettingsOffset |

> rotation : input rotation of the Transform in world space.  
> position : input position of the Transform in world space.  
> allowSceneSettingsOffset : Move the camera to a specific position and rotation and let the camera retain the scene setting offset (rotation and position) on the audience Websiste after it has been moved.

## Error Code & Message
> None


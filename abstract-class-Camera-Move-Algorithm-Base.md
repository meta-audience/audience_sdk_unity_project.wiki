## Description
> 中文 : Game developers 可以繼承這個介面定義如何如何移動streaming cameras.  
> 英文 : Game developers can extend this interface to define how to move streaming cameras.

# protected void MoveCameras(Quaternion rotation, Vector3 position)

## Description
> 中文 : 移動streaming cameras 到新的世界座標, 並賦予新的旋轉量. 但streaming cameras仍保持它的相對座標跟旋轉量.  
> 英文 : Move streaming cameras to the new world coordinates and assign the new amount of rotation.  
> But streaming cameras still keep its relative coordinates and rotation.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Quaternion  | rotation|
> | Vector3  | position|

> rotation : input rotation of the Transform in world space.  
> position : input position of the Transform in world space.  

## Error Code & Message
> None


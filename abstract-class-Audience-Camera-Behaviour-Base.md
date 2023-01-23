## Description
> 中文 : Game developers 可以繼承這個介面定義camera 行為.  
> 英文 : Game developers can extend this interface to define camera behaviour.

# protected virtual void DelayedInit(AudienceSDK.Camera camera)  

## Description
> 中文 : 產生出一個 streaming camera 時, Game developers 可以override 該function, 在base class初始化過後, 對 streaming camera 做客製化的初始化.    
> 英文 : When a streaming camera is generated, the Game developers can override the function and initialize the streaming camera after the base class is initialized.  

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | AudienceSDK.Camera | camera |

> camera : camera settings from the audience scene setting.  

## Error Code & Message
> None

## Example
```C#
protected override void DelayedInit(AudienceSDK.Camera camera)
{
    base.DelayedInit(camera);
    // Do someting to initialze streaming cameras, like remove redundant components, 
    // or add camera post effects.  
}
```


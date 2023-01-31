## Description
> Game developers can extend this interface to define camera behaviour.

# protected virtual void DelayedInit(AudienceSDK.Camera camera)  

## Description
> When a streaming camera is generated, the Game developers can override the function and initialize the streaming camera after the base class is initialized.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | AudienceSDK.Camera | camera |
>
> camera : The settings of camera in the audience scene setting.  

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


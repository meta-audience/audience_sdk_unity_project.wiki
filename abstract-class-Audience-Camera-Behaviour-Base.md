## Description
> Game developers can extend this interface to define camera behaviour.

# protected virtual void DelayedInit(AudienceSDK.Camera camera)  

## Description
> When a streaming camera is generated, game developers may override this function to initialize the streaming camera. It would be called after the base class being initialized.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | AudienceSDK.Camera | camera |
>
> camera : The settings of a camera in the audience scene settings.  

## Error Code & Message
> None

## Example
```C#
protected override void DelayedInit(AudienceSDK.Camera camera)
{
    base.DelayedInit(camera);
    // Do something to initialize the streaming camera, like remove redundant components, 
    // or add camera post effects.  
}
```


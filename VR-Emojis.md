# public int RefreshSceneList()

## Description
> Get the newest scene setting from audience web server

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public void Refresh()
{
    var error_code = AudienceSDK.Audience.Context.RefreshSceneList();
    Debug.LogFormat("AudienceSDK.RefreshSceneList: {0}", error_code);
}
```

# public int LoadScene()

## Description
> Load the scene you want to start your live stream with

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | scene_id |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public void LoadScene()
{
    var error_code = AudienceSDK.Audience.Context.LoadScene(scene_id);
    Debug.LogFormat("AudienceSDK.LoadScene: {0}", error_code);
}
```

# public int UnloadScene()

## Description
> Unload the scene

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public void UnloadScene()
{
    var error_code = AudienceSDK.Audience.Context.UnloadScene();
    Debug.LogFormat("AudienceSDK.UnloadScene: {0}", error_code);
}
```

# public int Start()

## Description
> Start the live stream with the loaded scene

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public IEnumerator StartStreamCoroutine()
{
    Debug.LogFormat("AudienceSDK.Start");
    Task<int> task = Task.Run(() => AudienceSDK.Audience.Context.Start());

    while (!task.IsCompleted)
    {
        yield return null;
    }

    var error_code = task.Result;
    Debug.LogFormat("AudienceSDK.Start completed: {0}", error_code);
}
```

# public int Stop()

## Description
> Stop the live stream

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public IEnumerator StopStreamCoroutine()
{
    Debug.LogFormat("AudienceSDK.Stop");
    Task<int> task = Task.Run(() => AudienceSDK.Audience.Context.Stop());

    while (!task.IsCompleted)
    {
        yield return null;
    }

    var error_code = task.Result;
    Debug.LogFormat("AudienceSDK.Stop completed: {0}", error_code);
}
```
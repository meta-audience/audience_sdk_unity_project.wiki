# public int RefreshSceneList()

## Description
> Get the newest scene setting from audience web server

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | The user calls RefreshSceneList() again when the last RefreshSceneList is still being processed. |
> | 8| AudienceSDKNetworkError | Network error, please check the status code and error message in logs. |
> | 302| AudienceSDKNetworkError | User does not have permission to call refresh scene list. |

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
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call load scene in the unload state. |
> | 16| AudienceSDKAudioStreamError| Create audio stream error, please check the error code and error message in logs. |
> | 17| AudienceSDKVideoStreamError| Create video stream error, please check the error code and error message in logs. |


## Example
```C#
public void LoadScene()
{
    var error_code = AudienceSDK.Audience.Context.LoadScene(scene_id);
    Debug.LogFormat("AudienceSDK.LoadScene: {0}", error_code);
}
```

# public int SaveScene(bool forceUpdate)

## Description
> Save your scene to audence web server, forceUpdate is to make sure you want to overwrite the scene settings even if the scene settings have been modified such as audience scene settings webpage.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | bool | forceUpdate |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call save scene in the modified state. |
> | 8| AudienceSDKNetworkError | Network error, please check the status code and error message in logs. |
> | 300| AudienceSDKProfileHadBeenModified| User has modified the scene setting through the browser. |
> | 302| AudienceSDKForbidden | User does not have permission to call save scene. |


# public int Start()

## Description
> Start the live stream with the loaded scene

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call start in the loaded state. |
> | 8| AudienceSDKNetworkError | Network error, please check the status code and error message in logs. |
> | 302| AudienceSDKForbidden | User does not have permission to call start stream. |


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
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call stop in the started state. |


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

# public void GetUserChannelsPageURL(userChannelsPageURL, ref userChannelsPageURLBufferSize)

## Description
> Get user channgel page url, use this API to create a share link to share your live steam

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string | userChannelsPageURL |
> | int | userChannelsPageURLBufferSize |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 2| AudienceSDKNullPtr | User couldn't get user channels page URL in the started state. |

## Example
```C#
public void GetStreamUrl() {
    var userChannelsPageURLBufferSize = 1024;
    var userChannelsPageURL = new StringBuilder(userChannelsPageURLBufferSize);
    var rc = AudienceSDK.Audience.Context.GetUserChannelsPageURL(userChannelsPageURL, ref userChannelsPageURLBufferSize);
}
```
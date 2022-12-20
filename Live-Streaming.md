# public int RefreshSceneList()

## Description
> Get the newest scene setting from audience web server

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Error Message** |
> |:---|:---|
> | 401 | error message template |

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
> | **Error Code** | **Error Message** |
> |:---|:---|
> | 401 | error message template |

## Example
```C#
public void LoadScene()
{
    var error_code = AudienceSDK.Audience.Context.LoadScene(this.CachedProfiles[sceneIndex].SceneId);
                Debug.LogFormat("AudienceSDK.LoadProfile: {0}", error_code);
            }
            else
            {
                Debug.LogFormat("Scene:{0} not found.", configData.sceneName);
            }
        }
```

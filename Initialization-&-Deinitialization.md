# public int Initialize()

## Description
> Initailize the audience SDK

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |


## Example
```C#
public void Initialize()
{
    Debug.Log("Audience.Initialize();");
    AudienceSDK.Audience.Initialize();
}
```

# public int Deinitialize()

## Description
> Deinitialize the audience SDK

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public void OnApplicationQuit()
{
    Debug.Log("OnApplicationQuit()");
    AudienceSDK.Audience.Deinitialize();
}
```

# public int Login()

## Description
> login into audience web server, you have to login to get the scene list

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | account |
> | String | password |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call login in the logged out state. |
> | 8| AudienceSDKNetworkError | Network error, please check the status code and error message in logs. |
> | 10| AudienceSDKAccountDataError| User entered an incorrect user name or password. |

## Example
```C#
public void Login()
{
    var account = "test1";
    var password = "xxxxxxxx";
    var error_code = AudienceSDK.Audience.Context.Login(account, password);
    Debug.LogFormat("AudienceSDK.Login ({0}): {1}", account, error_code);
}
```

# public int Logout()

## Description
> Logout audience web server

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not call logout in the logged in state. |
> | 8| AudienceSDKNetworkError | Network error, please check the status code and error message in logs. |
> | 302| kAudienceSDKForbidden | User does not have permission to call logout. |

## Example
```C#
public void Logout()
{
    var error_code = AudienceSDK.Audience.Context.Logout();
    Debug.LogFormat("AudienceSDK.Logout: {0}", error_code);
}
```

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

# public int Dispose()

## Description
> Dispose(Uninitialize) the audience SDK

## Parameter
> None

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |

## Example
```C#
public void Uninitialize()
{
    Debug.Log("Audience.Dispose();");
    AudienceSDK.Audience.Dispose();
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

## Example
```C#
public void Logout()
{
    var error_code = AudienceSDK.Audience.Context.Logout();
    Debug.LogFormat("AudienceSDK.Logout: {0}", error_code);
}
```

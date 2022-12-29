# public Action<LogonState> LogonStateChanged :)

## Description
> Triggered when logon state changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | LogonState| logon_state |


# public Action<NativeUserData> LoginCompleted

## Description
> Triggered when login is completed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | NativeUserData | native_user_data |


# public Action LogoutCompleted

## Description
> Triggered when logout is completed

## Parameter
> None

# public Action<Scene> LoadSceneCompleted

## Description
> Triggered when load scene is completed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Scene| scene |


# public Action UnloadSceneCompleted

## Description
> Triggered when unload scene is completed

## Parameter
> None

# public Action<SceneListState> SceneListStateChanged

## Description
> Triggered when scene list state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | SceneListState| scene_list_state |
  

# public Action<StreamState> StreamStateChanged 

## Description
> Triggered when stream state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | StreamState| stream_state|


# public Action<string, SessionState> SessionStateChanged

## Description
> Triggered when session state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | session_state_name|
> | SessionState| session_state|


# public Action<SignalingConnectionState> SignalingConnectionStateChanged

## Description
> Triggered when signaling connection state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | SignalingConnectionState| signaling_connection_state_changed|


# public Action<string, string> SignalingServerConnectionFailed

## Description
> Triggered when signaling server connection failed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| error_code |
> | string| error_message |


# public Action<Scene> SaveSceneCompleted

## Description
> Triggered when save scene is completed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Scene| scene |

# Action<SceneState> SceneStateChanged

## Description
> Triggered when scene state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Scene| scene |

# public Action<Scene> SaveSceneCompleted

## Description
> Triggered when save scene is completed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Scene| scene |

# public Action<string, PeerInfoListChangedType, NativePeerInfo> PeerInfoListChanged

## Description
> Triggered when peer info list has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_id|
> | PeerInfoListChangedType| peer_info_list_changed_type|
> | NativePeerInfo| native_peer_info|

# public Action<ChatConnectionState> ChatConnectionStateChanged

## Description
> Triggered when chat connection state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | ChatConnectionState| chat_connection_state|

# public Action<string, PlatformConnectionState> PlatformConnectionStateChanged

## Description
> Triggered when platform connection state has changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| platform|
> | PlatformConnectionState| platform_connection_state|

# public Action<bool> ChatMuteEmojiChanged

## Description
> Triggered when chat mute emoji changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | bool | enable|

# public Action<int, string> LoadSceneFailed

## Description
> Triggered when load scene failed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | int | error_code|
> | string | error_message|

# public Action<int, string> UnloadSceneFailed

## Description
> Triggered when unload scene failed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | int | error_code|
> | string | error_message|


# public Action<string, string> DefaultAudioDeviceChanged

## Description
> Triggered when default audio device changed

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string | old_device_id|
> | string | new_device_id|

# public Action OnDefaultAudioDeviceChangedAlert

## Description
> Triggered when default audio device changed alert

## Parameter
> None

# public Action<string> OnScanSceneObjectError

## Description
> Triggered when scan scene object error

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string | object_id|

# public Action<int, string> ErrorOccured

## Description
> Triggered when error occurred

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | int | error_code|
> | string | error_message|


        






        


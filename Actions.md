# public Action<LogonState> LogonStateChanged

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

# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|

# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|
# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|
# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|
# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|
# Action<string, NativePeerCameraData> PeerCameraDataReceived

## Description
> Triggered when receiving peer camera data

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | string| peer_camera_id|
> | NativePeerCameraData| native_peer_camera_data|
        public Action<int, string> ErrorOccured { get; set; }

        
        



 
        public Action<string, NativePeerEmojiData> PeerEmojiDataReceived { get; set; }

        public Action<string, NativePeerMessageData> PeerMessageReceived { get; set; }

        public Action<ChatConnectionState> ChatConnectionStateChanged { get; set; }

        public Action<string, PlatformConnectionState> PlatformConnectionStateChanged { get; set; }

        public Action<bool> ChatMuteEmojiChanged { get; set; }

        public Action<string> ChatMessageReceived { get; set; }

        public Action<int, string> LoginFailed { get; set; }

        public Action<int, string> LogoutFailed { get; set; }

        public Action<int, string> LoadSceneFailed { get; set; }

        public Action<int, string> UnloadSceneFailed { get; set; }

        public Action<string, string> DefaultAudioDeviceChanged { get; set; }

        public Action OnDefaultAudioDeviceChangedAlert { get; set; }

        public Action<string> OnScanSceneObjectError { get; set; }
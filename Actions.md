  public Action<LogonState> LogonStateChanged { get; set; }

        public Action<int, string> ErrorOccured { get; set; }

        public Action<NativeUserData> LoginCompleted { get; set; }

        public Action LogoutCompleted { get; set; }

        public Action<Scene> LoadSceneCompleted { get; set; }

        public Action UnloadSceneCompleted { get; set; }

        public Action<SceneListState> SceneListStateChanged { get; set; }

        public Action<List<NativeSceneSummaryData>> RefreshSceneListCompleted { get; set; }

        public Action<StreamState> StreamStateChanged { get; set; }

        public Action<string, SessionState> SessionStateChanged { get; set; }

        public Action<SignalingConnectionState> SignalingConnectionStateChanged { get; set; }

        public Action<string, string> SignalingServerConnectionFailed { get; set; }

        public Action<Scene> SaveSceneCompleted { get; set; }

        public Action<SceneState> SceneStateChanged { get; set; }

        public Action<string, PeerInfoListChangedType, NativePeerInfo> PeerInfoListChanged { get; set; }

        public Action<string, NativePeerCameraData> PeerCameraDataReceived { get; set; }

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
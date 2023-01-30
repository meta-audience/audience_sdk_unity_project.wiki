# public int GetChatChannel(string platform, out AudienceSDK.ChatChannelList chatChannelList)

## Description
> Get the newest chat channel list from audience web server

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | platform |
> | out AudienceSDK.ChatChannelList | chatChannelList |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | User did not get chat channels in the logged in state. |
> | 13 | AudienceSDKDataNotFound | The Database did not find the user's chat channels. |
> | 301| AudienceSDKUnauthorized | User did not get chat channels in the logged in state. |
> | 302| AudienceSDKInvalidState | User does not have permission to get chat channels. |


# public int ConnectChatroom(string platform, string channel)

## Description
> connect to the chat room (youtube/twitch) with channel id acquired from the channel list

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | platform |
> | String | channel |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 22| AudienceNetworkTimeOut| Request connect chatroom but timeout. |

# public int DisconnectChatroom(string platform)

## Description
> Disconnect the chat room from the specified platform

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | String | platform |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 22| AudienceNetworkTimeOut| Request disconnect chatroom but timeout. |

# public int MuteEmoji(bool enable)

## Description
> mute/unmute emojis, if you mute the VR emojis, you won't receive any emojis even there are emojis sending from either of the chat platform

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | bool | enable |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
> | 1| AudienceSDKNotInited | The audience SDK did not call initialize() before. |
> | 7| AudienceSDKInvalidState | The mute status of User input is the same as the current status. |


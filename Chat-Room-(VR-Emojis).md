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


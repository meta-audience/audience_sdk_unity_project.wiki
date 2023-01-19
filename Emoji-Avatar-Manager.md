# public AudienceReturnCode SetEmojiAvatarFollowTarget(Transform target)

## Description
> 中文 : 設定一個目標讓 Emoji 的出生點圍繞在目標周圍並跟隨目標移動.  
> 英文 : Set a target for the Emoji spawners to surround and follow the target.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Transform | target |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |


# public AudienceReturnCode SetEmojiAvatarLookAtTarget(Transform target)

## Description
> 中文:設定一個目標讓 Emoji spawners面向它.  
> 英文:Set a target for Emoji spawners to face it.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | Transform | target |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |


# public AudienceReturnCode SetEmojiAvatarPositionGenerateAlgorithm(EmojiAvatarPositionGenerateAlgorithmBase algo)

## Description
> 中文:設定演算法決定 Emoji Spawners 的生成位置. 當不做任何設定時, audience 將使用預設的演算法..  
> 英文:Setting algorithm determines the generation position of Emoji Spawners. When nothing is set, the audience will use the default algorithm.

## Parameter
> | **Attribute** | **Parameter** |
> |:---|:---|
> | EmojiAvatarPositionGenerateAlgorithmBase | algo |

## Error Code & Message
> | **Error Code** | **Enumeration** | **Error Message** |
> |:---|:---|:---|
> | 0| AudienceSDKOk | ok |
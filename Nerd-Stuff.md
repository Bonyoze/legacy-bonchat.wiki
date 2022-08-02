## ConVars/ConCommands

|Realm|Name|Description
|-|-|-
|SERVER|bonchat_msg_max_length|Set the character limit of messages
|SERVER|bonchat_msg_max_attachments|Set the attachment limit of messages
|SERVER|bonchat_msg_cooldown|Set the message send cooldown in seconds
|CLIENT|bonchat_enable|Enable or disable BonChat
|CLIENT|bonchat_chat_tick|Play the chat "tick" sound when a player sends a message
|CLIENT|bonchat_max_messages|Set the max amount of messages that can be loaded in the chatbox
|CLIENT|bonchat_auto_dismiss|Automatically dismiss messages upon closing the chatbox
|CLIENT|bonchat_link_max_length|Set the character limit of links
|CLIENT|bonchat_show_images|Show image attachments
|CLIENT|bonchat_image_max_height|Set the max height for image attachments
|CLIENT|bonchat_show_tone_emojis|Show results for skin tone emojis when searching in the catalog
|CLIENT|bonchat_reload|Reloads the chatbox
|CLIENT|bonchat_clear|Empties the chatbox of any messages

## Message Class

|Method|Description
|-|-
|`Message:SetSender(Player ply)`|Sets the player that the message is sent by
|`Message:SetAttachments(table attachments)`|Set the attachments of the message
|`Message:AppendAttachment(number type, string value)`|Append an attachment to the message
|`Message:SetOptions(string...)`|Set options in the message
|`Message:SetDismissible([bool set])`|Makes the message able to be dismissed
|`Message:SetCentered([bool set])`|Makes the message appear horizontally centered<br>*(adds the `CENTER_CONTENT` and `CENTER_ATTACH` options)*
|`Message:SetUnselectable([bool set])`|Makes the message unable to be highlighted<br>*(adds the `NO_SELECT_CONTENT` and `NO_SELECT_ATTACH` options)*
|`Message:SetUntouchable([bool set])`|Makes any mouse interactions on the message non-functional<br>*(adds the `NO_TOUCH_CONTENT` and `NO_TOUCH_ATTACH` options)*
|`Message:ShowTimestamp([bool set])`|Adds a timestamp to the beginning of the message<br>*(adds the `SHOW_TIMESTAMP` option)*
|`Message:RemoveOptions(string...)`|Unsets options in the message
|`Message:GetArgs()`|Returns a table of arguments in the message
|`Message:GetOptions()`|Returns a table of options in the message
|`Message:GetPlayer()`|Returns the set player for the message
|`Message:AppendText(string str)`|Adds text to the message
|`Message:AppendColor(Color clr)`|Sets the color of following text in the message
|`Message:AppendEntity(entity ent)`|Adds any entity to the message<br>*(for null entities, just "NULL" will be added)*<br>*(for players, the name in their team color will be added)*<br>*(for other entities, just the class name will be added)*
|`Message:AppendType(any value)`|Attempts to add the value as text, a color, or an entity
|`Message:AppendMarkdown(string str)`|Adds text with markdown support
|`Message:AppendPlayer(string name [, Color clr] [, string steamID] )`|Adds text that gets parsed in the style of a player entity
|`Message:AppendArgs(any...)`|Equivalent to AppendType but multiple arguments are allowed

|Argument Type Enums|Description
|-|-
|TEXT|(default)
|COLOR|(default)
|ENTITY|(default)
|MARKDOWN|Text but with markdown support
|PLAYER|Mimics the styling for a player, but the name, color, and steam id can be specified

|Attachment Type Enums|Description
|-|-
|IMAGE|
|VIDEO|
|AUDIO|
|MODEL|
|TEXTURE|
|SOUND|

|Option Enums|Description
|-|-
|DISMISSIBLE|Make the message able to be dismissed
|CENTER_CONTENT|Horizontally center text content
|CENTER_ATTACH|Horizontally center attachments
|NO_SELECT_CONTENT|Make text content not able to be highlighted
|NO_SELECT_ATTACH|Make attachments not able to be highlighted
|NO_TOUCH_CONTENT|Prevent mouse interaction on text content
|NO_TOUCH_ATTACH|Prevent mouse interaction on attachments
|SHOW_TIMESTAMP|Add a timestamp to the start of the text content
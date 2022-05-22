## ConVars/ConCommands

|Realm|Name|Description
|-|-|-
|CLIENT|bonchat_enable|Enable (1) or disable (0) BonChat
|CLIENT|bonchat_reload|Reloads the chatbox
|CLIENT|bonchat_clear|Empties the chatbox of any messages

## Functions

|Function|Description
|-|-
|`BonChat.GetEnabled()`|Returns bool if BonChat is enabled
|`BonChat.OpenChat(number mode)`|Equivalent to **chat.Open()**
|`BonChat.CloseChat()`|Equivalent to **chat.Close()**
|`BonChat.EnableChat()`|Enables the chatbox panel<br>*(used by `bonchat_enable`)*
|`BonChat.DisableChat()`|Disables the chatbox panel<br>*(used by `bonchat_enable`)*
|`BonChat.ReloadChat()`|Reloads the chatbox panel<br>*(used by `bonchat_reload`)*
|`BonChat.ClearChat()`|Empties the chatbox of any messages<br>*(used by `bonchat_clear`)*
|`BonChat.InsertText(string text)`|Makes the client paste text into the chatbox entry
|`BonChat.Say(string text [, number mode] )`|Sends a chat message<br>*(equivalent to `say` or `say_team` but uses the value of `bonchat_msg_max_len`)*
|`BonChat.OpenURL(string url)`|Tries to open a url<br>*(essentially equivalent to `gui.OpenURL()`)*
|`BonChat.OpenPage(string url)`|Opens a url in the BonChat browser panel
|`BonChat.OpenImage(string url, number w, number h, number minW, number minH)`|Opens an image in the BonChat browser panel
|`BonChat.Message()`|Returns a Message object
|`BonChat.SendMessage(Message msg)`|Sends a message to the chatbox
|`BonChat.SendDefaultMsg(Message msg)`|Sends a message to the default chatbox<br>*(Note: may not look correct with `MARKDOWN` or `PLAYER` type)*
|`BonChat.SuppressDefaultMsg()`|Makes it so the next time `chat.AddText()` is called later that tick, the message won't be sent to the BonChat chatbox

## Message Class

|Method|Description
|-|-
|`Message:SetPlayer(Player ply)`|Sets the player that the message is sent by
|`Message:SetOptions(string...)`|Set options in the message
|`Message:SetCentered()`|Makes the message appear horizontally centered<br>*(adds the `CENTER_CONTENT` and `CENTER_ATTACH` options)*
|`Message:SetUnselectable()`|Makes the message unable to be highlighted<br>*(adds the `NO_SELECT_CONTENT` and `NO_SELECT_ATTACH` options)*
|`Message:SetUntouchable()`|Makes any mouse interactions on the message non-functional<br>*(adds the `NO_TOUCH_CONTENT` and `NO_TOUCH_ATTACH` options)*
|`Message:ShowTimestamp()`|Adds a timestamp to the beginning of the message<br>*(adds the `SHOW_TIMESTAMP` option)*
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

|Option Enums|Description
|-|-
|CENTER_CONTENT|Horizontally center text content
|CENTER_ATTACH|Horizontally center attachments
|NO_SELECT_CONTENT|Make text content not able to be highlighted
|NO_SELECT_ATTACH|Make attachments not able to be highlighted
|NO_TOUCH_CONTENT|Prevent mouse interaction on text content
|NO_TOUCH_ATTACH|Prevent mouse interaction on attachments
|SHOW_TIMESTAMP|Add a timestamp to the start of the text content
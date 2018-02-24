## Sending Messages to the Stream Chat
### Function
```C#
void SendStreamMessage(string message)
```
### Usage
```Python
Parent.SendStreamMessage("This is my message!")
```

## Sending Whispers to the Stream Chat (Only applicable to Twitch)
### Function
```C#
void SendStreamWhisper(string target, string message)
```
### Usage
```Python
Parent.SendStreamWhisper("ankhheart","This is my whisper!")
```

## Sending Messages to Discord (Only if the user has set up the bot for Discord)
### Function
```C#
void SendDiscordMessage(string message)
```
### Usage
```Python
Parent.SendDiscordMessage("This will appear on Discord")
```

## Sending DMs to Users on Discord
### Function
```C#
void SendDiscordDM(string target, string message)
```
### Usage
```Python
Parent.SendDiscordDM("ankhheart","You will receive this message!")
```
## Sending an event to Connected Overlays
### Function
```C#
void BroadcastWsEvent(string eventName, string jsonData)
```
### Usage
```Python
Parent.BroadcastWsEvent("EVENT_SHOW_COUNTER","{'show':false}")
```

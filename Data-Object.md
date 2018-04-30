# Variables
| Variable  | Usage |
| ------------- | ------------- |
| string User | data.User  |
| string UserName | data.UserName |
| string Message | data.Message |
| string RawData | data.RawData |
| string ServiceType | data.ServiceType |
| string ServiceType | data.ServiceType |

# Functions

## Check if The Incoming Data is a Chat Message
### Function
```C#
bool IsChatMessage()
```
### Use in Python
```python
result = data.IsChatMessage()
```

## Check if The Incoming Data is Raw unparsed data
### Function
```C#
bool IsRawData()
```
### Use in Python
```python
result = data.IsRawData()
```

## Check if The Message came from Twitch Chat
### Function
```C#
bool IsFromTwitch()
```
### Use in Python
```python
result = data.IsFromTwitch()
```

## Check if The Message came from Youtube Chat
### Function
```C#
bool IsFromYoutube()
```
### Use in Python
```python
result = data.IsFromYoutube()
```

## Check if The Message came from Mixer Chat
### Function
```C#
bool IsFromMixer()
```
### Use in Python
```python
result = data.IsFromMixer()
```

## Check if The Message came from Discord
### Function
```C#
bool IsFromDiscord()
```
### Use in Python
```python
result = data.IsFromDiscord()
```


## Check if The Message is a Whisper / DM
### Function
```C#
bool IsWhisper()
```
### Use in Python
```python
result = data.IsWhisper()
```

## Retrieve a Parameter at the specified index
### Function
```C#
string GetParam(int id)
```
### Use in Python
```python
result = data.GetParam(0)
```

## Retrieve the total amount of parameters
### Function
```C#
string GetParamCount()
```
### Use in Python
```python
result = data.GetParamCount()
```
## Getting a Random Number
### Function
```C#
int GetRandom(int min, int max)
```
### Use in Python
```python
result = Parent.GetRandom(0,100)
```

## Getting the Stream's Channel Name (Only applicable to Twitch)
### Function
```C#
string GetChannelName()
```
### Use in Python
```python
result = Parent.GetChannelName()
```

## Retrieving the Stream's Currency Name
### Function
```C#
string GetCurrencyName()

```
### Use in Python
```python
result = Parent.GetCurrencyName()
```

## Logging Information to the Bot's Log Window
### Function
```C#
void Log(string scriptName, string message)
```
### Use in Python
```python
result = Parent.Log(ScriptName,"Look mom! I am logging!")
```

## Attempt to Play a sound if Possible
### Function
```C#
bool PlaySound(string filePath, float volume)
```
### Use in Python
```python
result = Parent.PlaySound("C:\airhorn.mp3",1.0)
```

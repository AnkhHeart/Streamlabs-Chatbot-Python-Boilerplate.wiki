## Change your Scene on OBS
### Function
```C#
void SetOBSCurrentScene(string sceneName, Action<string> callback = null)
```
### Use in Python
```python
Parent.SetOBSCurrentScene("MainScene", callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Show/Hide a Source in OBS
### Function
```C#
void SetOBSSourceRender(string source, bool render, string sceneName = null, Action<string> callback = null)
```
### Use in Python
```python
Parent.SetOBSSourceRender("Camera", false, "MainScene",callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Stop the Stream
### Function
```C#
void StopOBSStreaming(Action<string> callback = null)
```
### Use in Python
```python
Parent.StopOBSStreaming(callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Retrieve all Audio Sources
### Function
```C#
void GetOBSSpecialSources(Action<string> callback)
```
### Use in Python
```python
Parent.GetOBSSpecialSources(callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Control the Volume of an OBS Source
### Function
```C#
void SetOBSVolume(string source, double volume, Action<string> callback = null)
```
### Use in Python
```python
Parent.SetOBSVolume("Source",100,callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```


## Mute a Specific Source in OBS
### Function
```C#
void GetOBSMute(string source, Action<string> callback)
```
### Use in Python
```python
Parent.GetOBSMute("Source",callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Toggle the Mute State of a Specific OBS Source
### Function
```C#
void SetOBSMute(string source, bool mute, Action<string> callback = null)
```
### Use in Python
```python
Parent.SetOBSMute("Source",false,callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Choose the Mute State
### Function
```C#
void SetOBSMute(string source, bool mute, Action<string> callback = null)
```
### Use in Python
```python
Parent.SetOBSMute("Source",false,callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```

## Toggle Mute of a Specific OBS Source
### Function
```C#
void ToggleOBSMute(string source, Action<string> callback = null)
```
### Use in Python
```python
Parent.ToggleOBSMute("Source",callback)

def callback(jsonString):
   # Return the Json String that OBS returns
   return
```
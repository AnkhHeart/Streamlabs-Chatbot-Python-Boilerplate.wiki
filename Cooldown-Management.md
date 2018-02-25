## Adding a Command to the Cooldown Manager
### Function
```C#
void AddCooldown(string scriptName, string command, int seconds)
```
### Use in Python
```python
Parent.AddCooldown(ScriptName,Command,100)
```

## Checking if the Command is on Cooldown
### Function
```C#
bool IsOnCooldown(string scriptName, string command)
```
### Use in Python
```python
result = Parent.IsOnCooldown(ScriptName,Command)
```

## Retrieving the Remaining Cooldown Duration
### Function
```C#
int GetCooldownDuration(string scriptName, string command)
```
### Use in Python
```python
result = Parent.GetCooldownDuration(ScriptName,Command)
```

## Adding a Usercooldown to a Command
### Function
```C#
void AddUserCooldown(string scriptName, string command, string userid, int seconds)
```
### Use in Python
```python
Parent.AddUserCooldown(ScriptName,Command,data.User,100)
```

## Checking if a Command is on Usercooldown
### Function
```C#
bool IsOnUserCooldown(string scriptName, string command, string userid)
```
### Use in Python
```python
result = Parent.IsOnUserCooldown(ScriptName,Command,data.User)
```

## Retrieving the Remaining Usercooldown Duration
### Function
```C#
bool GetUserCooldownDuration(string scriptName, string command, string userid)
```
### Use in Python
```python
result = Parent.GetUserCooldownDuration(ScriptName,Command,data.User)
```

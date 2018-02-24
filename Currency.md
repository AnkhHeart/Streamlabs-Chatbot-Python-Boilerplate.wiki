## Adding Currency to a Single user
### Function
```C#
bool AddPoints(string userid, string username, long amount)
```
### Use in Python
```python
Parent.AddPoints(data.User,data.UserName,100)
```

## Removing Currency from a Single user
### Function
```C#
bool RemovePoints(string userid, string username, long amount)
```
### Use in Python
```python
Parent.RemovePoints(data.User,data.UserName,100)
```

## Batch Adding
```C#
//--------------------------
// Syncronous
//--------------------------
List<string> AddPointsAll(PythonDictionary<string userid,long amount> data)

//--------------------------
// Asyncronous
//--------------------------
List<string> AddPointsAllAsync(PythonDictionary<string userid,long amount> data,
Action callback)
```

```Python
#--------------------------
# Syncronous
#--------------------------
dict = {
'ankhheart': 100,
'momo': 10
}

# Returns a list of users that could not receive currency because they were not in chat
failedUsers = Parent.AddPointsAll(dict)

#--------------------------
# Asyncronous
#--------------------------

Parent.AddPointsAll(dict,callback)

def callback(result):
    failedUsers = result # Returns a list of users that could not receive currency because they were not in chat
    return
```

## Batch Removing
```C#
//--------------------------
// Syncronous
//--------------------------
List<string> AddPointsAll(PythonDictionary<string userid,long amount> data)

//--------------------------
// Asyncronous
//--------------------------
List<string> AddPointsAllAsync(PythonDictionary<string userid,long amount> data,
Action callback)
```

```Python
#--------------------------
# Syncronous
#--------------------------
dict = {
'ankhheart': 100,
'momo': 10
}

# Returns a list of users that could not lose currency because they were not in chat
failedUsers = Parent.RemovePointsAll(dict)

#--------------------------
# Asyncronous
#--------------------------

Parent.RemovePointsAll(dict,callback)

def callback(result):
    failedUsers = result # Returns a list of users that could not losecurrency because they were not in chat
    return
```

## Retrieving User's Currency
### Function
```C#
long GetPoints(string userid)
```
### Usage
```Python
result = Parent.GetPoints("ankhheart")
```
## Retrieving User's Hours Watched
### Function
```C#
long GetHours(string userid)
```
### Usage
```Python
result = Parent.GetHours("ankhheart")
```

## Retrieving User's Rank
### Function
```C#
long GetRank(string userid)
```
### Usage
```Python
result = Parent.GetRank("ankhheart")
```

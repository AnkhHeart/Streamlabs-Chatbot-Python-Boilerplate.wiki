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
// Synchronous
//--------------------------
List<string> AddPointsAll(PythonDictionary<string userid,long amount> data)

//--------------------------
// Asynchronous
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



## Retrieving the Viewerlist
### Function
```C#
List<string> GetViewerList()
```
### Use in Python
```python
result = Parent.GetViewerList()
```

## Retrieving all Active Users
### Function
```C#
List<string> GetActiveUsers()
```
### Use in Python
```python
result = Parent.GetActiveUsers()
```

## Retrieving a Random Active User
### Function
```C#
string GetRandomActiveUser()
```
### Use in Python
```python
result = Parent.GetRandomActiveUser()
```

## Retrieving a User their Display Name
### Function
```C#
string GetDisplayName(string userId)
```
### Use in Python
```python
result = Parent.GetDisplayName(data.User)
```

## Batch retrieving Usernames for the requested UserIds
### Function
```C#
PythonDictionary<string userid,string username> GetDisplayNames(List<string>
userIds)
```
### Use in Python
```python
# Import List from .NET at the top of your page
from System.Collections.Generic import List

mylist = List[str](){
'ankhheart',
'momo',
'castorr91',
'must13',
'wellbrained'
}

result = Parent.GetDisplayNames(mylist)
```
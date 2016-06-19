**[< Back](../wiki)**
# assets/WCE-gameSettings.js
```javascript
WCE.path = {
    pathPrefix: 'root@ubuntu:/',
    path: '',
    get: function()
    {
        return this.pathPrefix + this.path;
    },
    set: function(path)
    {
        this.path = path;
    },
    cd: function(path, dirs, i)
    {
        // code...
    }
};
```

## WCE.path:
#####WCE.path.pathPrefix
Returns current path prefix.
#####WCE.path.path
Returns current path without prefix.
#####WCE.path.get()
Returns current path with prefix.
#####WCE.path.set(path)
Sets the current path without prefix.
* **path**: path name.
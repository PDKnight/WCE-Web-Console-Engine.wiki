# WCE - Web Console Engine
`v2.0`

## What is it?
It's an engine for creating fully customizable terminals in browser.

![WCE environment](http://image.prntscr.com/image/da708e9a08a7423e979d5c7b11b45f17.png)

## Installation
1. Download zipped (.zip) version of repository
2. If you want to run `game/index.html` file, put it somewhere on your server (It has to be on server due to maps, which are written in PHP because of protection); if you want to run `example/index.html` file, it doesn't matter.
3. Change your configuration files
4. Run `example/index.html`
5. That's it! :)

## How to import and init WCE
Basic import (without listeners):
```html
<!-- WCE environment element. -->
<div id="wceenv"></div>

<script src="assets/config.js"></script>
<script src="../WCE.js"></script>
<script src="assets/WCE-commands.js"></script>
<script>
    WCE.createInstance('#wceenv', Config, Commands);
    WCE.getInstance().init();
</script>
```
With listeners (you have to use my [**`Importer.js`**](https://github.com/PDKnight/Importer.js) to easily import and run JS files together):
```html
<!-- WCE environment element. -->
<div id="wceenv"></div>

<script>
// Importer.js by PDKnight.
// You can find more at https://github.com/PDKnight/Importer.js/tree/master/src
var XXHR=function(){var t=[":(",":[","._.","(O.o)","d[O_O]b",";(",":'("],e="No XHR, no more fun.",n="The XHR failed",r=function(t){if("undefined"!=typeof XMLHttpRequest)return new XMLHttpRequest;if("undefined"!=typeof ActiveXObject){if("string"!=typeof arguments.callee.activeXString)for(var n=["MSXML2.XMLHttp.6.0","MSXML2.XMLHttp.3.0","MSXML2.XMLHttp"],r=0,o=n.length;o>r;r++)try{var a=new ActiveXObject(n[r]);return arguments.callee.activeXString=n[r],a}catch(i){}return new ActiveXObject(arguments.callee.activeXString)}throw"function"==typeof t&&t(e),new Error(e)};return{request:function(e,o,a,i,s){if("string"!=typeof e)throw new Error("XXHR().response function requires at least 1 parameter (string).");var u=r(a),i=i||!0,c=s?"post":"get",s=s?s:null;u.onreadystatechange=function(){if(4==u.readyState){if(!(u.status>=200&&u.status<300||304==u.status)){var e=n+" "+t[Math.floor(Math.random()*t.length)]+" [status:"+u.status+"]";throw"function"==typeof a&&a(e,u.status),new Error(e)}var r=u.responseText;"function"==typeof o&&o(r)}},u.open(c,e,i),u.send(s)}}},Importer={version:"1.1",add:function(){if(0!=arguments.length){for(var t,e=!1,n=[],r=arguments.length-1;r>=0;r--)n.unshift(arguments[r]);var o=n[n.length-1],a=n[n.length-2];n.length>2&&"function"==typeof a&&"boolean"==typeof o?(t=a,e=o,n.splice(-2,2)):n.length>1&&"function"==typeof o?(t=o,n.splice(-1,1)):n.length>1&&"boolean"==typeof o&&(e=o,n.splice(-1,1)),0!=n.length&&this.loadScripts(n,0,t,[],e)}},loadScripts:function(t,e,n,r,o){return e==t.length?void("function"==typeof n&&n(r)):void XXHR().request(t[e],function(a){var i=document.createElement("script");o?i.innerHTML="try{"+a+"}catch(ex){}":i.innerHTML=a,document.body.appendChild(i),Importer.loadScripts(t,e+1,n,r,o)},function(a,i){r.push({file:t[e],message:a,status:i}),Importer.loadScripts(t,e+1,n,r,o)})}};
</script>

<script>
Importer.add
(
    'assets/config.js',
    '../WCE.js',
    'assets/WCE-gameSettings.js',
    'assets/WCE-commands.js',
    function()
    {
        WCE.createInstance('#wceenv', Config, Commands);
        
        Importer.add
        (
            'assets/WCE-listeners.js',

            function()
            {
                WCE.getInstance().init();
            }
        );
    }
);
</script>
```

---
## Configuration
* **example**:
  * **assets**:
    * [config.js](config.js)
    * [WCE-commands.js](WCE-commands.js)
* **game**:
  * **assets**:
    * [config.js](config.js)
    * [WCE-commands.js](WCE-commands.js)
    * [WCE-gameSettings.js](WCE-gameSettings.js)
    * [WCE-listeners.js](WCE-listeners.js)
    * **maps**:
      * [mapper.php](mapper.php)
      * [How to write a map](How-to-write-a-map)

## Color formatting
* [**Color formatting**](./Color-formatting)

---

# List of all functions and variables you can use in WCE:

## Custom functions
##### WCE.getInstance()
Returns first WCE instance.
##### WCE.getInstances()
Returns all WCE instances.

##### WCE.addInitListener(fn)
Adds new listener function that is executed when new instance was inited.
* **fn**: listener function.

##### WCE.addKeydownListener(fn)
Adds new listener function that is executed on keyup or on keydown events of cmd input.
* **fn**: listener function.

##### WCE.initListeners
Returns all WCE init listeners.
##### WCE.keydownListeners
Returns all WCE keyboard listeners.

---

## WCE.path (in [game/assets/WCE-gameSettings.js](WCE-gameSettings.js)):
#####WCE.path.pathPrefix
Returns current path prefix.
#####WCE.path.path
Returns current path without prefix.
#####WCE.path.get()
Returns current path with prefix.
#####WCE.path.set(path)
Sets the current path without prefix.
* **path**: path name.

#####WCE.path.cd(path)
Navigates user by path.

---

## WCE.getInstance() functions (and variables):
#####WCE.getInstance().version
Returns current version of WCE.
#####WCE.getInstance().log(message [, type])
Prints out message depending on type.
* **message**: message to show.
* **type (optional)**: if `"cmd"`, then the message will be printed without [**color formatting**](./Color-formatting).

#####WCE.getInstance().sel(query [, selectAllOccurences])
Selects element on website by query selector.
* **query**: a CSS query.
* **selectAllOccurences (optional)**: if set to true, it will print all possible occurences of query match. Returns an array.

#####WCE.getInstance().environment
Returns query selector of WCE environment.
#####WCE.getInstance().config
Returns WCE config from `assets/config.js` file.
#####WCE.getInstance().commands
Returns all WCE commands from `assets/WCE-commands.js` file.
#####WCE.getInstance().items
Returns all current user's items.

---

## New functions of `String`:
#####String.prototype.trim()
Trims a text. Example:
```javascript
'  some text     '.trim()
// returns 'some text'
```

#####String.prototype.replaceHTMLCharacters()
Replaces `<`, `>`, `&` and ` ` to `&lt;`, `&gt;`, `&amp;`, `&nbsp;`. Example:
```javascript
'> rock&roll! <'.replaceHTMLCharacters()
// will return '&gt;&nbsp;rock&amp;roll!&nbsp;&lt;'
```

#####String.prototype.nl2br()
Replaces all new lines to `<br>`'s. Example:
```javascript
'first\nsecond!'.nl2br()
// will return 'first<br>second!'
```

#####String.prototype.replaceChatColors()
Replaces all instances of `"&amp;"` following `0-9`, `a-f` or `r` with `font` tags.
```javascript
'hello &athere &r!'.replaceHTMLCharacters().replaceChatColors()
// will return 'hello&nbsp;<font color="#5F5">there&nbsp;<font color="#C0C0C0">!'
```
More about color formatting at [**color formatting**](./Color-formatting).

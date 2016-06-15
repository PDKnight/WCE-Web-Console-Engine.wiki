# TGE - Terminal Game Engine

## What is it?
It's an engine for creating terminal-based games in web browsers.

## Installation
1. Download zipped (.zip) version of repository
2. Put it somewhere on your server (It has to be on server due to maps, which are written in PHP because of protection)
3. Change your `assets/config.js` file
4. Change your `assets/maps/your_map_name.php`
5. Change your `assets/maps/mapper.php` filename at the start of file to load the map you want.
6. Run index.html
7. That's it! :)

---
## Configuration
* **assets**:
  * [config.js](config.js)
  * [TGE-commands.js](TGE-commands.js)
  * **maps**:
    * [mapper.php](mapper.php)
    * [How to write a map](How-to-write-a-map)

## Color formatting
* [**Color formatting**](./Color-formatting)

## Custom functions
#### TGE.getInstance()
Returns current TGE instance.
#### TGE.getInstanceName()
Returns current TGE instance name.

---

## TGE.path:
####TGE.path.pathPrefix
Returns current path prefix.
####TGE.path.path
Returns current path without prefix.
####TGE.path.get()
Returns current path with prefix.
####TGE.path.set(path)
Sets the current path without prefix.
* **path**: path name.

####TGE.path.cd(path)
Navigates user by path.

---

## TGE.getInstance() functions (and variables):
####TGE.getInstance().version
Returns current version of TGE.
####TGE.getInstance().log(message [, type])
Prints out message depending on type.
* **message**: message to show.
* **type (optional)**: if `"cmd"`, then the message will be printed without [**color formatting**](./Color-formatting).

####TGE.getInstance().sel(query [, selectAllOccurences])
Selects element on website by query selector.
* **query**: a CSS query.
* **selectAllOccurences (optional)**: if set to true, it will print all possible occurences of query match. Returns an array.

####TGE.getInstance().environment
Returns query selector of TGE environment.
####TGE.getInstance().config
Returns TGE config from `assets/config.js` file.
####TGE.getInstance().commands
Returns all TGE commands from `assets/TGE-commands.js` file.
####TGE.getInstance().items
Returns all user's items.

---

## New functions of `String`:
####String.prototype.trim()
Trims a text. Example:
```javascript
'  some text     '.trim()
// returns 'some text'
```

####String.prototype.replaceHTMLCharacters()
Replaces `<`, `>`, `&` and ` ` to `&lt;`, `&gt;`, `&amp;`, `&nbsp;`. Example:
```javascript
'> rock&roll! <'.replaceHTMLCharacters()
// will return '&gt;&nbsp;rock&amp;roll!&nbsp;&lt;'
```

####String.prototype.nl2br()
Replaces all new lines to `<br>`'s. Example:
```javascript
'first\nsecond!'.nl2br()
// will return 'first<br>second!'
```

####String.prototype.replaceChatColors()
Replaces all instances of `"&amp;"` following `0-9`, `a-f` or `r` with `font` tags.
```javascript
'hello &athere &r!'.replaceHTMLCharacters().replaceChatColors()
// will return 'hello&nbsp;<font color="#5F5">there&nbsp;<font color="#C0C0C0">!'
```
More about color formatting at [**color formatting**](./Color-formatting).

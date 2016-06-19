**[< Back](../wiki)**

You can also use color formatting in logging system in WCE. Basically, there are two types of logging:

1. **cmd logging**, while typing command
2. **basic logging**, while printing something in game

We use color formatting in the second type of logging. Specifically, in:

* **welcome message** in `assets/config.js` file
* **"text"** properties in maps

So, for example with this code
```javascript
WCE.getInstance().log('this is a &atest');
```
will WCE print to the website colored text like below:

![test](http://image.prntscr.com/image/6610ea93d85641198f9f8036383857ef.png)

## Table of colors
Color | Name | Hex
----- | ---- | ---
&r | reset | -
&0 | black | #000
&1 | dark blue | #00A
&2 | dark green | #0A0
&3 | dark aqua | #0AA
&4 | dark red | #A00
&5 | dark purple | #A0A
&6 | gold | #FA0
&7 | gray | #AAA
&8 | dark gray | #555
&9 | blue | #555
&a | green | #5F5
&b | aqua | #5FF
&c | red | #F55
&d | light purple | #F5F
&e | yellow | #FF5
&f | white | #FFF

![colors](https://hydra-media.cursecdn.com/minecraft.gamepedia.com/4/4c/Colors.png)
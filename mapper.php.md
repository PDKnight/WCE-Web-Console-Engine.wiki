**[< Back](../wiki)**
# assets/maps/mapper.php

Because of security issues I decided to make this file. If you can write it in JS code then your users **could see** the whole map system by **viewing the source code**. That's why I put whole map system on server side.

```php
<?php

///********** MAP FILENAME **********\\\
include 'map1.php';
///**********************************\\\

// code...
```

**Map filename** is path to your custom map. The reason why I made it that way is because you can put many maps in your `assets/maps` folder and you can choose only one by changing this setting.
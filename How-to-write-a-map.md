**[< Back](../wiki)**
# assets/maps/map1.php

## Example of a map
```php
<?php
$map = [
	"text" => [
		"",
		"&6Welcome to this game!",
		"&rPlease type &f? or help &rfor further information! :)",
		"Psst..try &fls &rcommand first :}",
		"",
		"------------------------",
		"Cave              Hills ",
		"-------+     +----------",
		"   @   |     |  @       ",
		"     +-+     +-+     @  ",
		" @   |  HOUSE  |  @     ",
		"     +---------+        ",
		"",
		"It's monday night, 5th of October 1980. You've woken up in lonely house in west America.",
		"The house is pretty old and nobody's around the place, only some tumbleweeds.",
		"You can go to the old coal cave or to the hills."
	],
	"pick" => [
		"Key"
	],
	"dirs" => [
		"cave" => [
			"text" => [
				"You are at the cave now. Great... blabla"
			],
			"items" => [
				"Key",
				"Blue key"
			],
			"dirs" => [
				"c" => [
					"dirs" => [
						"e" => [
						]
					]
				]
			]
		],
		"hills" => [
			"dirs" => [
				"d" => [

				]
			]
		]
	]
];
```

## How to write a map
First of all, create new file named your_map_name.php.
Then open it and write the code below to declare a map by creating an array:
```php
<?php
$map = [

];
```
Beautiful. Now you have to get into the sctructure of directories and stuff.
The player starts at **home** directory, the `$map`. This variable can also contain directories, too. To make a directory, do following:

```php
<?php
$map = [
    "dirs" => [
        "first_directory" => [],
        "second" => []
    ]
];
```
Now if we type `ls` command in console we get `first_firectory` and `second`, but we couldn't get into them with `cd` command because they doesn't contain any other stuff, so we can't go there.

Directories have one great advantage: you can use text there, too. For example, if we want to print some text at the start of the game, we do following:
```php
<?php
$map = [
    "text" => [
        "Some text."
    ],
    "dirs" => [
        "first_directory" => [],
        "second" => []
    ]
];
```
If we start the game we see `Some text.`, because user starts at "home" directory first. So if we want to print user some text if he enters `first_directory`, we add `"text"` to it:
```php
<?php
$map = [
    "text" => [
        "Some text."
    ],
    "dirs" => [
        "first_directory" => [
            "text" => [
                "Welcome to first_directory. How is it?",
                "You can use multiple lines, too! :O"
            ]
        ],
        "second" => []
    ]
];
```
Texts can be written with color formatting. You can find more at [**`color formatting`**](./Color-formatting).

Quite simple, right?

Now let's add more than simple going through directories. Let's say we want to make `"second"` folder private. Then you have to add `"items"` to it like so:

```php
<?php
$map = [
    "text" => [
        "Some text."
    ],
    "dirs" => [
        "first_directory" => [
            "text" => [
                "Welcome to first_directory. How is it?",
                "You can use multiple lines, too! :O"
            ]
        ],
        "second" => [
            "items" => ["key"],
            "dirs" => [
                "third" => []
            ]
        ]
    ]
];
```

I also added new directory called `"third"` because without it we can't go to `"second"`. So now if you want to type `"cd second"`, you will get an error because you need right key in inventory to go there.

So you need to get that item somehow. To do so, add `"pick"` in a folder where you can get that item. Let's say we want to pick our `"key"` in `"first_directory"`. So let's add `"pick"` there:

```php
<?php
$map = [
    "text" => [
        "Some text."
    ],
    "dirs" => [
        "first_directory" => [
            "text" => [
                "Welcome to first_directory. How is it?",
                "You can use multiple lines, too! :O"
            ],
            "pick" => ["key"],
            "dirs" => [
                "another_one" => []
            ]
        ],
        "second" => [
            "items" => ["key"],
            "dirs" => [
                "third" => []
            ]
        ]
    ]
];
```

Note that I also added new directory, `"another_one"` because we can't go to `"first_directory"` if it hasn't got any directory in it :)

Now you can enjoy your first map! Try to go to `"first_directory"`, pick your key, go directory up and go to `"second`! :)
```
C:/> cd first_directory
C:/first_directory> pick key
C:/first_directory> cd ..
C:/> cd second
```
# Diagram

![Diagram][diagram-png]

This diagram is also available in:
- [the .pdf format][diagram-pdf];
- [the .html format][diagram-html] which can be used to modify the diagram on [draw.io](http://www.draw.io).

# Use cases

## Activate a symbol

### Background
Assume that we have an inactive symbol called _umbrella-o_.

### Use case
- Run `./app.py activate -s umbrella-o`.

### Result
Now our _umbrella-o_ is active

## Add a symbol

### Background
The user will add a symbol called _umbrella-o_. The command assigned to the symbol will be `firefox` with no additional arguments.

### Use case
- Run `./app.py 5 umbrella-o firefox ''`.
- Draw the symbol 5 times as prompted by the app.

### Result
The user should be able now to lanuch Firefox by drawing their _umbrella-o_ on their touchpad when they start the app with `./app.py run user`.

## Deactivate a symbol

### Background
We assume that the user already created a symbol _umbrella-o_ and wants to
deactivate it beacuse they no longer need that symbol but they don't want to
delete it yet.

### Use case
- Run `./app.py deactivate -s umbrella-o`.

### Result
The _umbrella-o_ symbol is no longer recognisable by the app. No command will
be triggered when the user draws this symbol.

## Delete a symbol

### Background
We assume that the user already created a symbol _umbrella-o_ and wants to
delete it now.

### Use case
- Run `./app.py delete -s umbrella-o`.

### Result
The _umbrella-o_ symbol is now deleted from the app. All the files related to
this symbols were deleted as well. The app relearns how to recognise the
remaining symbols in order to boost accuracy and performance.

## Export settings

### Background
The user wants to backup the symbols/settings that are stored by the app. They save it in the `/tmp/iotouchpad-settings` file.

### Use case
- Run `./app.py export /tmp/iotouchpad-settings`.

### Result
The settings (symbols) of the app are now stored in the `/tmp/iotouchpad-settings` file ready to be
imported in the future.

## Import settings

### Background
The user exported the symbols from the app to a file `/tmp/iotouchpad-settings` some time ago. 
Now they want to import this file into the app.

### Use case
- Run `./app.py import /tmp/iotouchpad-settings`.

### Result
The settings (symbols) from the `/tmp/iotouchpad-settings` file are loaded into the app.

## List all symbols
### Background
Assume there are 3 user-defined symbols:
| Name | Command | _active_/_inactive_ |
|---|---|---|
|_small-g_|`gedit`|_active_|
|_large-g_|`gedit`|_inactive_|
|_umbrella-o_|`firefox`|_active_|

### Use case
- Run `./app.py list`.

### Result
The app should print the those lines in return:
```
small-g	gedit	active
large-g	gedit	inactive
umbrella-o	firefox	active
```

## Modify a symbol's command
### Background
Assume that there is an active _umbrella-o_ symbol which command is `firefox`
with no additional arguments. The user wants to change the command triggered
by the symbol from `firefox` to `gedit` and add an additional argument so that
their `~/.bashrc` file is opened when the `gedit` is launched by the app.
Let's say that the user's username is _chalizard_ for the sake of the absolute
path issues.

### Use case
- Run `./app.py modify umbrella-o gedit '/home/chalizard/.bashrc'`.

### Result
Now the _umbrella-o_ symbol open the user's `.bashrc` in gedit instead of
the Firefox browser.

## Redraw a symbol
### Background
Assume that the user has already add a symol called _secret_ which looks like
the letter _S_. The user wants to change the shape of this symbol to something
like the letter _X_ without changing the command triggered by the _secret_
symbol. The user will draw the new _X_-ish version of the _secret_ symbol
_5_ times.

### Use case
- Run `./app.py redraw secret 5`.

### Result
The app will learn the new shape of the symbol. To trigger the
_secret_ symbol's command the user has to draw the letter _X_ now instead of
the letter _S_.

## Repeat a learning session for a symbol
### Background
The user tinkered around with the parameters of the classifier module to
improve the accuracy of the app. Now they have to repeat the learning process
of all the symbols to have their improvements applied. Let's assume that there
is only one user-defined symbol called _umbrella-o_.

### Use case
- Run `./app.py relearn -s umbrella-o`.

### Result
The app relearned the symbols and the user can now test if their work improve
the accuracy of the symbol recognition.

## Run with built-in symbols
### Background
The user wants to run the app with the predefined symbol set which is
included in every release. Assume that the user is running a 64-bit GNU/Linux
distribution.

### Use case
- Run `./app.py run 64`.

### Result
The user can use the hardcoded symbols like *small_a* (as of the
[v0.4-beta release](https://github.com/0mp/io-touchpad/releases/tag/v0.4-beta)).

## Run with user symbols

### Background
Assume the user already added some symbols to the app.

### Use case
- Run `./app.py run user`.

### Result
Now whenever the user draws an acvite symbol the command assosiated with that
symbol is run.

# Resources

* http://alistair.cockburn.us/get/2465

[diagram-png]: http://imgur.com/UerD8WS.png
[diagram-pdf]: https://drive.google.com/file/d/0B0bb02dRT_QcSktuemw5bW83bHM/view?usp=sharing
[diagram-html]: https://drive.google.com/open?id=0B0bb02dRT_QcR3hRVVFkeXozQ2c

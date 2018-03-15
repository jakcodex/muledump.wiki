**Note:** Windows only! Sorry non-email users, this feature is not supported.

One-click login enables you to access any Mule with a web account with a single click in Muledump.

# Enabling One-click login

* Install [AutoIt](http://www.autoitscript.com/site/autoit/downloads/)
* Enable One-click login in Settings Manager (click Setup > Settings)
* Run [lib/mulelogin.au3](https://jakcodex.github.io/muledump/lib/mulelogin.au3) using AutoIt and follow the given instructions
* Refresh Muledump, click arrows next to the reload button
* ***Never share your `muledump:` links!***

## How to remove One-click login

* Disable One-click login in Settings Manager (click Setup > Settings)
* Run `lib/mulelogin.au3`, select "uninstall"

## Errors mentioning "admin privileges" 

* If you are an admin to start with, find autoit3.exe 
* Right click it, then run as admin.
* You can then find your muledump.au3 and install it.

## Errors mentioning "Error opening the file"

* Open your mulelogin.au3 file
* Add to a new line at the top: `#RequireAdmin`
* Run the script

Credit to [Atomizer/Muledump](https://github.com/atomizer/muledump/wiki/One-click-login)
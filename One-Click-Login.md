**Note:** Windows only!

One-click login enables you to access any Mule with a web account with a single click in Muledump.

# Enabling One-click login

* Install [AutoIt](http://www.autoitscript.com/site/autoit/downloads/)
* Enable One-click login in Settings Manager (click Setup > Settings)
* Run `lib/mulelogin.au3` using AutoIt and follow the given instructions
* Refresh Muledump, click arrows next to the reload button
* ***Never share your `muledump:` links!***

## How to remove One-click login

If it has not been run and installed, just delete `mulelogin.au3`. No harm done.

If already installed:

* Disable One-click login in Settings Manager (click Setup > Settings)
* Run `lib/mulelogin.au3`, select "uninstall"

## If problems arise in the form of "admin privileges" 

* If you are an admin to start with, find autoit3.exe 
* Right click it, then run as admin.
* You can then find your muledump.au3 and install it.

Credit to [Atomizer/Muledump](https://github.com/atomizer/muledump/wiki/One-click-login)
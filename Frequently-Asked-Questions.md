# Setup and Usage
[Is Muledump easy to setup?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#is-muledump-easy-to-setup)

[Can I use Muledump with my Steam account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-steam-account)

[Can I use Muledump with my Kabam account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-kabam-account)

[Can I use Muledump with my Kongregate account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-kongregate-account)

[How can I setup One Click Login?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#how-can-i-setup-one-click-login)

[Why is One Click Login with Flash Projector not working in Firefox?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#why-is-one-click-login-with-flash-projector-not-working-in-firefox)

[What is SetupTools?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#what-is-setuptools)

[Does SetupTools require I use Muledump Online?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#does-setuptools-require-i-use-muledump-online)

[How do I change advanced settings when using an accounts.js file?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#how-do-i-change-advanced-settings-when-using-an-accountsjs-file)

# Common Problems and Error Messages

[There was a problem connecting to ROTMG servers.](https://github.com/jakcodex/muledump/wiki/Frequently+Asked+Questions#there-was-a-problem-connecting-to-rotmg-servers)

[Your IP is being rate limited by Deca. Waiting 5 minutes to retry.](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#your-ip-is-being-rate-limited-by-deca-waiting-5-minutes-to-retry)

[I am getting a different error message.](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#i-am-getting-a-different-error-message)

[The accounts in Account Manager keep getting changed!](#the-accounts-in-account-manager-keep-getting-changed)

# Other Questions and Issues

[Does Muledump logins count towards my daily calendar?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#does-muledump-logins-count-towards-my-daily-calendar)

[My lifetime gold purchased value is wrong!](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#my-lifetime-gold-purchased-value-is-wrong)

[How do I use the Realmeye menus?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#how-do-i-use-the-realmeye-menus)

[When does Muledump update the game items (renders) data?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#when-does-muledump-update-the-game-items-renders-data)

***

## Setup and Usage

### Is Muledump easy to setup?

Very easy! The [Installation and Setup Guide](https://github.com/jakcodex/muledump/wiki/Installation-and-Setup) is a handy doc which will guide you through every step of the process.

### Can I use Muledump with my Steam account?

Yes you can, but it requires some advanced actions. The [Steam Users Setup Guide](https://github.com/jakcodex/muledump/wiki/Steam-Users-Setup-Guide) will guide you through the process.

### Can I use Muledump with my Kabam Account?

Check out the [Kabam Users Setup Guide](https://github.com/jakcodex/muledump/wiki/Kabam-Users-Setup-Guide) to obtain your Kabam credentials.

### Can I use Muledump with my Kongregate Account?

Check out the [Kongregate Users Setup Guide](https://github.com/jakcodex/muledump/wiki/Kongregate-Users-Setup-Guide) to obtain your Kongregate credentials.

### How can I setup One Click Login?

Check out the [One Click Login](https://github.com/jakcodex/muledump/wiki/One-Click-Login) wiki page for more information.

### Why is One Click Login with Flash Projector not working in Firefox?

* Open the OCL Manager and then choose your Flash Projector profile.  
* Click the Advanced button  
* Erase the value set for "Update Paths"  
* Hit save and try again

### What is SetupTools?

SetupTools is a new user interface for managing Muledump which replaces the accounts.js file previously used.

### Does SetupTools require I use Muledump Online?

No. It is a feature available on both Muledump Local and Muledump Online.

### How do I change advanced settings when using an accounts.js file?

The short answer is that this is not supported. A technical way to doing this can be found [here](https://github.com/jakcodex/muledump/wiki/Accounts.js-Users-and-SetupTools-Settings) however.

## Common Problems and Error Messages

### There was a problem connecting to ROTMG servers.

This answer applies primarily to Chrome users.

We've released our very own new CORS extension! It offers many improvements to stability and user experience.

Check out [Jakcodex/Muledump CORS Adapter](https://github.com/jakcodex/muledump/wiki/Muledump-CORS-Adapter) in the Wiki to read about upgrading.

### Your IP is being rate limited by Deca. Waiting 5 minutes to retry.

Deca restricts requests to ROTMG servers and temporarily blocks you if you exceed the rate limit.

If you exceed this rate and get this error, you must not attempt to load your account for the full five minutes. This includes both Muledump and the game client.

If this is happening to you frequently, check that your setting for "Account Load Delay" is set to Automatic. This can be found by clicking Setup > Settings > SetupTools.

### I am getting a different error message.

If you get an error other than the two listed above, then you are encountering a problem on Deca's side. Please report errors like this to the [Support Discord](https://discord.gg/JFS5fqW). Thank you.

### The accounts in Account Manager keep getting changed!

Do you use a password manager? Make sure it isn't interfering, and consider turning it off for Muledump.

## Other Questions and Issues

### Does Muledump logins count towards my daily calendar?

Yes! Using Muledump to access your account counts towards the daily calendar. Just be sure to actually claim your items before it resets at the end of the month.

### My lifetime gold purchased value is wrong!

Some users may receive inaccurate data supplied by Deca for this number. Sorry, but this isn't something we can fix.

Note: This info was removed in Muledump v9.2 due to the issues described here.

### How do I use the Realmeye menus?

Ctrl+Click on a single item to open a menu to go to the wiki or trading pages for the item. Some items do not have wiki entries.

Ctrl+Click on two items to open a menu to go to the trading pages for the items. If one or both items is unavailable for trade the menu will not open.

### When does Muledump update the game items (renders) data?

Our policy is to wait at least 24 hours before releasing updated renders just in case there are any bugs. 

Official renders updates are based on approved updates published by tuvior. These files are available immediately after client updates in this [Github Gist](https://gist.github.com/tuvior/031f22cf1de21f754a47e7b662f50002). You can update from here if you wish to obtain them faster than Muledump's release cycle.

Please note that not all game updates include changes to renders. In this case, no renders update will be published.

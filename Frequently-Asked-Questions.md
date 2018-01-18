# Setup and Usage
[Is Muledump easy to setup?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#is-muledump-easy-to-setup)

[Can I use Muledump with my Steam account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-steam-account)

[Can I use Muledump with my Kabam account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-kabam-account)

[Can I use Muledump with my Kongregate account?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#can-i-use-muledump-with-my-kongregate-account)

[How can I setup One Click Login?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#how-can-i-setup-one-click-login)

[What is SetupTools?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#what-is-setuptools)

[Does SetupTools require I use Muledump Online?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#does-setuptools-require-i-use-muledump-online)

# Common Problems and Error Messages

[There was a problem connecting to ROTMG servers.](https://github.com/jakcodex/muledump/wiki/Frequently+Asked+Questions#there-was-a-problem-connecting-to-rotmg-servers)

[Your IP is being rate limited by Deca. Waiting 5 minutes to retry.](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#your-ip-is-being-rate-limited-by-deca-waiting-5-minutes-to-retry)

[I am getting a different error message.](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#i-am-getting-a-different-error-message)

# Other Questions

[Does Muledump logins count towards my daily calendar?](https://github.com/jakcodex/muledump/wiki/Frequently-Asked-Questions#does-muledump-logins-count-towards-my-daily-calendar)

***

## Setup and Usage

### Is Muledump easy to setup?

Very easy! The [Installation and Setup Guide](https://github.com/jakcodex/muledump/wiki/Installation-and-Setup) is a handy doc which will guide you through every step of the process.

### Can I use Muledump with my Steam account?

Yes you can, but it requires some advanced actions. The [Steam Users Setup Guide](https://github.com/jakcodex/muledump/wiki/Steam-Users-Setup-Guide) will guide you through the process.

### Can I use Muledump with my Kabam Account?

Atomizer has a useful guide available [here](https://github.com/atomizer/muledump/wiki/Kabam-tutorial) for getting your Kabam credentials.

### Can I use Muledump with my Kongregate Account?

Atomizer has a useful guide available [here](https://github.com/atomizer/muledump/wiki/Kongregate-tutorial) for getting your Kongregate credentials.

### How can I setup One Click Login?

Atomizer has a useful guide available [here](https://github.com/atomizer/muledump/wiki/One-click-login) to get you setup.

### What is SetupTools?

SetupTools is a new user interface for managing Muledump which replaces the accounts.js file previously used.

### Does SetupTools require I use Muledump Online?

No. It is a feature available on both Muledump Local and Muledump Online.

## Common Problems and Error Messages

### There was a problem connecting to ROTMG servers.

This answer applies primarily to Chrome users.

#### New Answer

We're now beta testing a new CORS extension! It offers many improvements to stability and user experience.

Check out [Jakcodex/Muledump CORS Adapter](https://github.com/jakcodex/muledump/wiki/Muledump-CORS-Adapter) in the Wiki to read about upgrading.

#### Old Answer

First, have you checked that your CORS extension is configured properly? See [Requirements](https://github.com/jakcodex/muledump/wiki/Installation-and-Setup#requirements) at the Installation and Setup Guide to double check.

Next, the extension can be a pain sometimes. Try turning it off and back on. If that doesn't work, try removing the Intercepted URL and adding it back in the settings.

### Your IP is being rate limited by Deca. Waiting 5 minutes to retry.

Deca restricts requests to ROTMG servers to a rate of 40 requests per 5 minutes. 

If you exceed this rate and get this error, you must not attempt to load your account for the full five minutes. This includes both Muledump and the game client.

If this is happening to you frequently, check that your setting for "Account Load Delay" is set to Automatic. This can be found by clicking Setup > Settings > SetupTools.

### I am getting a different error message.

If you get an error other than the two listed above, then you are encountering a problem on Deca's side. Please report errors like this to the [Support Discord](https://discord.gg/JFS5fqW). Thank you.

## Other Questions

### Does Muledump logins count towards my daily calendar?

Yes! Using Muledump to access your account counts towards the daily calendar. Just be sure to actually claim your items before it resets at the end of the month.
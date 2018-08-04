Valid as of Jakcodex/Muledump v9.4.0.

One common use case for Muledump is at a shared computer. Typically this involves utilizing the legacy accounts.js system to keep account configurations separate between users.

SetupTools is the program utilized within Muledump to store settings and configuration. It stores configuration data along with account information directly in the browser. This is not suitable to a computer intending to switch between accounts.js files.

Many of the new features offered in Muledump since v7.3 require the use of SetupTools to save settings and configuration. Users relying on accounts.js are given a default SetupTools configuration.

While not officially supported, it is possible to change the default SetupTools configuration. The configuration is located in [lib/setuptools/src/setuptools.js](https://github.com/jakcodex/muledump/blob/master/lib/setuptools/src/setuptools.js). Changes to this file are kept across reloads. Upgrading to a new version of Muledump will overwrite the file and any changes you may make.

## Warning: You can break Muledump if you put incorrect values into these settings.

When editing this file you are looking for the "//  muledump setuptools client configuration" section. Here's an example of its location as of Muledump v9.3.2: [Muledump SetupTools Client Configuration](https://github.com/jakcodex/muledump/blob/b410582dbf9bef8cc7a1262b10e741ac6c0d617f/lib/setuptools/src/setuptools.js#L206).

A common request is how to change the gift chests width. To change this setting you would look for `setuptools.data.config.giftChestWidth`. The default value is '0' which means automatic. If you want to set it to a width of 5 then you would change it to read `setuptools.data.config.giftChestWidth = 5;`.

For a full list of client configuration keys and what they do, see the [SetupTools Object Reference](https://jakcodex.github.io/muledump/docs/setuptools/dev/setuptools-object-ref#clientconfigkeys) for more information.

Feel free to join our Discord for help configuring these settings.
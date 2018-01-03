This guide will help you get setup with [Jakcodex/Muledump](https://github.com/jakcodex/muledump) for the first time.

# Index
<a href="#about-jakcodexmuledump">About Jakcodex/Muledump</a>
<br><a href="#requirements">Requirements</a>
<br><a href="#muledump-versions">Muledump Versions</a>
<br><a href="#account-setup">Getting Setup</a>
<br><a href="#about-muledump">About Muledump</a>

# About Jakcodex/Muledump

A fork of the original Muledump by Atomizer, Jakcodex/Muledump was originally created to address the broken state original Muledump had found itself in. It is fully compliant with Deca rate limiting, has an in-browser installation manager, and includes many new features.

Check out the [Github page](https://github.com/jakcodex/muledump) to read more about Jakcodex/Muledump.

If you get stuck or need assistance completing setup, join us at the Jakcodex/Muledump [Discord server](https://discord.gg/JFS5fqW).

# Requirements

A browser extension is presently required to enable your browser to communicate with Deca servers. This guide assumes you are using Chrome. You can read more about this and other browsers at the <a href="https://jakcodex.github.io/muledump/REQUIREMENTS">Requirements</a> page.

#### Step 1 - Install Extension

You must install the [Allow-Control-Allow-Origin: *](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) extension first. 

#### Step 2 - Configure Extension

Once installed a "CORS" icon will show up in the upper right corner of your browser. 

Open the CORS menu and remove the default Intercepted URLs list. Then add: `https://realmofthemadgodhrd.appspot.com/*`

It should look like this:

<div style="margin: 10px; border: 2px solid #000000; padding: 10px;">
    <img src="https://i.imgur.com/IzO1jHn.png">
</div>

Failure to properly configure the CORS extension can cause issues browsing other websites.

#### Step 3 - That's it!

Just be aware that sometimes the CORS extension needs you to switch it off and back on again to start working.

Hopefully in the future Deca will allow cross-origin requests to Appspot removing the need for this extension :)

# Muledump Versions

Jakcodex/Muledump is offered in two versions:

### [Muledump Online](https://jakcodex.github.io/muledump/muledump.html)

Loads directly from Github into your browser and stores all configuration data on your computer. This version is automatically updated with new versions.

<a href="#account-setup">Skip to Account Setup Instructions</a>

### [Muledump Local](https://github.com/jakcodex/muledump/releases)

Download and installed on your computer. Update only when you want to.

#### Step 1 - Download Muledump

You can download the latest release from [https://github.com/jakcodex/muledump/releases](https://github.com/jakcodex/muledump/releases). Save it somewhere safe.

<img src="https://i.imgur.com/GtXBm3R.png">

#### Step 2 - Extract Muledump from Zip

Right click on the zip file and choose "Extract here".

<img src="https://i.imgur.com/9Z6jxGU.png">

Note: The path for the zip may vary. Check where you saved it.

#### Step 3 - Running Muledump

Open the folder (and maybe the folder inside that one) until you find muledump.html. Double click the file to open it in your browser.

# Account Setup

Jakcodex/Muledump is built with SetupTools to assist you in managing and configuring Muledump. 

There is no need to edit an accounts.js file. All data is stored in your browser's local storage.

If you are a Steam user and need your credentials, check out the <a href="https://github.com/jakcodex/muledump/wiki/Steam-Users-Setup-Guide">Steam Users Setup Guide</a>.

#### Step 1 - Introduction

<img src="https://i.imgur.com/WVzy5N5.png">

If you're not already familiar with Muledump or SetupTools, check out the Overview and Introduction links. If you're been following this guide properly you can skip over Requirements here.

This guide assumes you are a new user who has never used Muledump before. Go ahead and follow the New User link.

If you are an existing Muledump user with an accounts.js file you can follow the Accounts.js Import link.

#### Step 2 - Accounts.js Import
 
This step is entirely optional. 

The use of an accounts.js file is no longer required in Jakcodex/Muledump.

If you don't know what an accounts.js file is or do not have one, just skip this step and head over to Step 3.

<img src="https://i.imgur.com/av6gPFj.png">

To upload an accounts.js file, click "Choose File" and select your accounts.js file. 

If you need to use manual mode, then paste the file contents into the text box.

Muledump Local users with an accounts.js file in their Muledump folder can click "setup" and quickly run thru accounts.js import.

#### Step 3 - Accounts Manager

<img src="https://i.imgur.com/1oRByoS.png">

Add and review all of your accounts and click Save Accounts.

#### Step 4 - Create a Backup

<img src="https://i.imgur.com/fWvnthU.png">

Jakcodex/Muledump includes a backup management system keeping backups of your Muledump configuration. 

It is recommended you create and download a backup so you can quickly restore your Muledump experience at a later date.

<img src="https://i.imgur.com/CnYsK4x.png">

Save it somewhere safe and secure. It contains all your account usernames and passwords.

Automatic and manual backups are stored in your browser's local storage; however, they can accidentally be deleted.

<img src="https://i.imgur.com/Sj4JGoK.png">

#### Step 5 - Reload

Refresh the page and you're all set!

### Troubleshooting

If you have problems connecting to your account, the CORS Assistant will attempt to help you resolve the problem.

<img src="https://i.imgur.com/MhM6RYU.png">

# About Muledump

Muledump displays a lot of information about your account. Character stats, progress, inventory, equipment, backpacks, vaults, gift chests, and more.

<img src="https://i.imgur.com/7b4Hopt.png">

It also shows your character progress, stats, and goals.

<img src="https://i.imgur.com/caCp2J2.png">

The options menu allows you to control what is displayed.

<img src="https://i.imgur.com/LyLb6ys.png">

Click the setup button to open the SetupTools menu.

<img src="https://i.imgur.com/j3XXCxK.png">

There are a large number of settings you can configure.

<img src="https://i.imgur.com/cTPhX52.png">

#### Documentation for SetupTools can be located at https://jakcodex.github.io/muledump/docs/setuptools/.

## Feature Requests

Have any features you would like to see in Muledump? 

Join our Discord server at https://discord.gg/JFS5fqW or open a new [issue](https://github.com/jakcodex/muledump/issues) on Github if one doesn't exist already.
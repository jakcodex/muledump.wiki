## Step 1 - Open Browser Console
Open your browser console while on [the game's page on Kabam](https://www.kabam.com/games/realm-of-the-mad-god/play)

   Chrome: <kbd>F12</kbd>

   Firefox: <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>K</kbd>

## Step 2 - Run a command
Paste this code in the command line and hit Enter:

```js
document.location.href = 'https://' + 'realmofthemadgodhrd.appspot.com/kabam/getcredentials?signedRequest=' +
document.getElementsByName("signed_request").item(0).value
```

## Step 3 - Obtain your account credentials
A page will open with the credentials.

Use the `GUID` as your email and `Secret` as your password when adding an account in the Accounts Manager.

## Step 4 - Proceed to Muledump Setup
If you haven't yet started Muledump setup, then start at the top of <a href="https://github.com/jakcodex/muledump/wiki/Installation-and-Setup">Installation and Setup</a> to get going.

If you are ready to input account data, jump to <a href="https://github.com/jakcodex/muledump/wiki/Installation-and-Setup#account-setup">Muledump Account Setup</a>.

Credit to [Atomizer/Muledump](https://github.com/atomizer/muledump/wiki/Kabam-tutorial)


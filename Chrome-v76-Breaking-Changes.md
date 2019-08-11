As of Chrome v76, Google introduced changes to Chrome that block extensions from receiving certain types of web requests. This change resulted in the Muledump CORS Adapter no longer being provided requests from Muledump which prevents Muledump from functioning properly.

Due to the time and changes necessary to mitigate this, Google Chrome is no longer recommended for running Muledump. See [this page](https://www.chromium.org/Home/chromium-security/extension-content-script-fetches/) for more information on the Chrome changes.

We recommend that you upgrade to [Opera](https://www.opera.com). This will remain our recommended browser until such time that we release a desktop app or Opera introduces the Chrome v76 breaking changes. Alternatively, [Firefox](https://www.firefox.com/) is a decent option.

If you wish to remain on Chrome, it is possible to resolve this issue by changing a browser setting. 

#### `This is not a recommended action as it disables a portion of browser security.`

#### `Use at your own risk.`

1. Navigate to `chrome://flags/#out-of-blink-cors`
1. Set to `Disabled`  
1. Restart Chrome  
1. Reload Muledump
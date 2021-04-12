### Setting offline mode

App has special offline mode. To enable it:

    defaults write com.spartascience.SpartaConnect "offline installation" -bool true

restart the app to see the effect.

This changes login server from `home.spartascience.com` to `spartascan.local`

To enable connection to the cloud:

    defaults write com.spartascience.SpartaConnect "offline installation" -bool true

### Setting custom server URL

`defaults write com.spartascience.SpartaConnect "production url" https://aus.spartascience.com.au`

Please note, the UI of the app still shows the server as `home.spartascience.com`

App has special offline mode to enable it:

    defaults write com.spartascience.SpartaConnect "offline installation" -bool true

restart the app to see the effect.

This changes login server from `home.spartascience.com` to `spartascan.local`

To enable connection to the cloud:

    defaults write com.spartascience.SpartaConnect "offline installation" -bool true

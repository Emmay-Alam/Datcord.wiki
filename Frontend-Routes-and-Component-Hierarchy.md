## Component Hierarchy

* Root
  * App
    * `ServerContainer`
      * `ServerIndex`
        * `Server`
      * `NewServerComponent`
    * [Main Content]
    * `SettingsContainer`
      * `SettingsComponent`

## Frontend Routes

### If not logged in:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `NewUserForm`

### If logged in:

* `/@me`
  * `DirectMessageContainer`
    * `DirectMessageIndex`
      * `DirectMessage`
  * `FriendsContainer`
    * `FriendsIndex`
      * `Friend`

* `/@me/:directMessageId`
  * `MessageContainer`
    * `MessageIndex`
      * `Message`
    * `MessageForm`

* `/servers/:serverId/:channelId`
  * `ChannelContainer`
    * `ServerSettingsComponent`
    * `ChannelIndex`
      * `Channel`
      * `CreateChannelForm`
      * `EditChannelForm`
  * `MessageContainer`
    * `MessageIndex`
      * `Message`
    * `MessageForm`
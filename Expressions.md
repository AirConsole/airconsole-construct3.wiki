A lot of expressions to give you access to whatever you need! And if you don't find what you need, add it as a suggestion in our issue tracker!

## Ads
**AdShown** : Returns 1 if the last call to show ads actually showed ads. If ads weren't shown it returns 0

**IsAdShowing** : Returns 1 if ads are currently being displayed or 0 if not


## Data
**IsMultipartMessage** : Returns 1 if the last received message has more than 1 property, otherwise returns 0

**Message** : Returns the last received message

**MessageAsJSON** : Returns the last message as a JSON string

**MessageAtProperty** : **PARAM string propertyName** Returns the last message value at specified property

**MessageHasProperty** : **PARAM string propertyName** Returns 1 if the last received message has the specified property set, otherwise returns 0


## Highscores
**GetHighscores** : Returns a JSON converted C3Dictionary of the last loaded highscores


## Ids
**ConvertDeviceIdToPlayerNumber** : **PARAM int deviceId** Converts the specified deviceId to its server attributed player number

**ConvertPlayerNumberToDeviceId** : **PARAM int playerNumber** Converts the specified playerNumber to its server attributed device id

**DeviceId** : Returns the device id that last triggered an AirConsole plugin condition

**GetActivePlayerDeviceIds** : Returns a JSON converted C3Array of deviceIds of the active player previously set by the screen by calling setActivePlayers. The first deviceId in the array is the first player, the second deviceId in the array is the second player etc etc

**GetControllerDeviceIds** : Returns a JSON converted C3Array of all deviceIds that have loaded your game

**GetMasterControllerDeviceID** : Returns the deviceId of the master controller

**GetMessagePropertiesCount** : Return how many properties the last received message contains


## Persistent data
**GetPersistentData** : Returns a JSON converted C2Dictionary of the last loaded persistent data


## Plugin
**IsPluginOffline** : Returns 1 if the plugin loaded as offline, otherwise 0


## Profile
**GetNickname** : **PARAM int deviceId** Returns the nickname of the specified deviceId

**GetProfilePicture** : **PARAM int deviceId | int imageSize** Returns the profile picture url of the specified deviceId with the specified height/width in pixels

**GetUID** : **PARAM int deviceId** Returns the UID of the specified deviceId

**IsPremium** : **PARAM int deviceId** Returns 1 if the specified deviceId is a premium user, otherwise returns 0


## System
**GetServerTime** : Returns the current time of the game server. This allows you to have a synchronized clock. You can send the server time in a message to know exactly at what point something happened on a controller. To use this action you need to enable the 'Synchronize time' property in the plugin properties. Only usable on controllers

**IsController** : Returns 1 if the plugin is set as a controller, otherwise 0
# The Front Server Options and Default Values **Minimal**.

This should be absolute **minimum** Settings need to run the Server, some may be omitted others Must be included. (Version **1.0.15**)

## Basic Server Settings

### Server Name

`ServerName=`

>Description: Displayed on the server list<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Server Player Limit

`QueueThreshold=40`

>Value Range: 1-80<br>
>Value Increment: 1<br>
>Description: The max number of players on your server.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Gameplay Mode

`ServerFightModeType=1`

>Description: 0 = PVP, 1 = PVE. In PVP mode, you will be able to attack other players and their structures. In PVE, you will not.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Damage self?

`IsCanSelfDamage=False`

>Description: Allows players to damage themselves.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Damage allies?

`IsCanFriendDamage=False`

>Description: Allows squadmates to damage each other.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Game Port

`Port=5001`

>Description: When hosting multiple servers, the game port of each server must be different. This cannot be the same value as the other port.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Lobby Port

`BeaconPort=5002`

>Description: When hosting multiple servers, the lobby port of each server must be different. This cannot be the same value as the other port.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Close server listening port

`ShutDownServicePort=5003`

>Description: When hosting multiple servers, the closed server listening port of each server must be different. This cannot be the same value as the other port.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Steam Remote Port

`QueryPort=27015`

>Description: Range:27015-27050(Please modify with caution for non-professionals),When hosting multiple servers, the steam remote port of each server must be different. This cannot be the same value as the other port.<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

## Adv. Server Settings

### Server save interval

`SaveWorldInterval=300`

>Value Range: 150-600<br>
>Value Increment: 1<br>
>Description: Server archive interval (in seconds)<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable novice protection?

`GreenHand=True`

>Description: When enabled, new characters will receive novice protection.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable profanity?

`SensitiveWords=True`

>Description: When disable, profanity will be blocked.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable anticheat?

`UseACE=True`

>Description: Toggles anticheat.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

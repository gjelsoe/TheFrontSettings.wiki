# The Front Server Options and Default Values.

Some may be omitted others Must be included. (Version **1.0.20**)

## Basic Server Settings

### Server Name

`ServerName=`

>Description: Displayed on the server list<br>
>Required to be set: **Yes**<br>
>Found under: *Basic Server Settings*<br>

*** 

### Server Password

`ServerPassword=`

>Description: Players will need to enter this password to join the server. Can be left blank.<br>
>Required to be set: No<br>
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

### Server save interval

`ClearSeverTime=`

>Description: "Sets the time at which all server data will be wiped. (Format: YYYY-MM-DD)". Enter -- to disable all server data wipes<br>
>Required to be set: No<br>
>Found under: *Basic Server Settings*<br>

*** 

### Start server using P2P mode

`UseSteamSocket=False`

>Description: Use Steam servers for network penetration. Enable this if you don't have a public IP but you want to allow players from outside your network to join your server. If disabled, only you and other players on your LAN can join. If you have a public IP, you do not need to enable this. Enabling this feature will affect latency. When Steam servers are busy, you may not be able to join this server.<br>
>Required to be set: No<br>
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

### Daily Backup Times

`BackupTimesPerDay=6`

>Value Range: 1-24<br>
>Value Increment: 1<br>
>Description: -TBD-<br>
>Required to be set: No<br>
>Found under: *Basic Server Settings*<br>

*** 

### Backup Retention Period

`BackupRetainedDays=7`

>Value Range: 1-30<br>
>Value Increment: 1<br>
>Description: Backups whose retention period is exceeded will be overwritten by new backups<br>
>Required to be set: No<br>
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

### Item stack rate

`GMOverlapRatio=1`

>Value Range: 1-100<br>
>Value Increment: 1<br>
>Description: Stack limit for each type of item.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Unlock all recipes and talents for new characters?

`IsUnLockAllTalentAndRecipe=False`

>Description: When enabled, all recipes and talents will be unlocked and available to new characters.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Starting inventory size

`GMBagInitGirdNum=40`

>Value Range: 1-80<br>
>Value Increment: 1<br>
>Description: How many inventory slots a new character gets by default.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable novice protection?

`GreenHand=True`

>Description: When enabled, new characters will receive novice protection.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Items on respawn

`CharacterInitItem=`

>Description: Which items a character gets on respawn. (Format: Item ID, Quality, Amount.) Use semicolons for each item.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Drop items on death?

`GMDeathDropMode=1`

>Description: 0 = No drops, 1 = Drop all, 2 = Drop inventory (does not include equipped or hotkey items)）<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Dropped items despawn after death

`GMDeathInventoryLifeSpan=1800`

>Value Range: 0-3600<br>
>Value Increment: 10<br>
>Description: Items dropped on death will disappear after this amount of time (in seconds)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Corpse loot permission

`CorpsePickAuthority=2`

>Description: Set which players can loot a corpse. 0 = self only; 1 = squadmates; 2 = everyone<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Creatures/Constructs drop items on death?

`GMCanDropItem=True`

>Description: When enabled, creatures and Constructs will drop items when killed/destroyed.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Allow item discard?

`GMCanDiscardItem=True`

>Description: Set whether players can discard items.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Discarded items despawn

`GMDiscardBoxLifeSpan=300`

>Value Range: 0-600<br>
>Value Increment: 10<br>
>Description: Items discarded will disappear after this amount of time (in seconds)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Initial respawn cooldown

`GMRebirthBaseCD=10`

>Value Range: 0-60<br>
>Value Increment: 1<br>
>Description: Basic revival cooldown duration (in seconds)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Respawn cooldown penalty

`GMRebirthExtraCD=1`

>Value Range: 0-20<br>
>Value Increment: 1<br>
>Description: Amount by which revival cooldown increases after multiple deaths (in seconds)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Death penalty times

`GMPenaltiesMaxNum=5`

>Value Range: 0-10<br>
>Value Increment: 1<br>
>Description: Death stack limit<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Death penalty respawn time

`GMPenaltiesCD=600`

>Value Range: 0-600<br>
>Value Increment: 10<br>
>Description: Time after which stacked revival cooldowns are reset (in seconds)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Set Construct decay

`ConstructEnableRot=True`

>Description: When enabled, Constructs will decay.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Monster raid cooldown rate

`GMAttackCityCdRatio=1`

>Value Range: 0-10<br>
>Value Increment: 1<br>
>Description: Multiplies the cooldown time between supply deliveries.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Show all Spacetime Beacons

`OpenAllHouseFlag=False`

>Description: Displays the location of other players' Beacons on the map.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Allow chat (incl. voice)?

`IsCanChat=True`

>Description: When disabled, prevents players from sending chat messages in-game.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Toggles whether blood effects appear when damaged.

`IsShowBlood=True`

>Description: Toggles whether blood effects appear when damaged.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable profanity?

`SensitiveWords=True`

>Description: When disable, profanity will be blocked.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable wounded state?

`HealthDyingState=True`

>Description: Enables whether wounded state is triggered when HP falls to 0, or player immediately dies.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Enable anticheat?

`EnableAntiCheat=True`

>Description: Toggles anticheat.<br>
>Required to be set: **Yes**<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Add admin account

`ServerAdminAccounts=`

>Description: Enter a 17-digit Steam ID. Use semicolons between each ID. GM level defaults to highest level (Lv. 25)<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Label admin

`IsShowGmTitle=False`

>Description: Toggles special admin icon.<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Squad Member Limit

`GuildMemberMax=6`

>Value Range: 1-20<br>
>Value Increment: 1<br>
>Description: -TBD-<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

### Follower maximum rank

`FollowNpcMaxLevel=120`

>Value Range: 60-999<br>
>Value Increment: 1<br>
>Description: Follower cannot grow higher than this<br>
>Required to be set: No<br>
>Found under: *Adv. Server Settings*<br>

*** 

## Survival

### Heat RES Boost rate

`PlayerHotDefAddRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies character Heat RES.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Cold RES Boost rate

`PlayerIceDefAddRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies character Cold RES.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Friendly name display distance

`HeadNameDisplayDist_Team=200`

>Value Range: 0-400<br>
>Value Increment: 1<br>
>Description: Max distance at which you can see a squadmate's name (in meters)<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Non-friendly name display distance

`HeadNameDisplayDist_Enemy=20`

>Value Range: 0-40<br>
>Value Increment: 1<br>
>Description: Max distance at which you can see a non-squadmate's name (in meters)<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Inventory item DUR death penalty

`PlayerDeathAvatarItemDurableRate=0`

>Value Range: 0-1<br>
>Value Increment: 0.1<br>
>Description: On death, the Durability of equipped items will fall by max Durability times this amount (does not affect drops)<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Hotbar item DUR death penalty

`PlayerDeatShortcutItemDurableRate=0`

>Value Range: 0-1<br>
>Value Increment: 0.1<br>
>Description: On death, the Durability of hotbar items will fall by max Durability times this amount (does not affect drops)<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Crafting/repair time rate

`GMCraftTimeRate=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies item crafting/repair time.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### All XP rate

`PlayerAddExpRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies all XP earned.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Kill XP rate

`PlayerKillAddExpRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies XP earned from killing monsters<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Collection XP rate

`PlayerFarmAddExpRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies XP earned from collecting resources<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Crafting XP rate

`PlayerCraftAddExpRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies XP earned from crafting items<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Speed rate

`MoveSpeedRate=1`

>Value Range: 0-5<br>
>Value Increment: 0.1<br>
>Description: Multiplies movement speed<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Jump height rate

`JumpRate=1`

>Value Range: 0-5<br>
>Value Increment: 0.1<br>
>Description: Multiplies jump height<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Fall DMG boost

`PlayerLandedDamageRate=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies damage taken from falls.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### HP rate

`PlayerMaxHealthRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies max HP.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### HP recovery rate

`HealthRecoverRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: HP recovery will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Stamina rate

`PlayerMaxStaminaRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies max stamina.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Stamina recovery rate

`StaminaRecoverRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Stamina recovery will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Stamina loss rate

`PlayerStaminaCostRate=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies stamina consumption speed.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Max fullness multiplier

`PlayerMaxHungerRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Max Fullness will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Fullness loss rate

`GMHungerDecRatio=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies Fullness consumption speed.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Fullness from food rate

`GMBodyHungerAddRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies amount of Fullness recovered by eating.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Max hydration multiplier

`MaxBodyWaterRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Max Hydration will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Hydration loss rate

`GMWaterDecRatio=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies Hydration consumption speed.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Hydration from water rate

`GMBodyWaterAddRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies amount of Hydration recovered by drinking.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Max O2 multiplier

`MaxBreathRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies max Oxygen.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Max Oxygen will be multiplied by this value.

`BreathRecoverRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Max Oxygen will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### O2 loss speed

`PlayerBreathCostRate=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies Oxygen consumption speed.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Med recovery rate

`GMPlayerHealthRate=1`

>Value Range: 1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies amount of HP recovered from meds.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

### Food and med duration rate

`GMFoodDragDurationRate=1`

>Value Range: 0-10<br>
>Value Increment: 1<br>
>Description: Multiplies the duration of effect of food and meds.<br>
>Required to be set: No<br>
>Found under: *Survival*<br>

*** 

## NPCs

### All monster respawn time rate

`NpcRespawnRatio=1`

>Value Range: 0-10<br>
>Value Increment: 1<br>
>Description: Multiplies time before dead wild NPCs can respawn.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Monster NPC corpse despawn time

`AnimalBodyStayTime=300`

>Value Range: 10-300<br>
>Value Increment: 1<br>
>Description: Animal NPC corpses will disappear after this amount of time (in seconds)<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Human NPC corpse despawn time

`HumanBodyStayTime=10`

>Value Range: 0-60<br>
>Value Increment: 1<br>
>Description: Human NPC corpses will disappear after this amount of time (in seconds)<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Wild NPC corpse drop rate

`GMNPCLootableItemRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of items dropped by a wild NPC on death.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Wild NPC starting lv. rate

`NpcSpawnLevelRatio=1`

>Value Range: 1-100<br>
>Value Increment: 1<br>
>Description: Multiplies the level of wild NPCs, making them more powerful.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Wild NPC DMG rate

`WildNPCDamageRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the damage dealt by wild NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Wild NPC HP rate

`WildNPCHealthRate=1`

>Value Range: 0.1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the HP of wild NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Wild NPC speed rate

`WildNPCSpeedRate=1`

>Value Range: 0.1-5<br>
>Value Increment: 0.1<br>
>Description: Multiplies the movement speed of wild NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid NPC lv. rate

`CityNPCLevelRate=1`

>Value Range: 1-100<br>
>Value Increment: 1<br>
>Description: Multiplies the level of raid NPCs, making them more powerful.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid NPC DMG rate

`CityNPCDamageRate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the damage dealt by raid NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid NPC HP rate

`CityNPCHealthRate=1`

>Value Range: 0.1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the HP of raid NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid NPC speed multiplier

`CityNPCSpeedRate=1`

>Value Range: 0.1-5<br>
>Value Increment: 0.1<br>
>Description: Multiplies the movement speed of raid NPCs.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid NPC amt rate

`CityNPCNumRate=1`

>Value Range: 0.1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the total amount of raid NPCs summoned each round.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### NPC name display distance

`NpcDisplayDistance=50`

>Value Range: 0-50<br>
>Value Increment: 1<br>
>Description: Max distance at which you can see an NPC's name (in meters)<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Collectible resource spawn rate

`GMInventoryGainRate=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of resources received upon collection.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

### Raid corpse drop rate

`GMCityATKNPCLootItemRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of items dropped by a raid NPC on death.<br>
>Required to be set: No<br>
>Found under: *NPCs*<br>

*** 

## Construct DEF

### Player Beacon limit

`GMMaxHouseFlagNumber=1`

>Value Range: 1-5<br>
>Value Increment: 1<br>
>Description: Max number of Beacons each player can build.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Player work Construct limit

`GMSetGJConstructMaxNumRatio=1`

>Value Range: 1-10<br>
>Value Increment: 1<br>
>Description: Max number of work-type Constructs each player can build will be multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon trap limit

`GMHFTrapMaxNum=0`

>Value Range: 0-10000<br>
>Value Increment: 10<br>
>Description: Max number of traps that can be within Beacon coverage.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon turret limit

`GMHFTurretMaxNum=0`

>Value Range: 0-10000<br>
>Value Increment: 10<br>
>Description: Max number of turrets that can be within Beacon coverage.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Non-trap Construct DMG RES rate

`GMConstructDefenseRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage taken is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Trap DMG RES rate

`GMTrapDefenseRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage taken is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Turret DMG RES rate

`GMTurretDefenseRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage taken is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Trap DMG rate

`GMTrapDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies damage dealt by traps.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Turret DMG rate

`GMTurretDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies damage dealt by turrets.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Construct DUR rate

`GMConstructMaxHealthRatio=1`

>Value Range: 0.1-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies the max Durability of Constructs.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Construct DUR recovery rate

`GMConstructReturnHPRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the Durability recovery speed of placed Constructs.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Spacetime Beacon auto-repair rate

`GMHouseFlagRepairHealthRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the Durability recovery speed of Constructs within auto-repair range of a Beacon.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Oil Well work production rate

`GMTTC_Oil_Rate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies resources collected from Oil Wells.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Dew Collector work production rate

`GMWaterCollecter_Rate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies resources collected from Dew Collectors.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Mine work production rate

`GMTTC_Ore_Rate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies resources collected from Mines.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Fish Basket work production rate

`GMTTC_Fish_Rate=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies resources collected from Fish Baskets.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon player gun DMG RES rate

`CHFDamagedByPlayer=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage that beacons take from player firearms is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon player vehicle DMG RES rate

`CHFDamagedByVehicle=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage that beacons take from player vehicles is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon NPC DMG RES rate

`CHFDamagedByNpc=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Damage that beacons take from NPC attacks is multiplied by this value.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

### Beacon daily non-protection duration

`GMHouseFlagExcitantTime=3`

>Value Range: 0-24<br>
>Value Increment: 1<br>
>Description: Sets the amount of time that beacons can be attacked. The starting time of this period is set in-game.<br>
>Required to be set: No<br>
>Found under: *Construct DEF*<br>

*** 

## Resources

### Resource collection rate

`GMMaxRetrieveProductsRate=-1`

>Value Range: -1-1000<br>
>Value Increment: 1<br>
>Description: Controls max gains from collection. This value must be bigger than other collection rates.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Wood production rate

`GMTreeGainRate=1`

>Value Range: 0-1000<br>
>Value Increment: 1<br>
>Description: Multiplies amount of wood collected.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Plant production rate

`GMBushGainRate=1`

>Value Range: 0-1000<br>
>Value Increment: 1<br>
>Description: Multiplies amount of plants collected.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Ore production rate

`GMOreGainRate=1`

>Value Range: 0-1000<br>
>Value Increment: 1<br>
>Description: Multiplies amount of ore collected.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Crop production rate

`GMCropVegetableReapRatio=1`

>Value Range: 0-1000<br>
>Value Increment: 1<br>
>Description: Multiplies amount of crops collected.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Animal production rate

`GMFleshGainRate=1`

>Value Range: 1-1000<br>
>Value Increment: 1<br>
>Description: Multiplies amount of items collected from corpses.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

### Crop growth speed

`GMCropVegetableGrowRatio=1`

>Value Range: 0-100<br>
>Value Increment: 0.1<br>
>Description: Multiplies growth speed of planted crops.<br>
>Required to be set: No<br>
>Found under: *Resources*<br>

*** 

## Combat

### Melee DMG vs. NPC rate

`GMMeleeNpcDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies melee weapon damage that characters deal to NPCs.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Ranged DMG vs. NPC rate

`GMRangedNpcDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies ranged weapon damage that characters deal to NPCs.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Melee PVP DMG rate

`GMMeleePlayerDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies melee weapon damage that characters deal to players.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Ranged PVP DMG rate

`GMRangedPlayerDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies ranged weapon damage that characters deal to players.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Melee DMG vs. Constructs rate

`GMMeleeConstructDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies melee weapon damage that characters deal to Constructs.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Ranged DMG vs. Constructs rate

`GMRangedConstructDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies ranged weapon damage that characters deal to Constructs.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Collection tool DMG multiplier

`GMToolDamageRate=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies damage that tools deal to resources.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

### Durability loss multiplier

`GMDurabilityCostRatio=1`

>Value Range: 0-10<br>
>Value Increment: 0.1<br>
>Description: Multiplies durability lost when using tools, weapons, and armor.<br>
>Required to be set: No<br>
>Found under: *Combat*<br>

*** 

## Vehicles

### Vehicle vs. player DMG rate

`GMVehiclePlayerDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of damage vehicles deal to players.<br>
>Required to be set: No<br>
>Found under: *Vehicles*<br>

*** 

### Vehicle vs. Construct DMG rate

`GMVehicleConstructDamageRatio=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of damage vehicles deal to Constructs.<br>
>Required to be set: No<br>
>Found under: *Vehicles*<br>

*** 

### Vehicle collection rate

`GMVehicleDamageRate=1`

>Value Range: 0-100<br>
>Value Increment: 1<br>
>Description: Multiplies the amount of resources collected by vehicles.<br>
>Required to be set: No<br>
>Found under: *Vehicles*<br>

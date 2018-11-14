#### AllowPVP:   
Allows PVP in an area where otherwise is disabled (More info coming soon)

#### CommandBlackList:  
Blacklist certain commands from being run in an area

#### CommandWhiteList:
Whitelist certain commands to be used in an area

#### KeepLevel:
Prevents players levels dropping when they die in this area

#### EnterCommand:
Runs a command when the player enters this area

#### EnterMessage:
Sends a message to the player when they enter this area

#### ExitCommand:
Runs a command when a player exits this area

#### ExitMessage: 
Sends a message to the player when they leave this area

#### HealthRegen:
Health is regenerated when the player is in this area

#### InfiniteArrows:
*info coming soon*

#### KeepInventory:
A player will keep their inventory if they die in this area

#### NetherPortalConsoleCommand:
Runs a console command when a player enters a nether portal in this area

#### NetherPortalPlayerCommand:
Runs a player command when a player enters a nether portal in this area

#### NoChorusFruit:
Prevents players from teleporting when they eat chorus fruit in this area

#### NoCombatLoot:
*info coming soon*

#### NoEnderPearl:
Prevents players from teleporting when they throw an ender pearl in this area

#### NoEnter:
Prevents all players from entering this area

#### NoEnterPlayer:
Blocks specific players from entering this area

#### NoExpiration:
*more info coming soon*

#### NoFlight:
Prevents players from flying in this area

#### NoFluidFlow:
Prevents fluid from flowing in this area

#### NoGrowth:
Stop plants from growing (crops) and blocks from spreading (podzol, grass, seagrass, kelp) in this area

#### NoHunger:
Prevents players from starving in this area

#### NoItemDrop:
Prevents players from dropping items in this area

#### NoItemPickup:
Prevents players from picking up items in this area

#### NoLeafDecay:
Prevents leaves from decaying in this area

#### NoLootProtection:
*info coming soon*

#### NoMcMMODeathPenalty:
Disables McMMO death penalty - cancels McMMODeathPenalties when a player dies in a flagged area.

#### NoMcMMOSkills:
Disables McMMO experience gaining in the claim. Prevents mcMMO skill usage (activated skills, secondary skills, disarms, etc) in the flagged area. You might use this to create PvE challenge areas or specialized PvP arenas where mcMMO won't give some players an advantage over others.

#### NoMobDamage:
Prevents mob damage in this area

#### NoMobSpawns:
Prevents **ALL** mobs from spawning in this area, good or bad!

#### NoMonsterSpawns:
Prevents all bad mobs from spawning in this area

#### NoPetDamage:
Prevents players damaging pets in this area

#### NoPlayerDamage:
Prevents damaging players in this area

#### NoWeatherChange:
Disables weather change - prevents weather from changing in a world, even by operators using commands. If you change your mind about the weather in a world, you have to first disable the flag, then change the weather, then re-enable the flag. You should use this only with /setserverflag or /setworldflag, because it has no effect on individual land claims or subdivisions. Note: If you lock the weather during a thunderstorm, it will never end. If you lock the weather when there is no thunder, a storm will never come.

#### OwnerFly:
Allows an owner of a claim to fly within their own claim

#### OwnerMemberFly:
Allows owners of the claim and members with access trust or higher to fly within the claim

#### RespawnLocation:
Sets spawn location for the claim (Useful for PvP arenas). Overrides the usual respawn rules to respawn the player in a specific location who dies in the flagged area. For example, consider respawning a player at the beginning of a parkour challenge or just outside a pvp arena. You may optionally specify pitch and yaw (facing direction) as well. Example usages: /SetFlag RespawnLocation world 112.5 68 265.5 or /SetFlag RespawnLocation world 112.5 68 265.5 90 45

#### SpleefArena:
*info coming soon*

#### TrappedDestination:
Sets trapped destination for the claim (Useful for admin claims). Allows players to use GriefPrevention's /trapped command in administrative land claims by specifying where the player will go when he gets "unstuck". Ordinarily, administrative land claims don't allow players to use the command at all.
# Mapping Guide:
Welcome to the mapping guide for SBR, here you will learn all the necessary things for creating a compatible map that works correctly with SledBuild Remastered!

## Overview: 
Creating a map for SBR is **very easy**, here's a list of all the things you will need to know while making your map:
- Teams
- Stages
- Starting zones
- Finish zones
- Gates
- Pushers
- Spawns

Because of how Hammer works, some map items are **referenced by their class**, while others are **referenced by their name**. As a general rule, zones are referenced by class, the rest are referenced by name.

On each section you will find a table with all the **necessary information for each item**, and a detailed explanation of how to use them. That table will look like this:

**Item**: The name of the item, this is purely for reference.
**Type**: The type of item, can be an entity or a brush tied to an entity (Brush TTE).
**Class**: This will tell you what class the item must have.
**Name**: This will tell you what name the item must have.
**Identified by**: This will tell you if the item is referenced by name or class (not important).
**Texture**: This is a recommended texture for the item, in case that it is a brush.

***

## Teams
In SBR there are two teams: The **building team**, and the **racing team**. Each team determines **what players can and cannot do**. Keep this concept in mind, as it will be referenced a lot through this guide.

Builders:
- They **can** spawn props/vehicles to **create their sled**.
- They **shouldn't** be able to step into the racing track.

Racers:
- They **cannot** spawn props/vehicles.
- They are **allowed into the racing track** when the race starts.

***

## Stages
The stages are the **different states** the SBR gamemode can be in, they **dictate what happens, and control the map**. As for now, there are only 3 stages:
- **Waiting**: Nothing happens, the round is about to start.
- **Starting**: The race starts, gates are opened and players are let through.
- **Racing**: Gates are closed, the race is now on course.

Once started they **constantly repeat** the same pattern that we call **rounds**:

Waiting -> Starting -> Racing -> Waiting -> ...

***

## Starting zones:
The start zone (or starting zones), is where players must be in order to **participate in the upcoming race**, you can have as many starting zones as you like, and there must always be **at least one**.

| Item | Type | Class | Name | Identified by | Texture |
|---|---|---|---|---|---|
| Start Zone | Brush TTE | **sbr_start_zone** | - | Class | trigger |


Every time a player enters a starting zone, they will be put in the **racing team**, and every time they leave, they will be put in the **building team**.

Once the race starts, all players inside a starting zone **will be considered part of the race**, and they will be allowed into the racing track during the **starting stage**.

While in a starting zone on race start:
- Players riding a sled will be part of the race.
- Players without a sled will die.
- Racers are not allowed to exit the start zone without a sled.
- Builders are not allowed to enter the start zone.

Tips:
- The starting zone **filters players that have no sled**, make sure that a player has to cross the start zone in order to step into the racing track (leave no gaps), otherwise you could end up with builders in the racing track, or racers without a sled.
- Make it clear **where the starting zone is** (visual indicators), players **must know** they are inside of it.
- Make starting zones **big enough** for players to fit themselves and their sleds.

***

## Finish zones:
The finish zone (or finish zones), is what players must touch in order to **finish the race**, you can have multiple finish zones, and there must always be **at least one**.

| Item | Type | Class | Name | Identified by | Texture |
|---|---|---|---|---|---|
| Finish Zone | Brush TTE | **sbr_finish_zone** | - | Class | trigger |

When a player that is racing touches the finish zone, they **finish the race**. Soon after they will be teleported back to spawn. Empty sleds that touch the finish zone will also be teleported back to spawn, to be retrieved by their respective owners.

When touching the finish zone:
- Racing players will finish the race and be teleported to spawn.
- Players without a sled will die (you can't finish without a sled).
- Empty sleds will be teleported to spawn.

Tips:
- The **only way** to finish the race is for the player to **touch the finish zone while inside their sled**. Make sure they can't miss it.
- Make it clear **where the finish zone is** (visual indicators), it helps people trying to set a record time/speed run a map.
- Make finish zones **big enough** for players to fit while inside their sleds. Otherwise they won't be able to finish the race.

***

## Gates:
Gates are the **physical barriers** that keep the players from going into the racing track when they are not supposed to, you can have as many gates as you want, and you must always have **at least one**.

| Item | Type | Class | Name | Identified by | Texture |
|---|---|---|---|---|---|
| Gate | Brush TTE | func_brush | **sbr_gate** | Name | - |

Gates are only open during the **starting stage**, then they are closed during the whole duration of the race, and the waiting time after it.

Tips:
- Gates are the **only barrier** that prevent players from stepping on to the racing track when they are not supposed to, make sure that **players can't get past/clip through it**.
- Make the gates big enough for sled to fit through.

***

## Pushers:
Just as the name suggests, pushers **push the sleds once the race starts**, this is necessary to give racers that little help to get moving and into the racing track. You can have as many pushers as you want, but you must have **at least one**.

| Item | Type | Class | Name | Identified by | Texture |
|---|---|---|---|---|---|
| Pusher | Brush TTE | trigger_push | **sbr_pusher** | Name | trigger |

Pushers are only enabled during the **starting stage**. Then they are turned off.

Tips:
- Make sure that your pushers apply **enough force to get the sleds moving**.
- Make your pushers are **big enough** to cover all the starting zones.

***

## Spawns:
Spawns are the **places where players will be teleported** when finishing the race, or when the race ends. You can have as many spawns as you want, and must have **at least one**. Though I recommend having a minimum of **6 to 8 spawns** so players don't get crammed into a single spawn when finishing the race at the same time.

Spawns have a very interesting **optional** feature. Usually spawns are named `sbr_spawn` and the gamemode doesn't differentiate between them. When it's time to teleport a player it will choose one at random and thats it. But if you want, you can add up to **3 specific spawns** to your map, and the gamemode will use them instead of the random ones. These spawns are called `sbr_spawn_1`, `sbr_spawn_2` and `sbr_spawn_3` (you can use some, all, or none). And if present they **will be used to teleport the podium finishers** of the current race.

| Item | Type | Class | Name | Identified by | Texture |
|---|---|---|---|---|---|
| Spawn | Entity | info_target | **sbr_spawn** | Name | - |

Tips:
- Make sure to have enough spawns so sleds don't end up all in the same one.
- Make use of the specific spawns to give your map a more polished look.
- Remember that specific spawns are **optional**, you don't have to use them. And they don't replace the random spawns, they are used in addition to them.


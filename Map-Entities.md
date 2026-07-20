# Entities
This section presents the entities required for the mod to function correctly. If you're developing your own map, please place these entities according to their descriptions.

## Checkpoint
```
classname: trigger_multiple
targetname: checkpoint%number%
```

Checkpoints determine the racer's path on the track and help calculate the player's current position. The more checkpoints, the better. A checkpoint looks like a trigger that the racer crosses.

The very first checkpoint, which also closes the lap, has the targetname **`checkpoint1`**. This checkpoint is also called the finish checkpoint. Subsequent checkpoints are designated **`checkpoint2`**, **`checkpoint3`**, and so on. The number of checkpoints is limited only by the game engine.

The finish checkpoint should be placed on a straight section of the map, away from turns on either side. This will allow the race to be reversed.

<img width="1280" alt="Checkpoint" src="https://github.com/user-attachments/assets/3be5b914-23eb-4a91-a999-3ff9e0461745" />

## Start point
```
classname: info_target
targetname: car_start%number%
```

Before the race begins, racers appear in front of the finish checkpoint. Their coordinates and direction are determined by start points. The server supports up to 32 players, so 32 points must be created. Each point must have a unique targetname: **`car_start01`**, **`car_start02`**, etc. The recommended distance between points is 64 units. The distance above the road is approximately 48 units. Keep in mind the angle of the start point, which faces the finish checkpoint.

The default player spawn points (**`info_player_deathmatch`** and **`info_player_start`**) should be hidden outside the race track. There should also be 32 of them. Using only the **`info_player_start entity`** class is sufficient.

<img width="1280" alt="Start point" src="https://github.com/user-attachments/assets/7c4778e6-ce80-4b2b-9179-7e9850d14cd3" />

## Reset point
```
classname: info_target
targetname: reset%number%
```

Reset points are used to specify where the racer should be teleported when the **R** button is held down or when entering a reset zone. These entities are very similar to [start points](#start-point), but are typically placed near their [checkpoint](#checkpoint). The targetname is set strictly according to the checkpoint: if the checkpoint is specified as **`checkpoint2`**, then the reset point is specified as **`reset2`**. The reset point's direction is oriented in the direction the racer is moving. Reset points are preferably placed slightly ahead of the checkpoint.

<img width="1280" alt="Reset point" src="https://github.com/user-attachments/assets/0c2cd8c4-5a45-4589-bebd-dd0c5ea14375" />

## Item spawn
```
classname: info_target
targetname: bonus
```

Item capsules appear during the race and reward the player with a random item when collected. Spawns can be placed randomly, just above the ground.

<img width="1280" alt="Item spawn" src="https://github.com/user-attachments/assets/bf4b80e7-e4c8-4b0c-9b49-73b1ead2f3ba" />

## UFO
```
classname: info_target
targetname: ufo%number%
```

UFO spawn points indicate where flying saucers will be spawned when the appropriate item is used. The saucers are placed almost at ground level in the center of the road. The targetname is set strictly according to the [checkpoint](#checkpoint): if the checkpoint is specified as **`checkpoint2`**, then the UFO spawn point is specified as **`ufo2`**. The point's angle is either aligned with the racer's direction of travel or opposite it if the UFO's lights need to be reversed.

The spawn point has optional parameters: **skin** and **body**. The **skin** determines the distance between adjacent UFOs in a row, and the **body** determines the number of flying saucers in a row.

The first UFO spawn point (**`ufo1`**) should be placed before the finish checkpoint for reverse racing mode to work correctly. Placing spawn points near turns can spoil the mood of racers.

<img width="1280" alt="UFO" src="https://github.com/user-attachments/assets/b423e288-503a-4ef2-a5ea-ab39fa4fc341" />

## Reset zone
```
classname: trigger_multiple
targetname: reset
```
Upon entering a reset zone, the racer is teleported to the [reset point](#reset-point). These zones are created to define the area of ​​the level that "kills" the racer.

## Booster
```
classname: trigger_multiple
targetname: kart_booster
```
Booster slows down the car when the driver drives on it. The **scale** value determines how much the car's top speed should be multiplied by. For example, a **scale** value of 0.5 will slow the player down by 2 times, while a value of 2.0 will speed it up by 2 times.

The booster can be used as a pulse acceleration in a specific direction. To do this, create an **info_target** with the required **angles** and assign it as a **target**. Keep in mind that the created **info_target** will be deleted by the mod when the game starts, so use it as a temporary entity.

<img width="1280" alt="Booster" src="https://github.com/user-attachments/assets/16731f21-6dd5-4b32-8790-712db781794f" />
<img width="1280" alt="Booster's target" src="https://github.com/user-attachments/assets/aae623b8-f94f-4acd-9dde-22a9efd89140" />

## Grass
```
classname: trigger_multiple
targetname: kart_grass
```
Grass is equivalent to a [booster](#booster) with a **scale** value of 0.5.

## Prepare position
```
classname: info_target
targetname: kart_preppos
```
**Prepare position** is used to create your own character selection room and to set your own car coordinates. This entity works in conjunction with [prepare target](#prepare-target) entity.

<img width="1280" alt="Prepare position" src="https://github.com/user-attachments/assets/19dd7e16-ced1-4d08-82dc-fa28b4658f1d" />

## Prepare target
```
classname: info_target
targetname: kart_preptarget
```
**Prepare target** is used to create your own character selection room and a **trigger_camera** aimed at that entity. This entity works in conjunction with [prepare position](#prepare-position) entity.

<img width="1280" alt="Prepare target" src="https://github.com/user-attachments/assets/6edb96b2-763a-4084-9ae0-2ccebbf22e82" />

# Events
This section presents game events that can be processed on the map.

## Change path direction
This event is called when the driving direction is changed, which occurs when the `kart_reverse_available` cvar is enabled. During the event, entities with the following targetnames are activated:
* **`kart_chpath_direct`** - direct (default) path
* **`kart_chpath_reverse`** - reverse path
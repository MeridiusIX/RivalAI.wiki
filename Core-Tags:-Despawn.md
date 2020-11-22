The Despawn System in Rival AI is used to control when an NPC ship should either Retreat and/or Despawn.

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|UsePlayerDistanceTimer|
|:----|:----|
|Tag Format:|`[UsePlayerDistanceTimer:Value]`|
|Description:|This tag specifies if a despawn timer should be started if there are no players in the area near the NPC.|
|Allowed Values:|`true`<br>`false`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|PlayerDistanceTimerTrigger|
|:----|:----|
|Tag Format:|`[PlayerDistanceTimerTrigger:Value]`|
|Description:|Specifies the time that a player must be outside of the `PlayerDistanceTrigger` distance from the NPC before the despawn occurs.|
|Allowed Values:|Any Number Higher Than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|PlayerDistanceTrigger|
|:----|:----|
|Tag Format:|`[PlayerDistanceTrigger:Value]`|
|Description:|Specifies the max distance a player can be from the NPC before the Player Distance Timer starts.|
|Allowed Values:|Any Number Higher Than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|UseNoTargetTimer|
|:----|:----|
|Tag Format:|`[UseNoTargetTimer:Value]`|
|Description:|This tag specifies if a retreat timer should be started if there are no valid targets in the area near the NPC.|
|Allowed Values:|`true`<br>`false`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|NoTargetTimerTrigger|
|:----|:----|
|Tag Format:|`[NoTargetTimerTrigger:Value]`|
|Description:|Specifies the time that must pass without finding a valid target before the NPC retreats.|
|Allowed Values:|Any Number Higher Than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|UseRetreatTimer|
|:----|:----|
|Tag Format:|`[UseRetreatTimer:Value]`|
|Description:|This tag specifies if a retreat timer should be started immediately after the NPC spawns. Once the timer reaches 0, the NPC would abandon anything it was currently doing and retreat/despawn.|
|Allowed Values:|`true`<br>`false`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|RetreatTimerTrigger|
|:----|:----|
|Tag Format:|`[RetreatTimerTrigger:Value]`|
|Description:|Specifies the time from spawn that it will take for the Behavior to trigger the Retreat function.|
|Allowed Values:|Any Number Higher Than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|RetreatDespawnDistance|
|:----|:----|
|Tag Format:|`[RetreatDespawnDistance:Value]`|
|Description:|Specifies the max distance a player can be from the NPC after it begins retreating before the NPC depsawns.|
|Allowed Values:|Any Number Higher Than `0`|
|Multiple Tag Allowed:|No|


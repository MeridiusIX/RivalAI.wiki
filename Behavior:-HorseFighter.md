**Behavior Description:** One day, the fighter behavior went out for a few drinks. It ended up going home with the Horsefly behavior for some consensual... well, you can use your imagination (or don't, that's probably the sane thing to do).

HorseFighter is a combination between the Horsefly and Fighter behaviors. Its main behavior mostly resembles the Horsefly movements where it will fly around a target in randomized patters and engage targets with Turrets. 

Internally, there is a timer that toggles a switch between Fighter and Horsefly. If the switch is activated and the NPC grid is within range of the target, the behavior will switch to the Rotate and Strafe behavior of the Fighter, engaging with Static Weapons. 

After the timer triggers the switch to turn off again, the behavior will resume Horsefly-like flight patterns until the timer once again activates the switch.

***

**Core System Tag Defaults:**

|System:|Tag:|Value:|
|:----|:----|:----|
|AutoPilot|OffsetSpaceMinDistFromTarget|`150`|
|AutoPilot|OffsetSpaceMaxDistFromTarget|`300`|
|AutoPilot|OffsetPlanetMinDistFromTarget|`150`|
|AutoPilot|OffsetPlanetMaxDistFromTarget|`300`|
|AutoPilot|OffsetPlanetMinTargetAltitude|`-200`|
|AutoPilot|OffsetPlanetMaxTargetAltitude|`200`|
|AutoPilot|AllowStrafing|`true`|
|Despawn|UseNoTargetTimer|`true`|
|Target Profile|Default Profile|`Enemy Players`|
|Weapons|UseStaticGuns|`true`|

***

Below are the custom tags you can use for the Horsefly Behavior:

<!--HorseFighterWaypointWaitTimeTrigger-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterWaypointWaitTimeTrigger|
|:----|:----|
|Tag Format:|`[HorseFighterWaypointWaitTimeTrigger:Value]`|
|Description:|This tag specifies the amount of time the NPC will wait after arriving at a random waypoint before moving to the next.|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

<!--HorseFighterWaypointAbandonTimeTrigger-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterWaypointAbandonTimeTrigger|
|:----|:----|
|Tag Format:|`[HorseFighterWaypointAbandonTimeTrigger:Value]`|
|Description:|This tag specifies the amount of time before the NPC will recalculate a random waypoint if they have not reached the current random waypoint (eg target obstructed, etc).|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

<!--HorseFighterTimeApproaching-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterTimeApproaching|
|:----|:----|
|Tag Format:|`[HorseFighterTimeApproaching:Value]`|
|Description:|This tag specifies the amount of time before the NPC will spend in Horsefly mode before switching to Fighter mode (if in range of the target based on the EngageDistance tags).|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

<!--HorseFighterTimeEngaging-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterTimeEngaging|
|:----|:----|
|Tag Format:|`[HorseFighterTimeEngaging:Value]`|
|Description:|This tag specifies the amount of time before the NPC will spend in Fighter mode before switching to Horsefly mode.|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterEngageDistanceSpace|
|:----|:----|
|Tag Format:|`[HorseFighterEngageDistanceSpace:Value]`|
|Description:|This tag specifies the distance (while in space) from a target the NPC must be within before it will switch to its "rotate and strafe" mode.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterEngageDistancePlanet|
|:----|:----|
|Tag Format:|`[HorseFighterEngageDistancePlanet:Value]`|
|Description:|This tag specifies the distance (while in natural gravity) from a target the NPC must be within before it will switch to its "rotate and strafe" mode.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterDisengageDistanceSpace|
|:----|:----|
|Tag Format:|`[HorseFighterDisengageDistanceSpace:Value]`|
|Description:|This tag specifies the distance (while in space) from a target the NPC must be from before it will switch back to regular AutoPilot to pursue the target.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseFighterDisengageDistancePlanet|
|:----|:----|
|Tag Format:|`[HorseFighterDisengageDistancePlanet:Value]`|
|Description:|This tag specifies the distance (while in natural gravity) from a target the NPC must be from before it will switch back to regular AutoPilot to pursue the target.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|
**Behavior Description:** The Horsefly behavior is designed for ships of any size that use Turrets as their primary means of attack. The behavior flies to the area of a target. Once within range, the NPC will fly to random positions around the target while the turrets engage. If the NPC cannot reach one of the waypoints after a certain time, it will recalculate a new waypoint. This behavior does not use Static Weapons.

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
|Despawn|UseNoTargetTimer|`true`|
|Target Profile|TargetType|`Player`|
|Target Profile|TargetRelation |`Enemy`|
|Target Profile|TargetOwner|`Player`|

***

Below are the custom tags you can use for the Horsefly Behavior:

<!--HorseflyWaypointWaitTimeTrigger-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseflyWaypointWaitTimeTrigger|
|:----|:----|
|Tag Format:|`[HorseflyWaypointWaitTimeTrigger:Value]`|
|Description:|This tag specifies the amount of time the NPC will wait after arriving at a random waypoint before moving to the next.|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

<!--HorseflyWaypointAbandonTimeTrigger-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|HorseflyWaypointAbandonTimeTrigger|
|:----|:----|
|Tag Format:|`[HorseflyWaypointAbandonTimeTrigger:Value]`|
|Description:|This tag specifies the amount of time before the NPC will recalculate a random waypoint if they have not reached the current random waypoint (eg target obstructed, etc).|
|Allowed Values:|Any integer `0` or greater<br />|
|Multiple Tag Allowed:|No|

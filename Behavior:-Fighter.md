**Behavior Description:** The fighter behavior is designed primarily for small grid drones or fighter craft. It utilizes Forward Facing Static Weapons to engage targets. The behavior will approach the target, and then once it reaches a specified distance, it will switch to another mode where it will rotate towards the target to engage with weapons, while occasionally strafing.

***

**Core System Tag Defaults:**

|System:|Tag:|Value:|
|:----|:----|:----|
|AutoPilot|AllowStrafing|`true`|
|Despawn|UseNoTargetTimer|`true`|
|Target Profile|TargetType|`Player`|
|Target Profile|TargetRelation |`Enemy`|
|Target Profile|TargetOwner|`Player`|
|Weapons|UseStaticGuns|`true`|

***

The Fighter behavior type also has some custom Trigger Types as well. Below they are described:

|Type:|Description:|
|:----|:----|
|`BehaviorTriggerA`|This trigger is activated when the Fighter is within Strafe / Rotate to Target distance (ie Engage).|
|`BehaviorTriggerB`|This trigger is activated when the Fighter is outside Strafe / Rotate to Target distance (ie Approach).|

***

Below are the custom tags you can use for the Fighter Behavior:

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|FighterEngageDistanceSpace|
|:----|:----|
|Tag Format:|`[FighterEngageDistanceSpace:Value]`|
|Description:|This tag specifies the distance (while in space) from a target the NPC must be within before it will switch to its "rotate and strafe" mode.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|FighterEngageDistancePlanet|
|:----|:----|
|Tag Format:|`[FighterEngageDistancePlanet:Value]`|
|Description:|This tag specifies the distance (while in natural gravity) from a target the NPC must be within before it will switch to its "rotate and strafe" mode.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|FighterDisengageDistanceSpace|
|:----|:----|
|Tag Format:|`[FighterDisengageDistanceSpace:Value]`|
|Description:|This tag specifies the distance (while in space) from a target the NPC must be from before it will switch back to regular AutoPilot to pursue the player.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|

|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|FighterDisengageDistancePlanet|
|:----|:----|
|Tag Format:|`[FighterDisengageDistancePlanet:Value]`|
|Description:|This tag specifies the distance (while in natural gravity) from a target the NPC must be from before it will switch back to regular AutoPilot to pursue the player.|
|Allowed Values:|Any number greater than `0`|
|Multiple Tag Allowed:|No|
**Behavior Description:** The Nautical behavior is a specialized behavior that is designed to work with [Jakaria's Water Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2200451495). This behavior allows NPCs to navigate to a target while floating in water. It uses pathfinding to navigate around terrain obstacles, allowing it reach targets that may be hiding among complex terrain and water. NPCs using this behavior must be spawned in water, otherwise they will not be able to move.

***

**Core System Tag Defaults:**

|System:|Tag:|Value:|
|:----|:----|:----|
|AutoPilot|Default Primary Profile|[Click Here](https://github.com/MeridiusIX/RivalAI/blob/master/Data/GenericProfiles/Autopilot/Nautical.sbc)|

***

The Nautical behavior type also has some custom Trigger Types as well. Below they are described:

|Type:|Description:|
|:----|:----|
|`BehaviorTriggerA`|This trigger is activated when the Nautical is within Strafe / Rotate to Target distance (ie Engage).|
|`BehaviorTriggerB`|This trigger is activated when the Nautical is outside Strafe / Rotate to Target distance (ie Approach).|

***

**Behavior Tags:**

See the AutoPilot Profile guide for compatible tags with this behavior.
RivalAI has a built in debug mode that will add events from NPC behavior to the Game Log (SpaceEngineers_YYYYMMDD_HHMMSSmmm.log).

Below is a reference of all the Debug Commands and what they will add to the log. Please note, if you save your game with these options enabled, they will be enabled the next time you load that world.

***

<!--DebugMode  -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|DebugMode|
|:----|:----|
|Command Format:|`/RAI.Debug.DebugMode.Value`|
|Description:|This command Enables or Disables RivalAI's Debug Mode.|
|Allowed Values:|`true`<br>`false`|

<!--RemoveAll -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|RemoveAll|
|:----|:----|
|Command Format:|`/RAI.Debug.RemoveAll.Value`|
|Description:|This command Disables Debug Mode and all logging options. This option can be used to quickly turn off debug mode, or to reset all the logging options.|
|Allowed Values:|`true`<br>`false`|

<!--DebugDrawToggle -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|DebugDrawToggle|
|:----|:----|
|Command Format:|`/RAI.DebugDrawToggle.Value`|
|Description:|This command enables/disables a debug draw mode that will draw a line from an NPC to its current waypoint. Does not work on servers / multiplayer. This command also does not persist with saving the game.|
|Allowed Values:|`true`<br>`false`|

<!--Action -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Action|
|:----|:----|
|Command Format:|`/RAI.Debug.Action.Value`|
|Description:|This command enables logging for certain Actions when they are executed.|
|Allowed Values:|`true`<br>`false`|

<!--BehaviorSetup -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|BehaviorSetup|
|:----|:----|
|Command Format:|`/RAI.Debug.BehaviorSetup.Value`|
|Description:|This command enables logging when the behavior is being intialized. This is good for catching many types of  errors.|
|Allowed Values:|`true`<br>`false`|

<!--Chat -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Chat|
|:----|:----|
|Command Format:|`/RAI.Debug.Chat.Value`|
|Description:|This command enables logging when the behavior uses Chat Actions.|
|Allowed Values:|`true`<br>`false`|

<!--Condition -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Condition|
|:----|:----|
|Command Format:|`/RAI.Debug.Condition.Value`|
|Description:|This command enables logging for Condition Profiles.|
|Allowed Values:|`true`<br>`false`|

<!--Despawn -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Despawn|
|:----|:----|
|Command Format:|`/RAI.Debug.Despawn.Value`|
|Description:|This command enables logging for when the NPC uses the Despawn system.|
|Allowed Values:|`true`<br>`false`|

<!--Collision -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Collision|
|:----|:----|
|Command Format:|`/RAI.Debug.Collision.Value`|
|Description:|This command enables logging for the Collision System in the Autopilot.|
|Allowed Values:|`true`<br>`false`|

<!--Spawn -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Spawn|
|:----|:----|
|Command Format:|`/RAI.Debug.Spawn.Value`|
|Description:|This command enables logging for Spawn Profiles.|
|Allowed Values:|`true`<br>`false`|

<!--Target -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Target|
|:----|:----|
|Command Format:|`/RAI.Debug.Target.Value`|
|Description:|This command enables logging for the Target System.|
|Allowed Values:|`true`<br>`false`|

<!--TargetAcquisition -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|TargetAcquisition|
|:----|:----|
|Command Format:|`/RAI.Debug.TargetAcquisition.Value`|
|Description:|This command enables logging for when Target Acquisition is being processed (can produce lots of results in log).|
|Allowed Values:|`true`<br>`false`|

<!--TargetEvaluation -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|TargetEvaluation|
|:----|:----|
|Command Format:|`/RAI.Debug.TargetEvaluation.Value`|
|Description:|This command enables logging for when Target Evaluation is being processed (can produce lots of results in log).|
|Allowed Values:|`true`<br>`false`|

<!--Trigger -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Trigger|
|:----|:----|
|Command Format:|`/RAI.Debug.Trigger.Value`|
|Description:|This command enables logging for when the Trigger System is being processed.|
|Allowed Values:|`true`<br>`false`|

<!--Weapon -->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Weapon|
|:----|:----|
|Command Format:|`/RAI.Debug.Weapon.Value`|
|Description:|This command enables logging for when Weapons are being processed / used.|
|Allowed Values:|`true`<br>`false`|
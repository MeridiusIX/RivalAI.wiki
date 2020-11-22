The Damage System in Rival AI is used to monitor when damage is taken and how to respond to it.

<!--UseDamageDetection-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|UseDamageDetection|
|:----|:----|
|Tag Format:|`[UseDamageDetection:Value]`|
|Description:|This tag specifies if an NPC grid should monitor for Damage. When damage is detected, it can be used to with the Trigger System to activate Action Profiles.<br /><br />This tag only need to be assigned to `true` if you plan to use the Accumulated Damage Conditions in a `Condition Profile` without having Trigger Profiles that watch for Damage events. If you include any Trigger Profile that watches Damage, this value will default to `true`|
|Allowed Values:|`true`<br>`false`|
|Multiple Tag Allowed:|No|

<!---->











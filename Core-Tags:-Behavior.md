Behavior Profiles in Rival AI are how you give your NPC grids special behaviors. After specifying a `BehaviorName` tag that gives your behavior its basic movement patterns, you can then attach all sorts of other tags to the behavior that define its Autopilot rules, Targeting rules, and Triggers that execute when certain conditions are met!

Here is an example of how a Behavior Profile definition is setup:

```
<?xml version="1.0"?>
<Definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <EntityComponents>

    <EntityComponent xsi:type="MyObjectBuilder_InventoryComponentDefinition">
      <Id>
          <TypeId>Inventory</TypeId>
          <SubtypeId>RAI-ExampleActionProfile</SubtypeId>
      </Id>
      <Description>

      [RivalAI Behavior]
      
      [BehaviorName:Horsefly]
	
      [AutopilotData:RAI-ExampleAutopilotProfile]
      [TargetData:RAI-ExampleTargetProfile]
      [Triggers:RAI-ExampleTriggerA]
      [Triggers:RAI-ExampleTriggerB]

      </Description>
      
    </EntityComponent>

  </EntityComponents>
</Definitions>
```

Below are the tags you are able to use in your Behavior Profiles:  

<!--BehaviorName-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|BehaviorName|
|:----|:----|
|Tag Format:|`[BehaviorName:Value]`|
|Description:|This tag specifies the type of preset behavior that you NPC should use. Depending on what type you choose, additional tags become available for use (see Behavior Specific Tags section for more details)|
|Allowed Values:|`Fighter`<br>`HorseFighter`<br>`Horsefly`<br>`Passive`<br>`Strike`|
|Multiple Tag Allowed:|No|

<!--AutopilotData-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|AutopilotData|
|:----|:----|
|Tag Format:|`[AutopilotData:Value]`|
|Description:|This tag specifies the Autopilot Profile that you want your behavior to use.|
|Allowed Values:|Any Autopilot Profile SubtypeId|
|Multiple Tag Allowed:|No|

<!--SecondaryAutopilotData-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|SecondaryAutopilotData|
|:----|:----|
|Tag Format:|`[SecondaryAutopilotData:Value]`|
|Description:|This tag specifies a second Autopilot Profile that you want your behavior to use. Some behaviors may require this, otherwise it is optional.|
|Allowed Values:|Any Autopilot Profile SubtypeId|
|Multiple Tag Allowed:|No|

<!--TertiaryAutopilotData-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|TertiaryAutopilotData|
|:----|:----|
|Tag Format:|`[TertiaryAutopilotData:Value]`|
|Description:|This tag specifies a third Autopilot Profile that you want your behavior to use. Some behaviors may require this, otherwise it is optional.|
|Allowed Values:|Any Autopilot Profile SubtypeId|
|Multiple Tag Allowed:|No|

<!--TargetData-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|TargetData|
|:----|:----|
|Tag Format:|`[TargetData:Value]`|
|Description:|This tag specifies the Target Profile that you want your behavior to use when acquiring targets.|
|Allowed Values:|Any Target Profile SubtypeId|
|Multiple Tag Allowed:|No|

<!--OverrideTargetData-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|OverrideTargetData|
|:----|:----|
|Tag Format:|`[OverrideTargetData:Value]`|
|Description:|This tag specifies the Target Profile that you want your behavior to use when acquiring targets from Actions (eg Damage Attacker, Received From Command, Received From Turret, etc).|
|Allowed Values:|Any Target Profile SubtypeId|
|Multiple Tag Allowed:|No|

<!--Triggers-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Triggers|
|:----|:----|
|Tag Format:|`[Triggers:Value]`|
|Description:|This tag specifies Trigger Profiles that you want your behavior to use.|
|Allowed Values:|Any Trigger Profile SubtypeId|
|Multiple Tag Allowed:|Yes|

<!--TriggerGroups-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|TriggerGroups|
|:----|:----|
|Tag Format:|`[TriggerGroups:Value]`|
|Description:|This tag specifies TriggerGroup Profiles that you want your behavior to use.|
|Allowed Values:|Any TriggerGroup Profile SubtypeId|
|Multiple Tag Allowed:|Yes|

<!--RemoteControlCode-->
|Tag:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|RemoteControlCode|
|:----|:----|
|Tag Format:|`[RemoteControlCode:Value]`|
|Description:|This tag specifies a code that is attached to the Remote Control and then registered with the Modular Encounters Spawner. This allows you to setup other SpawnGroups to spawn inside/outside a certain distance of this Remote Control while it is active.|
|Allowed Values:|Any String Value|
|Multiple Tag Allowed:|No|
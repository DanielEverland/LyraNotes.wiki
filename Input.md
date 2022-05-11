Uses [Enhanced Input](https://docs.unrealengine.com/4.26/en-US/InteractiveExperiences/Input/EnhancedInput/)


**Input Mappings** (IA_) binds keys to input actions (For instance, Left Shift to IA_Dash)

**Input Config** (InputData_) binds Input Mappings to GameplayTags (For instance, IA_Dash to InputTag.Ability.Dash)

Abilities can then specify which tags they listen to

![image](https://user-images.githubusercontent.com/5272590/167834554-13bd8197-ae4f-4752-b9fb-00f8d7eb1f9e.png)
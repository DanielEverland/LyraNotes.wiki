# Experience UI
Much of Lyra's UI is created using Experiences, which is a wrapper class for UE5's Game Feature system.

Each experience can specify an array of different types of features, one of which adding UI to the game. UI is split into two concepts; `Layout` and `Widget`.

A `Layout` specifies places on the viewport where `Widgets` can be place. Each location is identified using a single `GameplayTag`
A `Widget` consists of a type of `UserWidget` and a `GameplayTag`. The `UserWidget` type is instantiated and placed into a layout that contains a matching `GameplayTag`.

Below is a `Layout` used in Lyra. The text objects in the screenshot are `GameplayTags` where `Widget`s can spawn.
![image](https://user-images.githubusercontent.com/5272590/167852899-fa641e2e-e65a-452f-83ac-4193e7d8f3bc.png)

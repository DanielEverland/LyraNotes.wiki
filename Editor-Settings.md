Editor settings are implemented using `UDeveloperSettingsBackedByCVars`

Settings are read using `GetDefault<>` i.e. `GetDefault<ULyraDeveloperSettings>()`

![image](https://user-images.githubusercontent.com/5272590/167801636-467b28a8-6df0-4f09-9c17-8fbbbec227a8.png)

Affected classes:
```
ULyraCosmeticDeveloperSettings
ULyraDeveloperSettings
ULyraPlatformEmulationSettings
ULyraWeaponDebugSettings
```
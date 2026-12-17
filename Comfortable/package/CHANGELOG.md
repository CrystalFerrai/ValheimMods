## Unreleased

* Added a config option for the time spent resting before the rested buff is applied. Game default 20 seconds.

## 1.2.3

* Updated mod package and documentation. No functional changes.

## 1.2.2

* Update to ConditionalConfigSync 1.0.6 which supports server-controlled configuration for requiring the mod on clients.
* Removed `ModRequired` config value. The new ConditionalConfigSync.ModRequirements.cfg file in the ConditionalConfigSync config replaces this feature.

## 1.2.1

* Added `ModRequired` config value. If set to true on a server (default), connecting clients must have the mod installed. If false, the mod is optional for clients. Mod features may not work reliably if any clients do not have the mod installed.

## 1.2.0

* Added server config sync via [ConditionalConfigSync](https://thunderstore.io/c/valheim/p/shudnal/ConditionalConfigSync)

## 1.1.0

* Updated for Valheim 1.0

## 1.0.5

* Updated BepinEx version

## 1.0.4

* Updated for game compatibility

## 1.0.3

* Updated BepinEx version
* Updated .NET version

## 1.0.2

* Updated BepinEx version

## 1.0.1

* Updated BepinEx version

## 1.0.0

* Initial release

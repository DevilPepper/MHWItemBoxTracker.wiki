# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [1.0.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.3.0...v1.0.0) (2021-05-01)

## [0.3.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.25...v0.3.0) (2021-05-01)


### ⚠ BREAKING CHANGES

* **settings:** settings.json has a different format than before. You shouldn't have to do anything. For the forseeable future, ItemBoxTracker will convert your old settings to the new one by copying your list into the Always config

Note: these new options are not in use yet, but they will be soon and there will be a settings menu exposed in HunterPie that you can use to configure them

### Features

* **settings:** create new settings classes to support up comming features ([194fdf8](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/194fdf8549830c518ba0b7ce1551c727d03df9c1))
* **settings:** try loading new config or fallback on deprecated config and convert to new one ([cb4273e](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/cb4273e57417d7640419c62690f7b841d40f8376))


### Bug Fixes

* only load item box in event handlers ([4862c65](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/4862c65240b767b5fa4500ad3ef0eec20993d01f))

### [0.2.23](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.22...v0.2.23) (2021-04-30)


### Features

* **settings:** add settings UI with dummy controls ([1ef0d61](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/1ef0d616c1232d47ca9805b44dfffcb3f768ed6c))


### Bug Fixes

* **scripts:** use non ambiguous type name instead of ItemBoxTracker to get assembly version ([e8be2e2](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/e8be2e28ec2d017c688b1bbcb9c826a524cfd15a))

### [0.2.20](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.2.19...v0.2.20) (2021-04-07)


### Bug Fixes

* **warnings:** remove unused FileNotFoundException name and set PlatformTarget to x64 ([b580730](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/b5807300b018a618fa658b881e1f19470bcc80bd))

## [0.2.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.1.2...v0.2.0) (2021-02-01)


### ⚠ BREAKING CHANGES

* renamed project to ItemBoxTracker

### Bug Fixes

* renamed project to ItemBoxTracker ([62278af](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/62278afbfd237ee597ca0dd338de03e93ca49c51))

## [0.1.0](https://github.com/Stuff-Mods/MHWItemBoxTracker/compare/v0.0.16...v0.1.0) (2021-02-01)


### ⚠ BREAKING CHANGES

* Not compatible with previous versions of HunterPie

* fix!(deps): update plugin to be compatible with HunterPie 1.0.5.x ([bd05c07](https://github.com/Stuff-Mods/MHWItemBoxTracker/commit/bd05c0765a919bba8437a0300732feb33e9e2635))

### [0.0.7](https://github.com/SupaStuff/MHWItemBoxTracker/compare/v0.0.6...v0.0.7) (2021-01-02)


### Bug Fixes

* remove theme log ([2561b7b](https://github.com/SupaStuff/MHWItemBoxTracker/commit/2561b7be0e7c2a4a8e1ace6b554a1a9becf8bf58))
* remove unnecessary logging ([75583a1](https://github.com/SupaStuff/MHWItemBoxTracker/commit/75583a1cbdd1b620d471b424f0c7c35d8a8ba174))

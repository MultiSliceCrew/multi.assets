# multi.assets

The `assets` folder of [MultiSlice](https://github.com/MultiSliceCrew/MultiSlice): textures, music, sounds, fonts and game data. It is a fork of [FunkinCrew/funkin.assets](https://github.com/FunkinCrew/funkin.assets).

This repository has its own license, different from the one of the code. See [LICENSE.md](LICENSE.md).

## Folders

| Folder | What goes there |
| --- | --- |
| `gameplay` | Everything a song needs: characters, stages, songs, note styles, note kinds, dialogue |
| `gameplay/<kind>/<id>` | One folder for each thing, with its data, pictures, sounds and scripts together |
| `ui` | Menus and screens, one folder for each |
| `ui/<screen>` | The pictures, sounds and data that only that screen uses |
| `ui/icons`, `ui/fonts`, `ui/controllers`, `ui/shaders` | What more than one screen uses |
| `ui/editors/<editor>` | The editors |
| `languages` | The translations, one file for each language |
| `compat/<engine>` | Files that mods of other engines expect the engine to have. They keep their original names |
| `exclude` | Read while the game is compiled and left out of the build |

## Rules

- Names are in lower case, with words joined with `-`: `note-splashes.png`. The folder of a character, stage, song or note style has the name of its id.
- A picture and its `.xml` or `.json` have the same name and stay in the same folder.
- A file goes in the folder of what uses it. It moves to a shared folder when something else needs it too.
- Every file is used by the game.

`python tools/check_assets.py assets` in the MultiSlice repository checks the names, the JSON and XML files, that every frame is inside its picture, damaged pictures and sounds, and repeated files.

## Moving a file

Mods use these paths. After moving a file, add the old path to `funkin.assets.paths.MovedAssets` and both the scripts that ask for it and the mods that replace it keep working.

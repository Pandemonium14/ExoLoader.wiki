From version 1.7.1 ExoLoader supports turning off content mods from the game settings (previously the only way to remove a mod was to delete the folder), as well as optinally inserting information/credits related to the content mod into game's intro and to the credits screen.

This is optional and mods will work without this configuration!

To do this, you need to create a `data.json` file in your custom folder (`/CustomContent/ModName/data.json`) with next fields:
- `name` display name of your mod, does not have to be the same as the ModName folder
- `description` currently displayed in the tooltip in the settings menu where one can turn the mod on/off
- `version` displayed in different places, mostly for end user to know which version they have
- `introCredits` optional field with an array of strings/lines that would be added to this mod's info button in the game intro
- `gameCredits` optional field with an array of strings/lines, check out `Exocolonist - credits.tsv` to see more about how lines can be formatted.

Example json:
```json
{
    "name": "Demo",
    "description": "Demo mod for ExoLoader to showcase different features.",
    "version": "1",
    "introCredits": [
        "This is how to add extra information and/or credits to the game's intro",
        "Supports _exoscript_ things here!"
    ],
    "gameCredits": [
        "Nickname|Role\n@discord or twitter or whatnot handle\nCan have new lines and urls\n<link=\"https://github.com/Pandemonium14/ExoLoader/\">ExoLoader</link>"
    ]
}
```
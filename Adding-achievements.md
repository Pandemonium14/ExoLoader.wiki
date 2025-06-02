Like with other content, achievements are added by creating a folder in your own content folder named `Achievements`.

For each achievement you would need to add a `.json` file with configuration and `.png` file with the same name for the achievement art.

# Creating the data file
## Mandatory Entries
* An `ID` entry. This will be used to identify your achievement internally. There are some special features for some achievement name prefixes, more about it later. **Note:** Make sure your ID is unique and doesn't conflict with existing achievements. To ensure that your achievement IDs are unique, consider using a prefix or postfix related to your mod, unless you are using special ID described down below.
* A `Name` entry. This is the display name of your achievement that players will see.
* A `Description` entry, displayed when player clicks on the achievement in the Gallery.

## Optional Entries
* `Hidden` entry that is either `TRUE` or `FALSE`, defaults to `FALSE`. Hidden achievement names and descriptions are not displayed in the Gallery until player unlocks the achievement.
* `LoveAll` entry with character ids (can be both custom characters and base game characters), this achievement would be granted automatically once player unlocks `[characterID]3` cards for all of the characters. 3rd cards are unlocked from 100 reputation events, so this is the same logic as with achievement for unlocking all base game friends on the main menu. Useful if you add multiple characters and want to add a custom achievement when all of them were maxed out at some point. Exclusive with `RequiredCheevos` and special achievement IDs.
* `RequiredCheevos` entry with achievement ids (can be both custom achievement and base game achievements). This achievement would be granted automatically once player unlocks all of the achievements from the list. Useful if you want to reward a player with a custom achievement for "completing" all of your custom content. Exclusive with `LoveAll` and special achievement IDs.

# Granting achievements
## Automatic achievements
Just like with `LoveAll` and `RequiredCheevos` optional fields, there is also a way to automatically grant player an achievement for the next activities based on a special way the achievement `ID` is composed:
* `chara_[characterID]` would be automatically granted when player gets 3rd card from a reputation with the character
* `ending_[endingID]` would be automatically granted when player unlocks the ending

## Story-call achievements
If your custom achievement is awarded for a specific story part or action, you can grant it via Exoscript as normal:
```exoscript
~call cheevo(achievementID)
```

# Examples
### Basic achievement
```json
{
    "ID": "met_template",
    "Name": "Met Template",
    "Description": "You have encountered Template"
}
```

### Character max reputation (3rd card)
```json
{
    "ID": "chara_template",
    "Name": "Template",
    "Description": "You have become best friends with Template"
}
```

### Ending unlocked
```json
{
    "ID": "ending_templateEnding",
    "Name": "Template Ending",
    "Description": "You got the Template ending",
    "Hidden": "TRUE"
}
```

### Multi-character max reputation (3rd card)
Note: we are using both custom character and base game character here for the showcase.
```json
{
    "ID": "love_template_dys",
    "Name": "Template & Dys",
    "Description": "You are best friends with Template and Dys",
    "Hidden": "TRUE",
    "LoveAll": [
        "dys",
        "template"
    ]
}
```

### Multiple achievements done
Note: we are using base game achievement `love_all` here for the showcase.
```json
{
    "ID": "has_template_all",
    "Name": "Template All",
    "Description": "You have completed all the template achievements",
    "RequiredCheevos": [
        "met_template",
        "chara_template",
        "ending_templateEnding",
        "love_dys_template",
        "love_all"
    ]
}
```
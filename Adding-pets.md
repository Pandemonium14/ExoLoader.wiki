Instructions on how to add custom pet cards.

Like other content, pets are added by creating a folder in the `Exocolonist/CustomContent` folder. Create a folder named `Pets` inside your content folder. The folder structure should be: `Exocolonist/CustomContent/YourFolderName/Pets`. Each pet should have its own .json file and corresponding .png image file in this folder for the card itself and _sprite.png file for the pet sprite that appears in the overworld.

# Creating the data file #

## Mandatory Entries

* An `ID` entry. This will be used to identify your pet and it's card internally. It cannot contain special characters and should be unique.
* A `Name` entry. This is the display name of your pet's card.
* A `Level` entry (number as string). Value from 1 to 4, might not have any gameplay effect, but is used for sorting on Gallery -> Cards window and in Shop menus. Higher levels are generally more powerful cards.

## Ability Entries

Same as with cards, pet cards can have up to three abilities defined as `Ability1`, `Ability2`, and `Ability3`. Each ability entry contains:
* `ID` - The ability identifier (see abilities reference)
* `Value` - The numerical value for the ability (as a string)
* `Suit` - The suit the ability applies to (if applicable)

## Optional Entries

* `Animation` entry unique for pets that defines how the sprite is animated. Possible values are: `still`, `bobbing`, `waving`, `breathing`, `fastBreathing`, `slowBreathing`, `waterBobbing`.
* `UpgradeFrom` entry. The ID of the card this upgrades from (for card progression chains, like cards you get from relationship progression with friend characters or cards you can upgrade in the garrison).
* A `HowGet` entry. Determines how the pet card can be obtained:
  - `none` - default value for most cards in the game
  - `shopDefault` - Available in Supply Depot
  - `shopClothes` - Available in Supply Depot with the first perk from "Creativity" skill
  - `shopWeapons` - Available in Supply Depot with the first perk from "Combat" skill
  - `shopGadgets` - Available in Supply Depot with the second perk from "Engineering" skill
* A `Kudos` entry (number as string). The cost in Kudos if the pet card can be purchased.
* An `ArtistName` entry. Credit for the card's artwork.
* An `ArtistSocialAt` entry. Social media handle for the artist.
* An `ArtistLink` entry. Link to the artist's social media or other page.

# Example Pet

Here's an example of a custom pet:

```json
{
  "ID": "templateling",
  "Name": "Templateling",
  "Level": "1",
  "HowGet": "none",
  "ArtistName": "Poayo_",
  "Ability1": {
    "ID": "",
    "Value": "",
    "Suit": ""
  },
  "Ability2": {
    "ID": "",
    "Value": "",
    "Suit": ""
  },
  "Ability3": {
    "ID": "",
    "Value": "",
    "Suit": ""
  },
  "Animation": "waving"
}
```

# Adding Pet Images

Each pet requires two corresponding .png image files - one with the same name as the .json file and another one with _sprite postfix. For example, if your pet data file is named `templateling.json`, you need an image file named `templateling.png` in the same folder that would be used for card art, and `templateling_sprite.png` that would be used for pet art.

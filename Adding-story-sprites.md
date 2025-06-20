This page is about adding custom story sprites for existing characters or for anything else that should be accesible via `~set right=newsprite` and similar methods.

For adding story sprites to the new custom characters, visit [Adding a character](../wiki/Adding-a-character) page.

As with any other custom content - add a folder `StorySprites` to your `YourFolder` folder in `CustomContent` (`Exocolonist/CustomContent/YourFolder/StorySprites`) and place your custom story sprites in `.png` format in that folder.

If it's an existing character that ages with Player Character (any of the friend characters or smaller kids), the format of the file name should be `[characterID][art stage]_[expression].png`. For example, `dys3_test` will add a `test` expression to the late-teen version of Dys.

If it's an adult character or any other custom sprite, the name can be anything you want. For example, `mom_extraangry` or `cutebot`.

If the sprite appears too small or too big on the screen, you can adjust it's size by adding the desired size to the name like this `[sprite_name]_[size].png`. For example `dys3_test_17.png` or `cutebot_10.png`. The default size is `16` so you want to use lower numbers to make it smaller or bigger numbers to make it bigger. The size number does not affect how you call it during the story, so you'll still use `~set left=dys_test` or `~set right=cutebot`.
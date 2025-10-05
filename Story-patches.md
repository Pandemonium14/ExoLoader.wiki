# Getting started #

As with everything else, you start by creating folder in your own content folder. It should be called `StoryPatches`.

Then, any text file in this folder will be parsed as a patch file. Each file can contain any number of patches.

# General syntax #

A patch has a header, and a body.

The header declares the type of patch it is, the event it's looking to patch, and indications on where the patch should be injected. The header looks like this : `@patchType|eventId|[location arguments]`

The body should be located just under the header, is opened by a line containing only a `{`, and closed by a line containing only a `}`. It contains the lines that will be written into the story file when patching.

If your location key includes any `|` symbols in it, make sure to escape them by adding `\` symbol before. For example, if line is like `[else if mem_work_lookoutDuty >= 5 || mem_work_guardDuty >= 5]` then it'll be `[else if mem_work_lookoutDuty >= 5 \|\| mem_work_guardDuty >= 5]`.

# Insert patches #
Insert patches insert lines just before the specified line. It doesn't modify any existing line.

The header of an insert patch should look like this :
`@insert|[eventID]|[location key]|[location index]`

EventID is the ID of the event you want to patch.
The Location key is how the target line starts (you can put the whole line in, if you want, but in the case of lines with lots of text, just the first sentence should be enough). (Reminder, the patch will insert what's in the body just **before** this line)
The location index is there in case you can't make the key specific enough. For example, if you want to insert just before a `>continue`, but there's multiple of them in the event. This number is the number of instances of the key the patcher should let pass before actually inserting the patch. 0 will patch at the first it finds, 1 will patch at the second, etc.

Example:
```
@insert|nomiIntro|>continue|1
{

-

"Hello, I was patched to make me say this."

They seem happy about this.

}
```
This inserts the lines in the body (between the two curly brackets) just before the second (because of the 1) instance of `>continue` in the event called nomiIntro. (Don't look at what it would even do, I wrote this without even looking at the event)

# Replace patches #
Replace patches completely replace the specified lines with the lines from the body.

A replace patch's header should be like this :
`@replace|[eventID]|[starting location key]|[end location key]|[start location index]|[end location index]`

EventID is, predictably, the ID of the event you want to patch.

The starting location key is how the first line you want to replace starts. The start location index is similar to the insert patch location index.

The end location key is how the last line you want to replace starts. The end location index is how many lines that start with the end key the patcher should let pass after the start location before actually stopping.

If you want to replace one single line, leave the end location key empty.

Example:
```
@replace|nomiIntro|~set left = nomi_sad||0|0
{
~set left = nomi_happy
}
```
This replaces the first time that Nomi is set to sad in their intro event with setting them to happy. Notice the double | that leaves the end key empty: this replaces a single line



```
@replace|nomiIntro|~set left = nomi_sad|>continue|0|0
{
You know, what you said there would have made me sad. But someone patched that out somehow. Lucky you! Imagine making me sad.

>continue
}
```
This replaces all the lines between the first time Nomi is set to sad and the first line after that has `>continue`.
Here the `>continue` is put back by the patch, it's just used as a marker to know when to end it.

# Ignore patches #
This type of patches exists for cases when two or more mods are applying `@replace` patches to the same place in the story. In the usual scenario that means that only one of the patches would be applied and all the other ones will fail and produce an error.

As a mod-compatibility work around, one of the mods can add an `@ignore` patch and take responsibility to merge the two modded patches together with a condition based on existance of another mod - this can be done via simple `mem_met_otherModCharaId` check or utilizing any of the [Mod-compatibility Helpers](https://github.com/Pandemonium14/ExoLoader/wiki/Exoscript-additions#mod-compatibility-helpers).

Syntax: `@ignore|ModID|EventID|Key|Key2|KeyIndex|KeyIndex2` -  where ModID is custom content folder name of the mod that has a patch you want to be ignored

NOTE: Please do not add `@ignore` patches to your mod simply because you disagree with something that other mod does - if someone chose to install a mod it's for them to decide :) Only use this type of patches to provide mod-compatibility. If you are unsure how to create mod-compatible exoscript, feel free to reach out to people in ECC Discord for help.

Example of a mod-compatibility where conflict is with Gestalt mod
```
@ignore|Spellbound|allNomiStory|The comments are filled with Vace and his cronies, just absolutely roasting the living heck out of Nomi.||0|0

@replace|allNomiStory|The comments are filled with Vace and his cronies, just absolutely roasting the living heck out of Nomi.||0|0
{
        [if mem_met_spellgest]
            The comments are mostly dominated by Vace and Gest, just absolutely roasting the living heck out of Nomi.
        [else]
            The comments are filled with Vace and his cronies, just absolutely roasting the living heck out of Nomi.
        [end]

        [if mem_mymod_something_happened]
            Sure, it was a pretty bad story, but they really go _all in_ on it. That's not a way to treat someone!
        [else]
            Sure, it was a pretty bad story, but they really go _all in_ on it. You feel your stomach drop in second-hand embarrassment for Nomi.
        [end]
}
```

# Debugging tidbits #
It can be annoying to debug stories that get patched, since you're not immediately seeing the end result. Here are a few tips:

The patch process creates whole new story files with the patches applied. To look at what your patch did, launch the game once, then look in `CustomContent/common/PatchedStories`. You'll find all of the generated files there, and you'll be able to find the result of your patch.

Normally, editing either a story file or a patch file regenerates the patched story files. IF that doesn't happen for some reason, deleting `_patched_chara_anemone.exo` will force the generation of all the patched story files from scratch.
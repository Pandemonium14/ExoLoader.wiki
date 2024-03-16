# Getting started #

As with everything else, you start by creating folder in your own content folder. It should be called `StoryPatches`.

Then, any text file in this folder will be parsed as a patch file. Each file can contain any number of patches.

# General syntax #

A patch has a header, and a body.

The header declares the type of patch it is, the event it's looking to patch, and indications on where the patch should be injected. The header looks like this : `@patchType(eventId|[location arguments)`

The body should be located just under the header, is opened by a line containing only a `{`, and closed by a line containing only a `}`. It contains the lines that will be written into the story file when patching.

# Insert patches #
Insert patches insert lines just before the specified line. It doesn't modify any existing line.

The header of an insert patch should look like this :
`@insert([eventID]|[location key]|[location index])`

EventID is the ID of the event you want to patch.
The Location key is how the target line starts (you can put the whole line in, if you want, but in the case of lines with lots of text, just the first sentence should be enough). (Reminder, the patch will insert what's in the body just **before** this line)
The location index is there in case you can't make the key specific enough. For example, if you want to insert just before a `>continue`, but there's multiple of them in the event. This number is the number of instances of the key the patcher should let pass before actually inserting the patch. 0 will patch at the first it finds, 1 will patch at the second, etc.

Example:
```
@insert(nomiIntro|>continue|1)
{

-

"Hello, I was patched to make me say this."

They seem happy about this.

}
```
This inserts the lines in the body (between the two curly brackets) just before the second (because of the 1) instance of `>continue` in the event called nomiIntro.
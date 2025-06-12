Currently there is only one custom script extension - adding a special visual indicators that are like Tammy's confidence or helping Rex build a bar.

In Exoscript those are your regular memory flags that can be increased or decreased, but they come with an added icon in the results part of the story bubble and can also add a icon+tooltip for the choice buttons when used as `~ifd` condition.

To add this type of memory, create a folder named "ScriptExtensions" in your custom content folder. Then add a json file like this:

```json
{
    "ID": "warnedTemplate",
    "Name": "Warned Template",
    "Type": "MemChange"
}
```


Now each type you increase or decrease `mem_warnedTemplate` during story, you'll get the `?` icon with a tooltip saying `+1 Warned Template` or `-1 Warned Template`, for example.


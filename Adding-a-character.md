# Getting started # 

**THIS PART ISN'T CURRENT INFORMATION**

Like any content, characters are added by first adding a folder in the `Exocolonist/CustomContent` folder. It can be named anything and will also contain any other content that will come with your character, like the sprites or the story file. 

Let's pretend we're making a character named Template. To get started, I create a folder called Template in the CustomContent folder. I create a folder named `Characters` inside that folder. The folder structure is like this: `Exocolonist/CustomContent/Template/Characters`. The next step is to add a data file in it.

# Creating the data file #

This is the most important step. The data file contains all the information the game needs to know in order to add the character to the list. It contains :
* Your character's id (`ID` entry). This will be used in the backend and in the story files to refer to your character. It cannot contain special characters. **Note:** if an id starts with another character's id (for example, calimero and cal), it will cause problems. Be careful to not start your id with a vanilla character's id, and avoid making it to short (`template` is a better choice than `temp` because `temp` would make reasonable ids like `temporal` not work if loaded at the same time)
* Your character's name (`NAME` entry). This is your character's complete name, e.g. Marzipan, Nomination, Recalcitrance.
* Your character's nickname (`NICKNAME` entry). This is by what your character's is usually refered by, e.g. Marz, Nomi-Nomi, Cal.
* Your character's gender (`GENDER` entry). M for male, F for female, X for non-binary.

# Adding Sprites #

# Adding stories #
# Welcome to the picklebreak Wiki
## This section concern the gui part

### _How to use the picklebreak gui ?_
### Initialization
First of all, the gui is coded in OOP, the main class name is Application.
In the `__init__` part, the function call `turbo_init_frame()` which will create the three main frames and fill and will initialize the text zones (where the user will enter his code) and output sections.

In order to initialize the gui at the right format for your level, use the functions:
1.  `turbo_init_level(list_hint_list, list_notepad_list)` : This function will run the level initializations 
1.  `turbo_update_level(list_hint_list, list_notepad_list)` : This function will updates the level panels

**Args format :**
1. `list_hint_list` : list of tuples : objects to display for the level. Each tuple has this shape : (type, object) where type = "txt" or "img" and object = image address or image object (from PIL) or text (string) to display
1. `list_notepad_list` : list of strings, use "" for a mutable text zone and "text_to_print" to display the string in a immutable text zone


***
### What are the Execute and Reset buttons for ?
1. Execute : This button will fetch all the code printed on the screen (what the user entered and the level code printed)
1. Reset : This button will refresh the key to find
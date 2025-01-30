# Documentation
***
Here is the instruction on how to use our system.

### Commands

**ver** - Used here as the name of your project version.

**file** - Used here as the name of your file.

**Initialization**
```
vcsk init
```

**Create a branch, that is, create a folder with the name of the version of your project**
```
vcsk branch ver
```

**Adding a file to the main folder**
```
vcsk add file
```

**Adding a file to a specific folder of your project version**
```
vcsk add-dir ver file
```

**Replacing the file with a file from the main folder**
```
vcsk replace file
```

**Replace a file with a file from a specific project version folder**
```
vcsk replace-dir ver file
```

**Deleting a file from the main folder**
```
vcsk del file
```

**Deleting a file from a specific project folder**
```
vcsk del-dir ver file
```

**Make a note**
```
vcsk notes "Hey, hi! Who the hell are you?\n"
```

**Clear all notes**
```
vcsk notes-clear
```

**Delete a specific project version folder**
```
vcsk del-ver ver
```

**Clears the history of actions**
```
vcsk history-clear
```
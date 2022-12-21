# VScode tips

### Enable Portable mode[#](https://code.visualstudio.com/docs/editor/portable#_enable-portable-mode)

create _data_ folder under exe folder

#### Windows, Linux[#](https://code.visualstudio.com/docs/editor/portable#_windows-linux)

After unzipping the VS Code download, create a `data` folder within VS Code's folder

### keyboard short cut

ctrl + p : find file in project
ctrl + shift + p: find a command to run
F2: rename variable, functions etc.
ctrl + k: transfer to low cases (self defined)

### identify multi project

- Peacock: change color of the UI to identify different projects
- change setting: windows title. for example:  

    >Note ${dirty}${rootName}${separator}${activeEditorShort}${separator}${appName}

### display

bigger intend of file tree: search _tree_ in setting
_compact Folders_: disable

### markdownlint

File -> Preferences -> Settings or use CTRL + ,
edit User Settings :

```json
"markdownlint.config": {
    "default": true,
    "MD007": { "indent": 4 }
}
```

### Git path

set in setting:  "D:/tools/gitportable/bin/git.exe"
The path need to be unix style, and point to the git.exe file

### Mingw C

### snippet

Markdown snippet need to be actived mannually

add global snippes:

```
 "cur time": {
        "prefix": "/tt",
        "body": [
            "$CURRENT_HOUR:$CURRENT_MINUTE"
        ],
        "description": "current time"
    }
    "dd": {
        "prefix": "/dd",
        "body": [
            "$CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE"
        ],
        "description": "current date"
    }
    "dj": {
        "prefix": "/dj",
        "body": [
            "### $CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE  $CURRENT_DAY_NAME_SHORT",
            "",
            "- work",
            "  - [ ] ",
            "- personal",
            "  - [ ] ",
            "- health",
            "- successs"
        ],
        "description": "daily j"
    }
```

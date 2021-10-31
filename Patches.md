# Intro
First of all, what is a patch? A patch is file that allows complex and specific changes to be made. You can replace, create, modify, and remove files.

# Setup
## Config
You need to create a json file in the patches directory (Normally in "[RPP_DIR]/patches/"). After creating it you need to reference it in the config file. Each config can have as many patches as you want. This is what the config file should look like:
```json
{
  "configs": {
    "config name": {
      "patches": [
        "patch_file"
      ]
    }
  }
}
```
This will run patches/patch_file.json.

## Patch File
Every patch file contains the following.
```json
{
  "type": "",
  "patch": {}
}
```

# Types
The type changes how you interact with the pack. The type currently available are:
| Type       | Description                                                 |
|------------|-------------------------------------------------------------|
| replace    | Takes files from a directory and applies them onto the pack |
| Remove     | Removes files and blocks.                                   |
| multi      | Allows multiple patches to be contained in one file.        |
| json_mixin | Edits json files in many ways.                              |

## Replace
## Remove
## Multi
## JSON Mixin
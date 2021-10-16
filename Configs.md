## Intro

A config file is a file contains one or more configs. A config stores the settings necessary to automate the pack of a resource pack. This can be use to make multiple version. Classic 3D uses this to make all 5 different Minecraft versions. You should make a new config file for every resource pack.

## Setup

To create a config file, create a folder called configs in the program root. Now create a file called: `[pack name].json`. Next copy and paste this into the file:
```json
{
	"directory": "#packdir/Classic 3D",
	"name_scheme": "#name v#version - #mcversion",
	"configs": {
		"config name": {
			"mc_version": "mc version",
			"textures": {
				"delete": false,
				"ignore": []
			},
			"regenerate_meta": false,
			"patches": []
		}
	}
}
```
Look at the next section for how to fill out this

## Usage

| Key               | Parent   | Value           | Required | Description                                              |
|-------------------|----------|-----------------|----------|----------------------------------------------------------|
| `directory`       | root     | string          | True     | The pack directory.                                      |
| `name_scheme`     | root     | string          | True     | What the final file is named.                            |
| `configs`         | root     |                 | True     | A collection of configs.                                 |
| `mc_version`      | config   | string          | True     | The Minecraft version as a string (e.g. 1.17.1).         |
| `textures`        | config   | delete          | False    | Info About what it should do with textures.              |
| `delete`          | textures | bool            | False    | Whether the textures should be deleted.                  |
| `ignore`          | textures | list of strings | True     | What folders should not be deleted.                      |
| `regenerate_meta` | config   | bool            | False    | Whether the pack format be changed based on the version. |
| `patches`         | config   | list of strings | False    | All patches that should be applied to the pack.          |

### Shortcuts

Shortcuts are a way to gt rid of redundant info. Shortcuts should always have a `#` before it.

| Shortcut  | Description                                |
|-----------|--------------------------------------------|
| packdir   | The location of your resource pack folder. |
| name      | The name of the resource pack.             |
| version   | The provided resource pack version.        |
| mcversion | The provided Minecraft version.            |

## Examples
### Classic 3D
```json
{
  "directory": "#packdir/Classic 3D",
  "name_scheme": "\u00A76\u00A7l#name v#version - #mcversion",
  "configs": {
    "1.17": {
      "mc_version": "1.17",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true
    },
    "1.16": {
      "mc_version": "1.16",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores"
      ]
    },
    "1.15": {
      "mc_version": "1.15",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls"
      ]
    },
    "1.14": {
      "mc_version": "1.14",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls"
      ]
    },
    "1.13": {
      "mc_version": "1.13",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_patch_1-13_textures"
      ]
    }
  }
}
```
Classic 3D - Lite
```json
{
  "directory": "#packdir/Classic 3D",
  "name_scheme": "\u00A76\u00A7l#name - Lite v#version - #mcversion",
  "configs": {
    "1.17": {
      "mc_version": "1.17",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_lite_patch"
      ]
    },
    "1.16": {
      "mc_version": "1.16",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_lite_patch"
      ]
    },
    "1.15": {
      "mc_version": "1.15",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_lite_patch"
      ]
    },
    "1.14": {
      "mc_version": "1.14",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_lite_patch"
      ]
    },
    "1.13": {
      "mc_version": "1.13",
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_patch_1-13_textures",
        "classic_3d_lite_patch"
      ]
    }
  }
}
```
### Classic 3D - Mod Support
```json
{
  "directory": "#packdir/Classic 3D - Mod Support",
  "name_scheme": "\u00A76\u00A7l#name v#version - #mcversion",
  "dev": {
    "dependencies": [
      "classic_3d"
    ]
  },
  "configs": {
    "1.16": {
      "mc_version": "1.16",
      "textures": {
        "delete": true,
        "ignore": [
          "classic_3d"
        ]
      },
      "regenerate_meta": true
    }
  }
}
```
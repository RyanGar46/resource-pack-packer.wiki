## Intro

A config file is a file contains one or more configs. A config stores the settings necessary to automate the pack of a resource pack. This can be use to make multiple version. Classic 3D uses this to make all 5 different Minecraft versions. You should make a new config file for every resource pack.

## Setup

To create a config file, create a folder called configs in your resource pack repository. Now create a file in the config folder called: `[pack name].json`. Next copy and paste this into the file:
```json
{
  "directory": "#workdir/resourcepack-repository",
  "name_scheme": "\u00A76\u00A7l#name v#version - #mcversion",
  "configs": {
    "config name (normally version number)": {
      "mc_versions": [
        "1.16",
        "1.16.1",
        "1.16.2",
        "1.16.3",
        "1.16.4",
        "1.16.5"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "keep this folder"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": []
    }
  }
}
```
Look at the next section for how to fill out this

## Usage

| Key               | Parent   | Value           | Required | Description                                                   |
|-------------------|----------|-----------------|----------|---------------------------------------------------------------|
| `directory`       | root     | string          | True     | The pack directory.                                           |
| `name_scheme`     | root     | string          | True     | What the final file is named.                                 |
| `curseforge`      | root     | object          | False    | About your resource pack's Curseforge page (if you have one). |
| `configs`         | root     |                 | True     | A collection of configs.                                      |
| `mc_version`      | config   | string          | True     | A list of Minecraft versions (e.g. 1.17.1)                    |
| `textures`        | config   | object          | False    | Info About what it should do with textures.                   |
| `delete`          | textures | bool            | False    | Whether the textures should be deleted.                       |
| `ignore`          | textures | list of strings | True     | What texture folders should not be deleted.                   |
| `regenerate_meta` | config   | bool            | False    | Whether the pack format be changed based on the version.      |
| `patches`         | config   | list of strings | False    | All patches that should be applied to the pack.               |

### Shortcuts

Shortcuts are a way to gt rid of redundant info. Shortcuts should always have a `#` before it.

| Shortcut  | Description                                |
|-----------|--------------------------------------------|
| workdir   | The selected repository                    |
| packdir   | The location of your resource pack folder. |
| name      | The name of the resource pack.             |
| version   | The provided resource pack version.        |
| mcversion | The provided Minecraft version.            |

## Examples
### Classic 3D
[Classic 3D](https://github.com/RyanGar46/Classic-3D) uses almost every feature of RPP, so it can be a good source.
```json
{
  "directory": "#workdir/Classic 3D",
  "name_scheme": "\u00A76\u00A7l#name v#version - #mcversion",
  "curseforge": {
    "id": "336686",
    "changelog_type": "markdown-html"
  },
  "configs": {
    "1.18": {
      "mc_versions": [
        "1.18"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true
    },
    "1.17": {
      "mc_versions": [
        "1.17",
        "1.17.1"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true
    },
    "1.16": {
      "mc_versions": [
        "1.16",
        "1.16.1",
        "1.16.2",
        "1.16.3",
        "1.16.4",
        "1.16.5"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": [
        "classic_3d_patch_1-16_ores"
      ]
    },
    "1.15": {
      "mc_versions": [
        "1.15",
        "1.15.1",
        "1.15.2"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls"
      ]
    },
    "1.14": {
      "mc_versions": [
        "1.14",
        "1.14.1",
        "1.14.2",
        "1.14.3",
        "1.14.4"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_patch_1-14"
      ]
    },
    "1.13": {
      "mc_versions": [
        "1.13",
        "1.13.1",
        "1.13.2"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_patch_1-14",
        "classic_3d_patch_1-13_textures"
      ]
    },
    "1.12": {
      "mc_versions": [
        "1.12",
        "1.12.1",
        "1.12.2"
      ],
      "textures": {
        "delete": true,
        "ignore": [
          "3d",
          "gui"
        ]
      },
      "regenerate_meta": true,
      "minify_json": true,
      "patches": [
        "classic_3d_patch_1-16_ores",
        "classic_3d_patch_1-15_walls",
        "classic_3d_patch_1-14",
        "classic_3d_patch_1-13_textures",
        "classic_3d_patch_1-12"
      ]
    }
  }
}
```
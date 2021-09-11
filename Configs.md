## Intro

A config file is a file contains one or more configs. A config stores the settings necessary to automate the pack of a resource pack. This can be use to make multiple version. Classic 3D uses this to make all 5 different Minecraft versions. You should make a new config file for every resource pack.

## Setup

To create a config file, create a folder called configs in the program root. Now create a file called: "[pack name].json". Next copy and paste this into the file:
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

| Key               | Parent   | Value           | Description |
|-------------------|----------|-----------------|-------------|
| `directory`       | root     | string          |             |
| `name_scheme`     | root     | string          |             |
| `configs`         | root     |                 |             |
| `mc_version`      | config   | string          |             |
| `textures`        | config   | delete          |             |
| `delete`          | textures | bool            |             |
| `ignore`          | textures | list of strings |             |
| `regenerate_meta` | config   | bool            |             |
| `patches`         | config   | list of strings |             |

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
				"Classic 3D - 1.16 ores patch"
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
				"Classic 3D - 1.15 wall patch",
				"Classic 3D - 1.16 ores patch"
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
				"Classic 3D - 1.15 wall patch",
				"Classic 3D - 1.16 ores patch"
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
				"Classic 3D - 1.13 texture patch",
				"Classic 3D - 1.15 wall patch",
				"Classic 3D - 1.16 ores patch"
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
	"configs": {
    		"1.16": {
    		"mc_version": "1.16",
    		"textures": {
    			"delete": true,
    			"ignore": [
    				"classic 3d"
    			]
    		},
    		"regenerate_meta": true
    	}
    }
}
```
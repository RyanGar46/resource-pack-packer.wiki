# Intro
First of all, what is a patch? A patch is file that allows complex and specific changes to be made. You can replace, create, modify, and remove files.

# Setup
## Config
You need to create a json file in the patches directory (Normally in "[workdir]/patches"). After creating it you need to reference it in the config file. Each config can list as many patch files as you want. They will be executed from top to bottom. This is what the config file should look like:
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
Every patch file contains the following. You may have as many patches as you want in a patch file. They will be executed from top to bottom.
```json
{
  "patches": []
}
```

# Types
The type changes how you interact with the pack. The type currently available are:
| Type         | Description                                                 |
|--------------|-------------------------------------------------------------|
| `replace`    | Takes files from a directory and applies them onto the pack |
| `remove`     | Removes files and blocks.                                   |
| `json_mixin` | Edits json files in many ways.                              |

## Replace
Applies a folder on to the resource pack. This is one of the simplest patches, but it can only add or replace a file.

Replace patches should have the corresponding folder in the patches/replace folder.
```json
{
  "patches": [
    {
      "type": "replace",
      "patch": {
        "directory": "#workdir/patches/replace/folder"
      }
    }
  ]
}
```

## Remove
Removes files and blocks (collections of files)

Classic 3D Lite patch:
```json
{
  "patches": [
    {
      "type": "replace",
      "patch": {
        "directory": "#workdir/patches/replace/Classic 3D - lite patch replace"
      }
    },
    {
      "type": "remove",
      "patch": {
        "block_files": [
          "assets/minecraft/models/block/[block_name_plural].json",
          "assets/minecraft/models/item/[block_name_plural].json",
          "assets/minecraft/models/item/[block_name]_stairs.json",
          "assets/minecraft/models/item/[block_name]_wall.json",
          "assets/minecraft/models/item/[block_name]_slab.json",
          "assets/minecraft/models/item/[block_name]_pressure_plate.json",
          "assets/minecraft/models/item/[block_name]_fence.json",
          "assets/minecraft/models/item/[block_name]_fence_gate.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner.json",
          "assets/minecraft/models/block/[block_name]_stairs_outer.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_inner.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_outer.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_.json",
          "assets/minecraft/models/block/[block_name]_stairs_north.json",
          "assets/minecraft/models/block/[block_name]_stairs_east.json",
          "assets/minecraft/models/block/[block_name]_stairs_south.json",
          "assets/minecraft/models/block/[block_name]_stairs_west.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_north.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_east.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_south.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_west.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner_ne.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner_nw.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner_se.json",
          "assets/minecraft/models/block/[block_name]_stairs_inner_sw.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_inner_ne.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_inner_nw.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_inner_se.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_inner_sw.json",
          "assets/minecraft/models/block/[block_name]_stairs_outer_ne.json",
          "assets/minecraft/models/block/[block_name]_stairs_outer_nw.json",
          "assets/minecraft/models/block/[block_name]_stairs_outer_se.json",
          "assets/minecraft/models/block/[block_name]_stairs_outer_sw.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_outer_ne.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_outer_nw.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_outer_se.json",
          "assets/minecraft/models/block/[block_name]_stairs_top_outer_sw.json",
          "assets/minecraft/models/block/[block_name]_slab.json",
          "assets/minecraft/models/block/[block_name]_slab_top.json",
          "assets/minecraft/models/block/[block_name]_wall_post.json",
          "assets/minecraft/models/block/[block_name]_wall_side.json",
          "assets/minecraft/models/block/[block_name]_wall_side_tall.json",
          "assets/minecraft/models/block/[block_name]_wall_inventory.json",
          "assets/minecraft/models/block/[block_name]_pressure_plate.json",
          "assets/minecraft/models/block/[block_name]_button.json",
          "assets/minecraft/models/block/[block_name]_button_pressed.json",
          "assets/minecraft/models/block/[block_name]_button_inventory.json",
          "assets/minecraft/models/block/[block_name]_fence_post.json",
          "assets/minecraft/models/block/[block_name]_fence_side.json",
          "assets/minecraft/models/block/[block_name]_fence_gate.json",
          "assets/minecraft/models/block/[block_name]_fence_gate_open.json",
          "assets/minecraft/models/block/[block_name]_fence_gate_wall.json",
          "assets/minecraft/models/block/[block_name]_fence_gate_wall_open.json",
          "assets/minecraft/blockstates/[block_name_plural].json",
          "assets/minecraft/blockstates/[block_name]_stairs.json",
          "assets/minecraft/blockstates/[block_name]_wall.json",
          "assets/minecraft/blockstates/[block_name]_fence.json",
          "assets/minecraft/blockstates/[block_name]_fence_gate.json",
          "assets/minecraft/blockstates/[block_name]_slab.json",
          "assets/minecraft/blockstates/[block_name]_pressure_plate.json",
          "assets/minecraft/blockstates/[block_name]_button.json"
        ],
        "blocks": [
          { "block": "acacia" },
          { "block": "acacia_planks", "plural": true },
          { "block": "basalt" },
          { "block": "birch" },
          { "block": "birch_planks", "plural": true },
          { "block": "blackstone" },
          { "block": "bricks", "plural": true },
          { "block": "chiseled_quartz_block" },
          { "block": "cobblestone" },
          { "block": "cracked_nether_bricks", "plural": true },
          { "block": "crimson" },
          { "block": "crimson_planks", "plural": true },
          { "block": "dark_oak" },
          { "block": "dark_oak_planks", "plural": true },
          { "block": "dark_prismarine" },
          { "block": "deepslate_tiles", "plural": true },
          { "block": "glowstone" },
          { "block": "grass_block" },
          { "block": "jungle" },
          { "block": "jungle_planks", "plural": true },
          { "block": "magma_block" },
          { "block": "mossy_cobblestone" },
          { "block": "nether_bricks", "plural": true },
          { "block": "oak" },
          { "block": "oak_planks", "plural": true },
          { "block": "petrified_oak" },
          { "block": "prismarine" },
          { "block": "prismarine_bricks", "plural": true },
          { "block": "purpur_pillar" },
          { "block": "red_nether_bricks", "plural": true },
          { "block": "red_sandstone" },
          { "block": "sandstone" },
          { "block": "sea_lantern" },
          { "block": "spruce" },
          { "block": "spruce_planks", "plural": true },
          { "block": "warped" },
          { "block": "warped_planks", "plural": true }
        ],
        "files": []
      }
    }
  ]
}
```
## JSON Mixin
Allows json files to be edited in complex ways.

A mixin that changes all textures from the block folder to be the blocks folder--for 1.12 compatibility:
```json
{
  "patches": [
    {
      "type": "mixin_json",
      "patch": {
        "mixins": [
          {
            "file_selector": {
              "type": "path",
              "arguments": {
                "path": "assets/minecraft/models/*"
              }
            },
            "selector": {
              "type": "path",
              "arguments": {
                "location": "textures/*"
              }
            },
            "modifiers": [
              {
                "type": "replace",
                "arguments": {
                  "select": "(^block|(?<=^minecraft:)block)(?!s)",
                  "replacement": "blocks"
                }
              }
            ]
          }
        ]
      }
    }
  ]
}
```
You can create your own portals in your world for your visitors to teleport around.

Portals teleport players to a _warp point_ (**not to another portal**). Portal refers to the physical object the player must walk through to be teleported. Warp point is the destination coordinates in your world. Because the two are decoupled, you need to create warp points first before creating portals. You also can have multiple portals pointing to the same warp point.

Every group has the default warp point: `asd_2021_group_X` (replace X with your group number) which brings you in front of your world's return portal.

# Creating warp points

Go to the place you want players to be teleported to. Face the direction you want players to face after teleportation. Type the following command:

```
/setwarp name_of_warp_point public server
```

Where `name_of_warp_point` is a unique name for this warp point. **Please namespace your warps with asd_2021_group_X** to avoid conflicts with other groups. Example names:

```
asd_2021_group_1_fountain
asd_2021_group_3_food_court
```

Example bad names

```
fountain <- whose fountain?
food court <- cannot contain spaces
```

To delete the warp afterwards, use `/delwarp name_of_warp_point`

# Building the portal frame

Build the frame of the portal. You can choose any solid material or none at all. The size does not matter, as long as it encloses a cuboid shape.

![portals-1](images/portals/portals_1.png)

# Creating the portal itself

Use your worldedit wand to select the **empty space** enclosed in the frame (if there is a frame). Use the `//expand` and `//contract` commands accordingly to resize your selection properly.

![portals-1](images/portals/portals_2.png)

Finally, use the following command:

```
/setportal name_of_portal warp name_of_warp_point fill_material
```

Where:
- `name_of_portal` is the unique **namespaced** name of your portal
- `name_of_warp_point` is the name of the destination warp you created earlier
- `fill_material` is the Minecraft name of any [non-solid block](https://minecraft.fandom.com/wiki/Solid_block#List_of_non-solid_blocks) (except air) in Minecraft. We suggest `minecraft:nether_portal_block`.


Use `/delportal name_of_portal` to delete your portals afterwards.

# Tips and Tricks

- Because portals and warps are decoupled, to create two-way portals, you need to create two sets of portals and warp points.
  - But portals can share the same warp point, so you can have many portals returning you back to the "starting point" for example
- The portal fill shape is the cuboid selection you select with worldedit. It can be any cuboid shape: it does not have to be shaped like a door. Get creative with your portals!
- If your nether portal blocks appear to be rotated 90deg, assign a tool (e.g. shovel) to the cycler tool in WorldEdit (`/tool cycler`) and right click on them.
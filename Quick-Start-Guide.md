# Foreword
Welcome to the quick guide for Beantextures! Here, we'll guide you to make a simple Beantextures setup.

You'll need some images for this guide. You can use your own, or [get the sample images](assets/example-images.zip).
# Install the Add-on

Refer to the [installation guide](/Installation).

# The Node Group Generator
## Accessing the Panels
Navigate to the **Shading** tab and open the side menu of the node editor by hitting `n` on your keyboard.

![Node editor](assets/node-editor.png)

Scroll down the menu items and you should find the Beantextures tab. Click on it. You should now see something like this:

![Beantextures panel](assets/beantextures-panel.png)

## Creating a Configuration

Hit the **plus** button besides the configuration list to add a new configuration.

![Adding a new configuration item](assets/beantextures-config-add.png)

You should now see a new configuration on the list. You can double-click the item to rename it:

![Adding a new configuration item](assets/beantextures-config-example.png)

There are a few fields that you need to fill in which we will discuss in more depth below.

### Linking Type

You need a way to *index* images in order to access them, or simply put, some property to drive which image will be outputted. The different linking types are just ways to index those images. For now, keep it on **Int (Simple)** as it is what we will use.

Explanation of all the linking types:
- **Int (Simple)**: bind one integer number per image.
- **Int (Ranged)**: bind an integer range per image.
- **Float**: bind a float range per image.
- **Enum**: use a drop-down menu to choose the image.

You will only commonly use the *simple integer linking* and the *enum linking*; the rest are usually only for advanced setups.

### Target Node Group

The target node group is **an existing node group which Beantextures will generate the node tree to**.

> [!WARNING]
> Beantextures will **erase** all nodes from the node group specified and replace them with the new tree. Make sure to **ONLY use empty node groups**.

Right now, we don't have any usable node group, so we'd have to make one.

Go to the **Node Group** panel and hit **Add**. You can optionally set a custom name for the new node group.

![Adding a new node group with the node group adder panel](assets/beantextures-nodegroup-adder.png)

After adding the node group, you can then select the proper node group on the **Target Node Group** property.

![Picking a target node group](assets/beantextures-target-node-group.png)
### Fallback Image

Image to be shown when your set index is out of the range (between the **Min** and **Max** property below) or does not correspond to any image. It is not required, but you can add it if you want. By default, the node group will have black as the fallback image.

### Output Alpha

Also output the alpha channel, for images with alpha channel. If you're using the sample images, tick this on.

### Min and Max Range
The index soft limit[^1] for the generated node group. For now, keep it as-is.


Keep in mind, the indices *may* have different name than the actual images you specify. For instance, you can index an image called `mouth_open_1.png` as 1, `mouth_open_2.png` as 2, and so on.


[^1]: Means you cannot go below the **Min** and over the **Max** by dragging your mouse. Typing the number manually, however, will still work.

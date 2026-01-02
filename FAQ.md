
<details>
<summary>How does Beantextures work?</summary>

Beantextures can help your workflow by generating native Blender node groups alongside the control for your image texture, essentially making something similar to image sequence nodes but with finer-grain control. However, not just that: ready to use rig UI builder is ready to integrate your generated textures to your rig. It works by exposing the node property directly into your animation workspace.

If you want to dive into the nitty-gritty details, you may read my development blogs:
- [beantextures-devlog-1](https://daringcuteseal.github.io/blog/beantextures-devlog-1/)
- [beantextures-devlog-2](https://daringcuteseal.github.io/blog/beantextures-devlog-2/)
- [beantextures-devlog-3](https://daringcuteseal.github.io/blog/beantextures-devlog-3/)

</details>

<details>
<summary>Does Beantextures have limitations?</summary>

Yeah, notably:
- You can't click i to insert keyframe from the menu pop-up, for some reason. This seems to be a bug from Blender; please use the insert button at the right.
- Property shows as a native material property (e.g in dope sheet) instead of a bone property.


</details>

<details>
<summary>What kind of node group does it make?</summary>

Beantextures provides image switching nodes with the mix method, i.e a bunch of mix nodes stacked together to provide control. This could be heavy and may have a limitation of number of images (in EEVEE), but so far, I have not found it to be a problem for my rigs.

Support for other methods (such as UV-based tiling) may come, but I don't really plan to use it at all—feel free to leave suggestions on that.

</details>



<details>
<summary>Are my files safe with Beantextures?</summary>

Your texture and animation data are Blender-native, so you won't lose them even if I one day disappear and/or can't code anymore (well, besides, this is a FOSS so someone _will_ fork this project. You can sleep in peace).

</details>


<details>
<summary>Can I break my Beantextures setup accidentally?</summary>

- Probably don't rename node group instances after you're done with the setup, since a lot of Beantextures connector setup components rely on that. Node labels are okay to change, though. But honestly, I'd be surprised if you rename nodes you add at all.
- Avoid re-generating nodes that you've used in a lot of places already **IF** if you use one or more links without image. This is because the connections will be nuked (known issue, see [#7](https://github.com/BeanwareHQ/beantextures/issues/7)).

</details>



<details>
<summary>Where is the pose mode popup menu?</summary>

`ctrl+g` is the default keymap, but you can change it to anything you want. The operator is called _"Display Beantextures Props"_ and you can change it from your user preferences, or through the operator finder.

</details>


<details>
<summary>Does it work with auto keying?</summary>

Yes, keyframes will be inserted automatically when auto keying is enabled—since you're animating a native Blender property.

</details>


<details>
  <summary>If I see a warning upon generating my node tree, can I proceed anyways?</summary>

You can, but I don't guarantee that you'll have a working setup. Yes, no error will be emitted during the generation process, but that's just because most of the logic is handled by Blender's shader logic (they're battle tested), not my code.

</details>

<details>
<summary>I need information about Beantextures not listed here, please!</summary>

Mail me at [daringcuteseal@gmail.com](mailto:daringcuteseal@gmail.com).
</details>


<details>
  <summary>Thanks</summary>

You're welcome

</details>

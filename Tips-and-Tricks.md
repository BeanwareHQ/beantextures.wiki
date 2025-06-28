_Feel free to contribute any tricks you know._

# Beantextures as Switch Node Generator
**Something you might not know:** if you do not specify any image for a Beantextures link, for instance:

![image](https://github.com/user-attachments/assets/950f23df-899e-4287-aad7-160941b0ca33)

(notice the empty image)

then Beantextures will simply add an empty color socket. This can be used for switching between images, for instance:

https://github.com/user-attachments/assets/cb3271eb-a515-4538-b49d-9c853e1e712d

Which is similar to [this switcher node add-on](https://superhivemarket.com/products/node-switcher), just that Beantextures only supports "hard-switching".

You can make use of this feature to combine multiple Beantextures nodes together, like so:

![image](https://github.com/user-attachments/assets/289f85cd-b40c-42fb-9767-c980065c6037)


# Leveraging Drivers!
Don't stop at sliders! You can combine Beantextures with traditional driver-based approaches too to create various kinds of rig controls, for instance:

https://github.com/user-attachments/assets/3e5ca0b6-d784-45be-9be4-bac00abe34be

# Baking Drivers (for Render Farms)
Render Farms often don't allow drivers as they can potentially be harmful. Therefore, if you use Beantextures (especially the enum linking), you may want to bake your keyframes first. You can use tools or scripts for that, such as [this add-on by Crownie](https://github.com/esteakacrownie/Blender-Convert-Drivers-to-Keyframes-Addon).

The problem with the add-on above is that it is not optimized for Beantextures specifically. Every Enum properties maps linearly with the integer it's driving, so copying each frame is overkill—copying the respective f-curve is all that's needed. I may add an extra utility for this in the future.
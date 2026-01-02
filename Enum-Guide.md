# Why and How it Works

You can't add a drop-down property to custom node groups. This means that there's no direct way to expose a node input as an drop-down item to the property controls.

Beantextures uses a separate enum property that resides under instances of node groups. This property would then drive the `Value` input of the Beantextures node it's on. The drop-down that you get in the Beantextures controls UI is actually the enum property, not the actual node input like with the int/float linking types.

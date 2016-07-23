# Blender Logic
The system used to set up game engine logic in Writing3D is a bit complex at the moment, so I thought I'd summarize its current status here. Clearly, if it's complex enough to require its own wiki page, some refactoring is called for, but this will at least lay out the current structure so we can think about how to improve on it.

Within pyw3d are two submodules: pyw3d.activators and pyw3d.blender_actions. The first is used to handle logical elements of a W3D project that trigger some change in the virtual environment (an action). The second is used to implement the actions themselves within Blender.

Note the conceptual difference between W3DActions, which define the abstract logic of the project and blender_actions, which refer to a specific logical change within the game engine environment. Thus, a MoveCave action and an Object movement might be different types of W3DAction, but they might be handled by the same bit of logic within the blender_actions module. More detailed info follows.

## Activators
The activators module is split up into timelines and triggers, both of which derive from the Activator class. Activators will create an Empty in blender and give it the "status" property, along with sensors that detect changes in the value of that property. When something wants to start the sequence of actions controlled by that activator, it merely changes the value of that property to "Start", and the actions will begin.

When an activator's status is first set to "Start", whenever its current status is "Continue", or when its status is first set to "Stop", the "activate" method on its associated Python controller will be called. blender_actions can add logic to the sections of this method associated with each status in order to actually effect changes within the game engine environment.

Thus, activators do *not* directly sense changes in the world and cause the necessary response. They merely keep track of their own status and respond if *something else* changes that status.

Note the logical distinction between a timeline activator and a W3DTimeline object. The activator is a way to create a concrete implementation of the abstract logic referred to as a W3DTimeline. 

## blender_actions
blender_actions are essentially little bits of logic that are added to the activator's Python controller. Their start_string, continue_string, and end_string attributes are appended to the corresponding sections of the activator's "activate" method.
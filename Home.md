Install:

* Clone or download repository then insert it into your Unity Project
* Download https://github.com/Seneral/Node_Editor_Framework and insert it into the unity project
* It's good to Hide In Inspector the fields on Node file given it's useless inside the canvas and takes space

Using:

* Insert a Behaviour Tree agent script into a game object
* Use NodeEditor window on Windows>Node editor to edit it
* More information on how it works can be found on https://www.gamasutra.com/blogs/ChrisSimpson/20140717/221339/Behavior_trees_for_AI_How_they_work.php
* Create tree/agent parameters selectin the tree object and add a string to the type you like
* Create more nodes inheriting Leaf Node, Decorator Node or Composite Nodes
* Use agent specific parameters looking inside agent.gameObjectParameters,floatParameters, etc ...
* Change agent parameters in scene acessing the agent monobehaviour
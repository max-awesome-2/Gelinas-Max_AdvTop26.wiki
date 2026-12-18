Custom nodes are simple to script in.

## Flow nodes

These represent individual instructions that bullets carry out at runtime.

[Screenshot of code structure for a custom flow node]

[explanation of code structure]

After you add a new Hyperchain construction function, make sure to click Danmaker -> Regenerate Node Classes at the top of the Unity editor to create the node class code for your new method, which will make it usable as a node in the editor window.

[screenshot of the Danmaker -> Regenerate Node Classes menu item]

## Logic Nodes

These are non-flow nodes that are used to calculate inputs for flow nodes. Examples include math nodes (e.g. Sin) and realtime value nodes (e.g. Game Time). 

[Screenshot of code structure for a custom logic node]

### Adding Input Ports
...

### Adding Output Ports
...

### Realtiminess and the 'realtime' Bool
...

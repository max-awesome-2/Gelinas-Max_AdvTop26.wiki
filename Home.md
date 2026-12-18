# Danmaker Hyperchain 

This is a package for creating bullet games using a combination of a visual scripting system and specialized underlying framework. 

[highlight reel]

For further details on the rationale and the underlying structure of the framework, visit [The Framework](https://github.com/max-awesome-2/Gelinas-Max_AdvTop26/wiki/The-Framework).

## What problem does Danmaker Hyperchain solve?
This package is essentially a visual scripting environment tailored specifically for bullet pattern design. The goal of this package is to make the process of designing bullet patterns as **frictionless** as possible.

## Features
### Support for Custom Nodes
See [Custom Nodes](https://github.com/max-awesome-2/Gelinas-Max_AdvTop26/wiki/Custom-Nodes).
[Add visual]

### Node Descriptions & Port Tooltips
You can manually define node descriptions & port tooltips for custom nodes that you add using the [HCNodeDescription] and [HCPortTooltip] attributes.
[Add visual]

### Variables
Entities can define int, float, bool or string variables. These variables can also be accessed by other entities within 'scope' (i.e. child entities, children of child entities, etc.).
[Add diagram & graph visuals]


### Flow Functions
Using the Define Flow Function and Execute Flow Function nodes, you can reuse node chains.
[Add visuals]

### Loops & Branching
Loop, Break, Continue, Branch, AwaitCondition nodes.
[Add visuals]

### Attribute Bindings
Bind attributes of bullets (e.g. speed, size, position) to the output of a function. For example, use a sin function to make your bullet wiggle back and forth. Easily combine and layer bindings to create unique behaviour.
[Add visual]

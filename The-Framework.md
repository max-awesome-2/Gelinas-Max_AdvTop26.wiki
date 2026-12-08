## The Problem With Bullet Pattern Design in Unity
Bullet pattern scripting involves a lot of sequenced events. When you imagine a bullet pattern in your head, you imagine actions occurring in a chronological sequence: e.g. 'this enemy spawns three bullets in a cone, which slow down over one second, then each explode into a circle of 10 bullets'. Writing this out in steps...
1. Spawn three bullets in a cone.
For each of those three bullets:
    1. Slow down over one second.
    2. Spawn 10 bullets in a radial pattern.
    For each of those ten new bullets:
        1. Shoot outwards.

It's simple enough to write down, but how do we code this? The naïve approach would involve creating a new script for each of these bullet archetypes, and hard-coding their behaviour in coroutines. But now you have _three_ new scripts for this one simple pattern, and you have to jump around between them to script the behaviour.

[PUT A VISUAL HERE]

This approach creates a lot of complexity, which creates friction for you, as the designer. I've found that friction is the number one enemy of fluid bullet pattern design, especially in a bullet hell game where you're going to be repeating the process hundreds or thousands of times - each small piece of friction we remove has its benefits multiplied a thousandfold. 

So, an alternative approach might be to create your own system using ScriptableObjects. This way, you don't need to worry about making a bunch of extra scripts - you pre-program pattern 'archetypes' (arc, circle, etc.), and then you can add and nest them in a list view to represent chronological steps.

[PUT A VISUAL HERE]

But now the complexity of your patterns are bound only to the archetypes that you've coded. Not to mention, the more complex you make the pattern, the harder it gets to read it...

So, Danmaker Hyperchain was designed with three goals in mind:
1. **Eliminate as much friction as possible from the bullet pattern design process.**
2. **Maintain freedom for the user to design arbitrarily complex bullet patterns.**
3. **Pattern designs should be readable no matter how complex they get.**

This is how easy it is to script the above behaviour in Danmaker Hyperchain:
[put a video here]

## How does Danmaker Hyperchain eliminate friction?
### 1. Visual Scripting
This package uses a visual scripting environment to script bullet patterns. This reduces time spent switching between scripts, searching through scripts, recompiling, etc. and increases readability.
### 2. Premade Nodes
There are a library of premade nodes that cover much of the functionality you might need for scripting bullet patterns.
### 3. System Structure
The branching structure of the system is suited to effortlessly fit the needs of bullet pattern scripting. 

## The Instruction System
The bullet behaviour system is based around a model not unlike machine code. When a Hyperchain graph is parsed, each node is converted to an instruction which is placed into a list. 

<img width="595" height="822" alt="image" src="https://github.com/user-attachments/assets/23a98cd5-2483-4a7f-8b6e-746c64d7acde" />

### What are HCEntities?
An HCEntity represents any kind of behaviour agent that will need to read and execute instructions - mainly enemies and bullets. Each HCEntity has a pointer to a spot in the instruction list that tells it which instruction to process next.

### What is an HCCommand?
An HCCommand is an object representing one behaviour instruction. It holds a specific command a list of arguments. For example, 'SetSpeed' is an instruction that tells an entity to set its speed value to a given number.
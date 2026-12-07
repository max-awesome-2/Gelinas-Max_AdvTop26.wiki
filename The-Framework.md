## The Problem With Traditional Action Sequencing
Bullet behaviour scripting involves a lot of sequenced events. When you imagine a bullet pattern in your head, you imagine actions occurring in a chronological sequence: e.g. 'this enemy spawns three bullets in a cone, which slow down over one second, then each explode into a circle of 10 bullets'. Writing this out in steps...
1. Spawn three bullets in a cone.
For each of those three bullets:
1. Slow down over one second.
2. Spawn 10 bullets in a radial pattern.
For each of those ten new bullets:
1. Shoot outwards.

It's so simple to write down, but how do we code this? Approaching this from a standard Unity perspective: naturally, you would start with a bullet base class with methods like 'spawn bullets' and 'set speed'. Then, to write the behaviour for the enemy, you might give them a subclass of that script, and write all the above listed steps in one coroutine. But then, how do you make each of the new bullets slow down over one second? Now it's starting to seem like a good idea to split each of the bullets involved into their own behaviour subclasses. But now, for just one enemy, you have three new subclasses, and every change you make, you have to wait 15 seconds for your code to recompile before you can test your changes - and by the way, what are you going to name those new subclasses? And what happens a week from now when you have 50 bullet behaviour subclasses, and you want to make a change to a particular one, but you can't quite remember which script it's under?

The problem with this approach, which I have tried to illustrate above, is that it creates friction. I've found that friction is the number one enemy of fluid action sequencing, especially in a bullet hell game where you're going to be repeating the process hundreds or thousands of times - each small piece of friction we remove has its benefits multiplied a thousandfold. So, Danmaker Hyperchain is a system designed to **eliminate as much friction as possible from the action sequencing process.**

## How does Danmaker Hyperchain eliminate friction?
This package uses a visual scripting environment to script bullet patterns. This reduces time spent switching between scripts, searching through scripts, recompiling, etc. and increases readability.
There are a library of pre-coded nodes that cover much of the functionality you might need for scripting bullet patterns.

## What are HCEntities?

## What is an HCCommand?
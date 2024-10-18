# Prerequisites

* You should read [Transform Utilities](Transform-Utilities) to understand how `rm.Transform` structures work.

# Explanation

The baking system is used to sample an old animation to create a new one.

The reason this could be useful is that you get to define what happens at every moment, when usually you're relying on the game to interpolate the animation.

---

Let's look at an example. 

We want to rotate a wall around it's center. The issue is that the wall's anchor point is [somewhere on the edge of it](Walls#world-to-wall), not in the center. 

If we just try a start and end point, it'll end up like this:

![alt text](<images/wall rotate 2 points.gif>)

Instead, we need to include more points in our animation to describe our path more accurately.

![alt text](<images/wall rotate 20 points.gif>)

The more points, the more accurate the animation.
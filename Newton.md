# Welcome!
In this overview we will walk through how to simulate motion and how to simulating gravity within a closed system. We will encounter a major problem, and then present a solution.

## Simulating Motion
A simulation is a sequence of discrete steps, where each step calculates the movement of a finite collection of objects. If the result of the simulation is a video, you can think of steps as frames.

At the heart of the simulation is the **Body**. It has a *position*, a *velocity*, and a *mass*.

- The position describes the body’s location  in space. 
- The velocity describes the direction and speed of the body's motion in space. 
- The mass describes the body's gravitational strength as well as its resistance to acceleration.

The position of a body is simple enough, but how exactly does velocity describe motion? First consider a body no velocity. A body with zero velocity has no motion, so it will remain stationary at its position. 

If however, the velocity is (5, -8), then in each step of the simulation, the body will move 5 points in the x direction, and -8 points in the y direction. If  the velocity doesn't change, then the body will move in a straight line. If it is augmented just once (by a force), then it will change speed and direction and continue in a straight line. If it is continuously augmented, it will move about in curves.

The rate of change of a body’s velocity is called its acceleration.  So what can change a body’s velocity? A *Force*. In this project, we’re only concerned with gravitational force. 

“Newton’s law of universal gravitation states that every particle attracts every other particle in the universe with a force which is directly proportional to the product of their masses and inversely proportional to the square of the distance between their centers.”

Gravitational force is a relationship between two bodies. As such, it can be thought of as a formula that accepts two bodies, and returns a vector indicating the change of velocity of the first body.

(Newton’s formula)

Here is where the mass of a body becomes important.  The strength of the gravity is dependent on two things: 1) the mass of the bodies, and 2) the distance between their centers.  The larger the mass, the higher the gravitational force. The further the bodies, the weaker the gravitational force.

Note that between two bodies, the force exerted upon one another is equal in magnitude, but opposite in direction. (Newton’s third law).

Example.

Now that we can calculate the force vector, what do we do with it? Remember, forces accelerate bodies, so we need to calculate the acceleration. This is given by the formula F = ma. (Newton’s second law) Consequently, a = F/m. Remember before that we said the mass determines a body’s resistance to acceleration? This is evident here. The larger the mass, the smaller the acceleration.

Given the acceleration, how do we apply it to the velocity? Remember acceleration is the rate of change, which means that we simply add the acceleration to the velocity.

## Simulating Gravity within a System of Bodies
Now that we know how to simulate a body’s motion in space, let’s consider a group of bodies together, or rather, a system of bodies. Every body in the system exerts a gravitational force on every other body. This means for each body, we must calculate the force it exerts on every other body. Then we accelerate each body and update their positions.

With our two bodies, we have two calculations.


Now if we introduce a third body, we have six calculations.


What about n bodies? We need (n)(n - 1) = n^2 - n calculations. This approach is the brute force approach, because we are calculating every possible force vector in the system. 

The brute force approach has a quadratic time complexity. If we say. That it takes 1μs to make a single force calculation, then a system of 1,000 bodies will require 1,000,000μs = 1s. Not bad. But the Milky Way galaxy has approximately 250 billion stars. This would require 6.25 x 10^22 μs which is approximately 1,981,861,999 years (almost 2 billion!). And this is just for a single step in the simulation.

Obviously, we would like to be able to simulate the motion of our galaxy (who wouldn’t?). The question is, how can we reduce the calculation time down to something reasonable? This is what the N Body Problem is all about.

## The Barnes Hut Solution
In 1986 Josh Barnes and Piet Hut proposed a solution to the N Body Problem that requires only O(n log n) time. Like most elegant solutions, the idea essentially rests upon a simplification of the problem,  and is derived from the following observation:

Given three bodies A,  B and C,  suppose we want to calculate the forces exerted on A and update its position.  B will “pull” A towards itself. How far depends on the mass of B and the distance it is from A. The same applies for the pull of C. Notice how the closer B and C are together, the smaller the difference of direction between their pulls with respect to A. 

We can view this geometrically as a triangle. The smaller the distance between B and C, then the smaller is the angle at A.

Now if we follow the brute force approach, we would get two force vectors of similar direction. The sum represents the total force exerted on A. What the Barnes Hut solution proposes is to instead consider B and C to be a single “virtual” body, whose mass is the sum of B and C’s masses, and whose position is the center of mass of B and C. Then we can calculate a single force vector between A and this virtual body BC, yielding similar results to the brute force approach. The closer B and C are together, and the further they are from A, the more similar is the result.

Another way to think about it is this. If I want to calculate the gravitational force exerted on my body by the Andromeda galaxy, I could calculate each force exerted on me by each individual star in the galaxy, or I could treat the whole galaxy as a single super massive object, then calculate the force that this massive object exerts.

From each of our personal points of view, objects that are near to us appear in high detail. But as the distance between us and the objects we look at increases, more the blur into some cruder form, to the point where they combine.  

Similarly, when considering the gravitational forces exerted on the Earth, it makes sense to consider each of the major objects in our solar system individually, but as we extend outwards, considering clusters of stars and even whole galaxies suffices.

The question that remains: when should we consider a group of bodies as a single virtual body? The answer depends on how you balance accuracy with efficiency. For now it is sufficient to note that the “tighter” the grouping is, and the further away it is from an object, the more “accurate” it approximates its real bodies. We will see a more concrete answer, but first let’s get more into the technical details of the Barnes Hut solution.

## The Barnes Hut Tree
The Barnes Hut solution requires a simulation space to be defined, in which all the bodies of the system must be contained. Corresponding to this space is a tree, which is used to recursively partition this space into a mosaic of subspaces.

Each node in the tree corresponds to a specific region of the simulation space. Starting at the root node, which represents the whole simulation space, we can determine the children by dividing the root node’s space evenly along each axis. If our simulation space is in two dimensions, then we divide it into four equal  quadrants. Each of these quadrants is assigned to a child node of the root node. As we continue to divide these subspaces further into quadrants, we expand the tree. This kind of tree is called a quadtree, and it has many useful applications (collision detection, image compression, and destructible terrain).

The tree is constructed iteratively by considering each body in the simulation one at a time.  This is done by “adding” the bodies to the tree starting at the root. The body will “trickle down” into the tree until it arrives a a leaf node, where it will be stored.

Let’s look at an example. 

Now we have a constructed tree, let’s have a bottom up look at how it relates bodies together. Starting at the leaves, we see the real bodies of the simulation. But as we ascend upwards toward the root, we will eventually arrive at a node that is the ancestor of two or more real bodies. This internal node can be considered as a virtual body, which groups all of the real bodies beneath it. In fact, every internal node is a virtual body. As we ascend the tree, the virtual bodies become large and the grouping increases. Now let’s look at the tree top down. Starting at the root, we have a single virtual body that contains every real body in the whole space. Going down one level, the number of virtual bodies increases by a factor of four. As we descend further, the resolution of the system increases fourfold as each level.

Given a particular body A, we can now traverse the tree to visit a sequence of virtual bodies. We can then calculate the force exerted by each virtual body on the real body A, sum up these force vectors and use the result to accelerate A. Then we can consider the next real body B and repeat the process, and so on.

Repeating this process for each real body in the simulation signifies the completion of a single step/frame of the simulation. Since the positions of the bodies change at each step of the simulation, the tree becomes invalid at the end of each step, and must be reconstructed at the beginning of the next step. This kind of overhead can actually be more expensive than the brute force algorithm if the number of the bodies is sufficiently small. But as the number of bodies increases, the expense incurred by the tree is dominated by the immense efficiency it enables.

It was mentioned earlier that the point at which we consider a group of real bodies as a single virtual body is a tradeoff between accuracy and efficiency. If we traverse the tree at deeper levels, we obtain a more accurate simulation at a greater computational cost. If we stick to shallower levels, we reduce the number of computations, but we lose some accuracy in the process. 

So how do we know how deep to traverse the tree? We noted earlier that a virtual body approximates its real bodies more accurately when these real bodies are grouped tightly and are more distant to an object. The distance of a virtual body to a real body is easy to calculate, it is simply the difference between the center of mass of the virtual body, and the center of the real body. The tightness of the grouping can be derived from the diameter of the subspace containing the virtual body. In terms of the tree, this is the space associated to the internal node. The diameter is simply the length of the subspace’s diagonal.

Given these two values, we can define a metric for “accurateness” as a ration between the distance and the diameter.  Accuracy = distance / diameter. We see that for small distances and large diameters, the accuracy is low. For large distances and small diameters, the accuracy is high. We’ve found that an accuracy of at least 2 is a nice balance, i.e the distance is at least twice as long as the diameter.
Modify your agent code
This section is to help you get started hacking your own version of the BECCA
agent. Don’t be afraid to jump in and start rewiring it.
4.1 How is the agent code structured?
This section will give just an overview of the structure so that you have some idea
about where to start making changes. The overall structure of BECCA is shown in
Figure 4.1. A thorough description is included in Appendices A and B.
The agent’s functionality is contained in three main classes, corresponding to
the blocks in Figure 4.1. The feature extractor is instantiated in the perceiver
class, the reinforcement learner is instantiated in the actor class, and the agent
class ties them together.
4.1.1 Agent
• Performs executive functions, such as saving and reporting.
19
CHAPTER 4. MODIFY YOUR AGENT CODE 20
BECCA agent
world
actuators
preprocessing
physical
structure
preprocessing
sensors
reward
calculator
environment
reward
embodiment
feature
map
feature
extractor
sensors and primitives
co-activity
estimate
reinforcement
learner
model
action
selection
actions
predictions
feature activity
Figure 4.1: A high-level block diagram of how BECCA is put together.
• Calls Perceiver.step() and Actor.step() at each time step.
4.1.2 Perceiver
• Forms inputs into features.
• Determines which features are active at each time step.
• Feeds those features back as additional inputs.
4.1.3 Actor
• Contains and maintains a library of transitions, each consisting of four
states: a context, a cause, an effect, and an effect_uncertainty.
transitions are conceptual only, and are not actually member variables.
States include the activity of primitives, features, and actions at a point in
time are represented as a numpy array.
• Based on the Agent’s current state and history, chooses an action likely to
bring reward.
CHAPTER 4. MODIFY YOUR AGENT CODE 21
4.1.4 Utility modules: utils and viz_utils
• Performs general math chores. May be used by multiple classes.
• Visualizes the internal states of classes for the user.
4.2 Is my agent better than the core agent?
The most natural question to ask after changing the agent is whether the new
version is better than the old one.1 The answer will of course depend on what you
mean by “better". The choice of performance measure has a great deal of influence
on the performance levels of individual agents. The only necessary characteristic
of a performance measure is that it produce a numerical value when applied to an
agent. If you have a specific performance measure in mind, code it up and use it.
If not, consider benchmark.py.
The worlds in benchmark.py are intended to be a testing battery that requires
a broad learning capability to do well on. Admittedly, the battery members
in this version of the benchmark are very basic. New worlds are added only when
BECCA can perform well on all the old ones, each new world has brought to light
more of BECCA’s bugs. This process is great for ironing out the kinks in BECCA,
but a little slow. As BECCA matures, the worlds in the benchmarking battery will
also grow in number and sophistication. Since the benchmark is likely to change
with each release of BECCA, the version number of each benchmark will be an
important identifier.
The worlds in this version of the benchmark are described briefly below.
CHAPTER 4. MODIFY YOUR AGENT CODE 22
0 1 2 3 4 5 6 7 8
. . . + x . . .
8 0
Figure 4.2: The one-dimensional grid world.
4.2.1 grid_1D.py
As the name implies, this is a one-dimensional grid world. There are nine discrete
states arrayed in a line, and the agent steps between them in increments of 1, 2,
3, or 4 steps in either direction. Stepping right from the rightmost state lands the
agent in the leftmost state and vice versa, making the world into a ring. The fourth
state from the left gives the agent a reward of 100 and the far right state inflicts
a punishment (negative reward of -100). Every step the agent takes also incurs a
cost of 1. This world was designed to be simple, yet non-trivial, and has proven
very useful in troubleshooting BECCA.
4.2.2 grid_1D_ms.py
The ms stands for ‘multi-step’. This world is identical to the grid_1D.py
world, except that the agent may only step in increments of one in either direction.
Occasionally random perturbations place the agent in new positions and it
must make its way back to its goal using multiple steps, rather than in a single
step. This world requires multi-step planning and is a challenge for some learning
agents. Right now BECCA can only make its way directly back to the goal when it
is within a couple of steps. It is waiting on better multi-step planning to perform
really well on this task.
1This is also a natural question to ask of other reinforcement learning agents. If you care to,
you can code up any RL agent in Python and test it against BECCA on the benchmark. If you do,
I’d be really curious to hear your results.
CHAPTER 4. MODIFY YOUR AGENT CODE 23
4.2.3 grid_1D_noise.py
The noise refers to the fact that the primitives reported by this world include
a number of noise elements, whose values are randomly generated at each time
step. It is similar to the grid_1D.py world, but has only three states. The
second of these gives a reward of 100, and the other two a punishment of -100.
Many reinforcement learning algorithms do not have a mechanism for handling
noise or irrelevant data and this world poses a challenge to them.
4.2.4 grid_2D.py
This is similar to grid_1D.py, but extended to two dimensions, with 5 rows
and 5 columns. Each dimension wraps around, similar to the one dimensional
version. This gives the world a toroidal topology and makes it impossible to fall
off of it or run into any walls. The agent can make steps of 1 or 2 columns or rows
in any of the four compass directions. A location in the lower right portion of the
world gives a reward of 100, and a second location in the upper left portion of the
world gives a punishment of -100. And, as with the one dimensional world, every
step incurs a cost of 1. The agent’s position in the world is represented using an
array of 25 primitives, one for each possible location.
4.2.5 grid_2D_dc.py
The dc stands for ‘decoupled’ and refers to the fact that the column and row
position of the agent are represented separately, each in an array of 5 primitive
elements, giving this world a primitive array size of 10 rather than 25. This forces
BECCA to consider multiple inputs simultaneously when making decisions, making
it a slightly more difficult world than grid_2D.py.
CHAPTER 4. MODIFY YOUR AGENT CODE 24
0
0 1 2 3 4 0
1
2
0
3
4
+
x
. . .
. . .
Figure 4.3: The two-dimensional grid world.
CHAPTER 4. MODIFY YOUR AGENT CODE 25
4.2.6 image_1D.py
The two major differences between the image worlds and the grid worlds are:
1. In the image worlds position is continuous, rather than discrete.
2. In the image worlds observations are arrays of sensors, rather than arrays of
primitives.
In the one dimensional case, the agent is looking at a mural (albeit a very
boring one) and can shift its gaze right and left. It is rewarded for staring at the
center of the mural.
The agent can move in increments of 1/4, 1/8, 1/16, and 1/32 of the mural
width to both the right and left until it reaches the limits of the mural. All actions
are also subject to an additional 10% random noise. The agent’s field of view is
half as wide as the mural. The reward region is 1/16 as wide as the mural and
positioned at its center. When the center of the agent’s field of view falls within
the reward region, the agent receives a reward of 100. Within its field of view, the
agent averages pixel values in a 10 × 10 grid to create a coarsely pixelated version
of the mural. Each coarse pixel can be between 0 (all black) and 1 (all white).
The pixel values are passed through a center-surround filter, which calculates the
extent to which each pixel value is lighter than or darker than its neighbors. The
center-surround values are passed to the agent in a 100 element sensor array.
It’s worth noting that a naive Q-learning approach to this problem would require
creating a 2103-element state table. The global information storage capacity
is currently on the order of 270 bytes.
4.2.7 image_2D.py
This world is similar in many ways to the one dimensional version, just extended
to a second dimension. In it, the agent must center its gaze both horizontally and
vertically to receive the full reward. One difference is that it pixelizes its world
CHAPTER 4. MODIFY YOUR AGENT CODE 26
+
Figure 4.4: The one-dimensional image world.
into a 5 × 5 grid (resulting in a center-surround sensor array of 25 elements). A
second difference is that the agent receives a reward of 50 if its gaze is centered
horizontally and an additional reward of 50 if its gaze is centered vertically.
4.2.8 world_utils.py
There are some jobs that crop up repeatedly in multiple worlds. This module is a
common toolbox where functionality can be shared. So far this is limited to image
processing functions, including center-difference filtering and visualizing features
in image data.
CHAPTER 4. MODIFY YOUR AGENT CODE 27
+
Figure 4.5: The two-dimensional image world.
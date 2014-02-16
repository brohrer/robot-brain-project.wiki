This tutorial steps you through the writing and running of your first world. In the
process it explains BECCA’s structure at a high level.

## What is a world?
A BECCA agent is a thing that chooses actions. In order for those actions to
have any effect, they must be coupled to a world, an external environment that
the agent can interact with. The agent–world configuration that BECCA uses is
shown in Figure 1. It is the canonical statement of the reinforcement learning
problem: a reinforcement learning agent tries to choose actions so as to maximize
the reward it receives.

![agent-world coupling](https://raw.github.com/brohrer/becca/master/doc/images/agent_world.png)

Figure 1: The agent-world coupling in BECCA. The agent selects actions to
execute on the world, which in turn provides observations and reward feedback.

The architecture is modular. You can develop and run your own worlds without
having to know very much about how the BECCA agent works. The only
constraints BECCA imposes on worlds are:

* A world must read in a fixed number of actions at each time step. This
number is chosen by and defined in the world. All actions are equal to 0, 1,
or something in between.
* A world must provide a fixed number of sensory observations at each time
step. This number is also chosen by and defined in the world.
* A world must provide a scalar reward value at each time step.

Strictly speaking, BECCA allows for two classes of observations, sensors and
primitives. The main difference between the two is that the agent has to build
sensors into features before it can use them, whereas it can use primitives as features
immediately. Typically, observations that are likely to need some refining
before they become useful (such as sets of pixel values) are passed in as sensors,
and observations that are more immediately useful (such as a contact detector) are
passed in as primitives. Primitives must be equal to one, zero, or something in
between. Sensors have no such restriction.

## How do I make a hello world?
The quick and dirty way to get started making your own world is to copy an
existing one and modify it. This is especially effective if there already exists
something roughly similar to what you want. That’s the approach we’ll use to
make a hello world.

1. Save `worlds/grid_1D.py` as `worlds/hello.py`

2. Replace the body of `step()` with this:
```
self.timestep += 1
print self.timestep, ’ hellos!’
sensors = np.zeros((self.num_sensors, 1))
primitives = np.zeros((self.num_primitives,1))
reward = 0
return sensors, primitives, reward
```
and save the changes.

3. Add the line
```
from worlds.hello import World
```
to `tester.py`. Make sure all the other lines beginning with `from worlds`...
are commented out.

4. Run `tester.py`

## What do I need to implement in my world?
`hello.py` runs because it meets a few basic requirements. This section lists
them and describes the mechanics of a BECCA world.

Any world needs to have at least these three publicly accessible member variables,

* `num_sensors`
* `num_primitives`
* `num_actions`

these three methods,

* `step()`
* `is_alive()`
* `set_agent_parameters()`

each of which are all described in more detail below.

### `num_sensors`

Specifies the number elements in the array of sensor information that is passed to
the agent at each time step.

### `num_primitives`

Specifies the number elements in the array of feature primitives that is passed to
the agent at each time step.

### `num_actions`

Specifies the number elements in the array of actions that it expects to receive from
the agent at each time step. Together, these three variables define the interface
between the agent and the world. They may be different for each world, but they
must remain constant within a single world.

### `step()`

Advances the world by one time step. This is single most important method in
a world. It defines how the world will respond to the agent. It accepts an array
of actions and returns an array of sensors, an array of primitives, and a reward
value. BECCA places no constraints on the complexity or the execution time of
the `step()` method. It can incrementally advance a simulation, pass and receive
network packets, or provide an interface to physical robot. The agent will wait
until `step()` finishes and returns its observation and reward information before
advancing to the next time step.

### `is_alive()`

Informs the executing loop when to stop. The top level execution loop (as implemented
in `benchmark.py` and `tester.py` continues to run BECCA through
its agent-world-agent cycle until `is_alive()` returns False.

### `set_agent_parameters()`

Sets the the agent’s internal parameters to values specific to the world. BECCA
has a quite a few constants that affect its operation. Most of these are set to values
that seem to work for all worlds in the benchmark battery. But for development
and troubleshooting, it has proven useful to be able to adjust some of BECCA’s
parameters manually. It is my hope that, in time, a single set of parameters will
prove generally useful across a broad set of tasks. In the meantime this method
provides a mechanism for world-specific knob-twiddling.

## What is `base_world.py`?

"Wait a second," you say. "My hello.py didn’t have an is_alive(), but
you said it needed one. What’s up with that?"
These two lines from the beginning of the module help to solve that mystery:
```
from .base_world import World as BaseWorld
class World(BaseWorld):
```
`hello.py` is actually a subclass of `base_world.py`, which defines a
generic `is_alive()`. It also defines a generic `set_agent_parameters()`
and `step()`, as well as default values for `num_sensors`, `num_primitives`,
and `num_actions`. When you subclass it to create a new world you, only need
to override those methods and variables that you want to change.

If terms like class, subclass, inheritance, and override aren’t familiar to you in this context, I’d
highly recommend doing some quick reading on object-oriented (OO) programming. The concepts
aren’t that tricky, but they are extremely useful when discussing OO software, like BECCA.

## How do I run my world?

`tester.py` is the vehicle for coupling a new world with a BECCA agent and
running them. You’ve already added your hello world to `tester.py` and run it.
This section gives a line-by-line overview of the rest of the module and what it
does. This will help make clear a few of the finer points of running a world.

1. Import the relevant modules. In particular import a World class from a
module containing one.
```
import numpy as np
from agent.agent import Agent
from agent import viz_utils
from worlds.hello import World
```

2. Define the test method and initialize some objects. When initializing
the agent, there are two optional variables, `MAX_NUM_FEATURES` and
`agent_name`. `MAX_NUM_FEATURES` provides an upper limit on the
number of features that the agent can create and can be set appropriately
to prevent BECCA from using up all your RAM. Some worlds contain their
own recommended `MAX_NUM_FEATURES` member variable, and if they
do, the test method adopts it. agent_name is a text string used to identify
a specific agent and is useful if you are planning to save the agent or
restore it from a previously saved agent. Note that if you do this, the world
used in both cases must have the same number of sensors, primitives, and
actions.
```
def test(world, restore=False, agent_name="test", show=True):
    if world.MAX_NUM_FEATURES is None:
        MAX_NUM_FEATURES = 100
    else:
        MAX_NUM_FEATURES = world.MAX_NUM_FEATURES
    agent = Agent(world.num_sensors, world.num_primitives,
                  world.num_actions, MAX_NUM_FEATURES,
                  agent_name=agent_name)
```

3. Restore the agent to a previously saved agent, if desired.
```
    if restore:
        agent = agent.restore()
```

4. Modify the agent’s parameters according to the requirements of this particular
world. Initialize actions such that the first set of commands to the world
is always zeros.
```
    world.set_agent_parameters(agent)
    actions = np.zeros((world.num_actions,1))
```

5. Begin the execution loop. Couple the output of the world into the input of
the agent and vice versa.
```
    while(world.is_alive()):
    sensors, primitives, reward = world.step(actions)
    actions = agent.step(sensors, primitives, reward)
```

6. If the necessary methods exist, and if they dictate, display the feature set to
the user.
```
    try:
        if world.is_time_to_display():
            world.vizualize_feature_set(
                    viz_utils.reduce_feature_set(
                    agent.perceiver,
                    agent.num_primitives,
                    agent.num_actions))
            viz_utils.force_redraw()
        except AttributeError:
            pass
```

7. After the world has completed its lifetime, give a final report of the agent’s
performance and return the performance score.
```
return agent.report_performance(show)
```

8. Define the profile method for profiling the code, when desired during
debugging.
```
def profile():
    import cProfile
    import pstats
    cProfile.run(’test(World())’, ’tester_profile’)
    p = pstats.Stats(’tester_profile’)
    p.strip_dirs().sort_stats(’time’, ’cum’).print_stats(30)
```

9. And finally, the global behavior of the module:
```
if __name__ == ’__main__’:
    profile_flag = False
    if profile_flag:
        profile()
    else:
        test(World())
```
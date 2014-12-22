This tutorial steps you through the writing and running of your first world. In the
process it explains BECCA’s structure at a high level.

## What is a world?
A BECCA agent is a thing that chooses actions. In order for those actions to
have any effect, they must be coupled to a world, an external environment that
the agent can interact with. The agent–world configuration that BECCA uses is
shown in Figure 1. It is the canonical statement of the reinforcement learning
problem: a reinforcement learning agent tries to choose actions so as to maximize
the reward it receives.

<a href="url"><img src="https://raw.github.com/brohrer/becca/master/doc/latex_files/figs/rl.png" align="center" height="300" width="450" ></a>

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


## How do I make a hello world?
The quick and dirty way to get started making your own world is to copy an
existing one and modify it. This is especially effective if there already exists
something roughly similar to what you want. That’s the approach we’ll use to
make a hello world.

1. Save `worlds/grid_1D.py` as `worlds/hello.py`

2. Replace the body of `step()` with this:
    ```python 
    self.timestep += 1
    print self.timestep, ' hellos!'
    sensors = np.zeros(self.num_sensors)
    reward = 0.
    return sensors, reward
    ```

3. Add the line
    ```python
    from worlds.hello import World
    ```
    to `tester.py`. Make sure all the other lines beginning with `from worlds`...
    are commented out.

4. Run `tester.py`

## What do I need to implement in my world?
`hello.py` runs because it meets a few basic requirements. This section lists
them and describes the mechanics of a BECCA world.

Any world needs to have at least these two publicly accessible member variables,

* `num_sensors`
* `num_actions`

and these two methods,

* `step()`
* `is_alive()`

each of which are all described in more detail below.

### `num_sensors`

Specifies the number elements in the array of sensor information that is passed to
the agent at each time step.

### `num_actions`

Specifies the number elements in the array of actions that it expects to receive from
the agent at each time step. Together, these two variables define the interface
between the agent and the world. They may be different for each world, but they
must remain constant within a single world.

### `step()`

Advances the world by one time step. This is single most important method in
a world. It defines how the world will respond to the agent. It accepts an array
of actions and returns an array of sensors and a reward
value. BECCA places no constraints on the complexity or the execution time of
the `step()` method. It can incrementally advance a simulation, pass and receive
network packets, or provide an interface to physical robot. The agent will wait
until `step()` finishes and returns its observation and reward information before
advancing to the next time step.

### `is_alive()`

Informs the executing loop when to stop. The top level execution loop (as implemented
in `benchmark.py` and `tester.py` continues to run BECCA through
its agent-world-agent cycle until `is_alive()` returns False.

## What is `base_world.py`?

"Wait a second," you say. "My hello.py didn’t have an `is_alive()`, but
you said it needed one. What’s up with that?"
These two lines from the beginning of the module help to solve that mystery:
```python
from .base_world import World as BaseWorld
class World(BaseWorld):
```
`hello.py` is actually a subclass of `base_world.py`, which defines a
generic `is_alive()`. It also defines a generic `step()` and provides default values for `num_sensors`
and `num_actions`. When you subclass it to create a new world, you only need
to override those methods and variables that you want to change.

If terms like class, subclass, inheritance, and override aren’t familiar to you in this context, I’d
highly recommend doing some quick reading on object-oriented programming. The concepts
aren’t that tricky, but they are extremely useful when discussing object-oriented software, like BECCA.

## How do I run my world?

`tester.py` is the vehicle for coupling a new world with a BECCA agent and
running them. You’ve already added your hello world to `tester.py` and run it.
This section gives a line-by-line overview of the rest of the module and what it
does. This will help make clear a few of the finer points of running a world.

1. Import the relevant modules. In particular import a World class from a
module containing one.
    ```python
    import cProfile
    import numpy as np
    import pstats
    from worlds.hello import World
    from core.agent import Agent 
    ```

2. Set some lifespan constants and determine whether you want to profile:
    ```python
    testing_lifespan = 1e8
    profiling_lifespan = 1e2
    # To profile BECCA's performance with world, set profile_flag to True.
    profile_flag = False
    ```

3. Define the test method and initialize the agent. When initializing
the agent, there is an optional variable, `show`. 
`show` tells the agent whether to plot periodic updates of its reward history. 
`agent_name` is a text string used to identify
a specific agent and is useful for saving the agent or
restoring it from a previously saved agent.
    ```python
    def test(world, restore=False, show=True):
        agent_name = '_'.join((world.name, 'agent'))
        agent = Agent(world.num_sensors, world.num_actions, 
                      agent_name=agent_name, show=show)
    ```

4. Restore the agent to a previously saved agent, if desired.
    ```python
        if restore:
            agent = agent.restore()
    ```

5. Initialize actions such that the first set of commands to the world
is always zeros.
    ```python
        actions = np.zeros((world.num_actions,1))
    ```

6. Begin the execution loop. Couple the output of the world into the input of
the agent and vice versa. Also, show what's going on in the world.
    ```python
        while(world.is_alive()):
            sensors, reward = world.step(actions)
            world.visualize(agent)
            actions = agent.step(sensors, reward)
    ```

6. Return the performance score, when the agent's life is complete.
    ```python
        return agent.report_performance()
    ```

7. Define the profile method for profiling the code, when desired during
debugging.
    ```python
    def profile():
        print 'profiling BECCA\'s performance...'
        cProfile.run('test(World(lifespan=profiling_lifespan), restore=True)', 
                     'tester_profile')
        p = pstats.Stats('tester_profile')
        p.strip_dirs().sort_stats('time', 'cumulative').print_stats(30)
    ```

9. And finally, lay out the global behavior of the module:
    ```python
    if __name__ == ’__main__’:
        profile_flag = False
        if profile_flag:
            profile()
        else:
            test(World())
    ```

Now it's time to [share your world with other BECCA users](Share-your-world-with-other-BECCA-users)
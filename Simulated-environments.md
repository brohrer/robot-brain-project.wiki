Becca is intended as a general purpose reinforcement learning agent for robots, but working with physical robot hardware is prohibitively expensive and time-consuming for some. Simulations give us a more accessible path to experimentation. (see #34)

Here is the list of simulated physical environments I've come across so far, with help from [the wider community](https://twitter.com/_brohrer_/status/1038004858694127616). They are all candidates for integration 
Some other collections of environments are
* [**DeepMind Lab**](https://deepmind.com/blog/open-sourcing-deepmind-lab/). Open source.
* [**Unity ML Environments**](https://github.com/Unity-Technologies/ml-agents). Open source.
* Microsoft's [**Malmo**](https://github.com/Microsoft/malmo). Open source, built on Minecraft.
* [**AI2-Thor**](http://ai2thor.allenai.org/). Open source.
* [**CARLA**](https://github.com/carla-simulator/carla). Open source, autonomous car simulation.
* [**HoME3D**](https://home-platform.github.io/). Open source, multimodal home environments. Gym-compatible.
* [**Gym-Gazebo**](https://github.com/erlerobot/gym-gazebo). Open source. A Gym interface for Gazebo-powered environments.
* [**Gibson Environments**](https://github.com/StanfordVL/GibsonEnv). Open source.
 
There are a few standards for connecting agents with simulated environments. Taking advantage of these interfaces lets an agent connect to many environments using the same code.
* [**OpenAI Gym**](https://gym.openai.com/) interface (see #39).



The most popular physics simulators behind simulated environments are 
* [**MuJoCo**](https://www.roboti.us/index.html). It's a commercial product, but there's [a 30 day trial period](https://www.roboti.us/license.html), and it's free for students.
* [**Bullet**](https://pybullet.org/wordpress/). Open source.
* [**Gazebo**](http://gazebosim.org/). Open source. The physics simulator that supports [ROS](https://en.wikipedia.org/wiki/Robot_Operating_System).

Some notable non-physical simulated environments are
* [**Arcade Learning Environment**](https://github.com/mgbellemare/Arcade-Learning-Environment). Open source Atari games simulator.
* [**AI Safety Gridworlds**](https://github.com/deepmind/ai-safety-gridworlds). Open source, from DeepMind.
* [**TextWorld**](https://github.com/Microsoft/TextWorld). Open source text-based game emulator, from Microsoft.
* [**Gym Minigrid**](https://github.com/maximecb/gym-minigrid). An open source lightweight Gym-compatible collection of grid worlds.


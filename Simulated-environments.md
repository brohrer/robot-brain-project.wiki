Becca is intended as a general purpose reinforcement learning agent for robots, but working with physical robot hardware is prohibitively expensive and time-consuming for some. Simulations give us a more accessible path to experimentation.

There are a few standards for connecting agents with simulated environments. Taking advantage of these interfaces lets an agent connect to many environments using the same code.
* [**OpenAI Gym**](https://gym.openai.com/) (see #39).
* [**Robot Operating System (ROS)**](http://www.ros.org/) (see #27). A common robotics middleware platform.

The most popular physics simulators behind simulated environments are 
* [**MuJoCo**](https://www.roboti.us/index.html). It's a commercial product, but there's [a 30 day trial period](https://www.roboti.us/license.html), and it's free for students.
* [**Bullet**](https://pybullet.org/wordpress/). 
* [**Gazebo**](http://gazebosim.org/). The physics simulator that supports [ROS](https://en.wikipedia.org/wiki/Robot_Operating_System).
* [**Unity3D Physics**](https://unity3d.com/learn/tutorials/s/physics).
* [**PhysX 3.38**](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/3.3.4/Index.html) from NVidia.
* [**Havok**](https://www.havok.com/physics/) physics engine.

Here is the list of simulated physical environments I've come across so far, with help from [the wider community](https://twitter.com/_brohrer_/status/1038004858694127616). They are all candidates for integration (see #34). With the exception of MuJoCo-based environments, they are all open source and free.
* [**DeepMind Lab**](https://deepmind.com/blog/open-sourcing-deepmind-lab/). Built on Quake3 Arena.
* [**Unity ML Environments**](https://github.com/Unity-Technologies/ml-agents). Uses Unity3D physics engine.
* [**Malmo**](https://github.com/Microsoft/malmo). By Microsoft, built on Minecraft.
* [**AI2-Thor**](http://ai2thor.allenai.org/). Uses Unity3D physics engine.
* [**CARLA**](https://github.com/carla-simulator/carla). Autonomous car simulation built using [Unreal Engine4](https://docs.unrealengine.com/en-us/), which uses the PhysX 3.3 physics simulator.
* [**HoME3D**](https://home-platform.github.io/). Multimodal home environments. Powered by Bullet, Gym-compatible.
* [**Gym-Gazebo**](https://github.com/erlerobot/gym-gazebo). A Gym interface for Gazebo-powered environments.
* [**Gibson Environments**](https://github.com/StanfordVL/GibsonEnv), powered by Bullet, ROS-compatible.
* [**TorchCraft**](https://github.com/TorchCraft/TorchCraft), a Torch interface to StarCraft.
* [**PySC2**](https://github.com/deepmind/pysc2). An interface to StarCraft 2, from Blizzard and DeepMind.
 

There are some environments that lack physics simulations, but are nonetheless interesting as targets for RL development.
* [**VizDoom**](http://vizdoom.cs.put.edu.pl/). 3D Doom environment.
* [**Arcade Learning Environment**](https://github.com/mgbellemare/Arcade-Learning-Environment). Atari games simulator.
* [**AI Safety Gridworlds**](https://github.com/deepmind/ai-safety-gridworlds). From DeepMind.
* [**TextWorld**](https://github.com/Microsoft/TextWorld). Text-based game emulator, from Microsoft.
* [**Gym Minigrid**](https://github.com/maximecb/gym-minigrid). Lightweight Gym-compatible collection of grid worlds.


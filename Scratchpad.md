**recurring TODOs**

release
* run on benchmarks and check performance
* check through code for accurate comments, stray debugs, formatting
* read through wiki
* read through _How It Works_ and update
* run benchmark one more time
* commit
* download and test
* tag
* pull request to Matt

advertise release:
* Google groups 
* Google + groups

**long-term roadmap**
	
track changing natural object in video
* size
* in plane rotation
* out of plane rotation

give action and perception capabilities and enable human to reward, punish, and interact

forever puppy fetch: retrieve arbitrary object in physical world


**color palette R,G,B**

These are all defined in core.tools.py

* copper shadow 25, 22, 20
* copper highlight 253, 249, 240
* light copper	242, 166, 108
* copper 175,102,53
* dark copper 132,73,36
* green 20, 120, 150

**unprioritized pool of TODOs**

I don't think running activity in the hub is doing what it's supposed to. I think it's nearly 0 most of the time.

Documentation
* Beef up docstrings so that pydoc produces a useful description of the equations and logic

Clustering
* Extend clustering to MNIST and more challenging tasks

Model
* Explicitly create sequences of features and actions? (Cerebellar model?)
* Predict next features? 
* Set features as intermediate goals?
* Assign internal reward to features?
 
Actions
* Should actions be binary or real valued? How should output levels be calculated?
* Include more than one action output?
* Should actions have magnitude < 1? maybe not from deliberation, only from reaction (predictive action based on past patterns) Have automatic (non-deliberate) actions of any sort?
* What do abstract/higher level/longer term actions look like?
* How to build/represent/execute sequences of actions?
* Treat actions as sensors also?
* Treat feature goals as actions?

Attention
* Develop a task that relies on attention and long-term planning
* Tune Spindle, Mainspring, and Arborkey
* Remove Arborkey check on whether planned action results in higher expected reward than is currently being received. This assumes that reward is likely to persist from one time step to the next.

check whether numba can be used to speed up matrix computation

fractional transition membership in features?

adaptive sensor levels? double sided? Staring at the same thing makes you perceive nothing.
* Ignore constant inputs. Create grid_1D world with always-on inputs
* Or should this all be accounted for in senor design?

allow the step time to be driven in part by external events, rather than by a hard internal clock

actively prune features to replace less useful (or used) features with more useful ones.
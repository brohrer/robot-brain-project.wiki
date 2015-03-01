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
* Google +
* Ello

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

Clustering
* Verify that feature creation is reasonable. Create an XOR task (pear/plum: large/small, green/purple)

Model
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

re-evaluate role of temporal clustering in cogs
* do they need to have an explicit temporal component?
* examples include moving visual fields (Is there a retinal sensor for motion?) and moving tones
* transitions (hippocampus? caudate nucleus?) predated the cortex and whatever it does
* action sequences move from 'system 2' to 'system 1'. Is 'system 1' in the cortex?
* does the hub feed transitions to new cogs to form new bundles?
* are transitions also represented in the cortex?

Publish videos

fractional transition membership in features?

automatically create inhibitory (complementary) cables in cogs?

make data structures dynamic--create capacity on the fly
* number of cogs
* numbers of cables and bundles?
* number of sensors?

adaptive sensor levels? double sided? Staring at the same thing makes you perceive nothing.
* Ignore constant inputs. Create grid_1D world with always-on inputs
* Or should this all be accounted for in senor design?

add task with non-deterministic and/or intermittent reward: multi-armed bandit

allow the step time to be driven in part by external events, rather than by a hard internal clock

actively prune features to replace less useful (or used) features with more useful ones.
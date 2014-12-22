**recurring TODOs**

release
* run on benchmarks and check performance
* check through code for accurate comments, stray debugs, formatting
* read through wiki
* read through _How It Works_ and update
* build with div2ps and ps2pdf
* publish to doc directory
* run benchmark one more time
* commit
* download and test
* tag
* pull request to Matt

advertise release:
* google groups 
* openbecca.org
* Google +

**long-term roadmap**
	
track changing natural object in video
* size
* in plane rotation
* out of plane rotation

give action and perception capabilities and enable human to reward, punish, and interact

forever puppy fetch: retrieve arbitrary object in physical world


**color palette**

* copper shadow 25, 22, 20
* copper highlight 253, 249, 240
* light copper	242, 166, 108
* copper 175,102,53
* dark copper 132,73,36
* green 20, 120, 150

**unprioritized pool of TODOs**
 
Rename block to gearbox, tower to train

Should actions be binary or real valued.

add reward trace in blocks where reward influences update rates
* account for the fact that higher-level blocks don't update on every time step 

check whether numba can be used to speed up matrix computation

re-evaluate role of temporal clustering in cogs
* do they need to have an explicit temporal component?
* examples include moving visual fields (Is there a retinal sensor for motion?) and moving tones
* transitions (hippocampus? caudate nucleus?) predated the cortex and whatever it does
* action sequences move from 'system 2' to 'system 1'. Is 'system 1' in the cortex?
* does the hub feed transitions to new cogs to form new bundles?
* are transitions also represented in the cortex?

Publish videos

turn reactions back on
	
fractional transition membership in features?

automatically create inhibitory (complement) cables in cogs?

make data structures dynamic--create capacity on the fly
* number of cogs
* numbers of cables and bundles?
* number of sensors?

include more than one action output?
* should actions have magnitude < 1?
* maybe not from deliberation, only from reaction (predictive action based on past patterns)

adaptive sensor levels? double sided? Staring at the same thing makes you perceive nothing.
* Ignore constant inputs. Create grid_1D world with always-on inputs

add task with non-deterministic and/or intermittent reward: multi-armed bandit

allow the step time to be driven in part by external events, rather than by a hard internal clock

actively prune features to replace less useful (or used) features with more useful ones.
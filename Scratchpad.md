**recurring TODOs**

release
* run on benchmarks and check performance
* check through code for accurate comments, stray debugs, formatting
* beef up docstrings so that pydoc produces a useful description of the equations and logic
* read through wiki
* read through _How It Works_ and update
* create videos walking through code and operation
* run benchmark one more time
* commit
* download and test
* tag
* pull request to Matt

advertise release:
* Google groups 
* Google + groups

**long-term roadmap**

Make captivating demos that get the attention of roboticists, data scientists, and non-technical audiences. Remove all friction possible to implement and run these.

For now, focus on incrementally evolving the catch world. Improve, complexify, and beautify.

**color palette R,G,B**

These are all defined in core.tools.py

* copper shadow 25, 22, 20
* copper highlight 253, 249, 240
* light copper	242, 166, 108
* copper 175,102,53
* dark copper 132,73,36
* green 20, 120, 150

**unprioritized pool of TODOs**

Documentation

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

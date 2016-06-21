**recurring TODOs**

release
* run on benchmarks and check performance
* check through code for accurate comments, stray debugs, formatting
* beef up docstrings so that pydoc produces a useful description of the equations and logic
* read through wiki
* read through _How It Works_ and update
* update setup.py
* create videos walking through code and operation
* run benchmark one more time
* commit
* download and test
* tag
* pull request to Matt
* release on pypi

    python setup.py sdist upload -r pypi


advertise release:
* Google group
* Google + groups
* LinkedIn
* Twitter

for next major release:
* standalone video demo
* doc for how to install and run
* doc non-technical How it Works
* doc technical How it Works

**long-term roadmap**

Make captivating demos that get the attention of roboticists, data scientists, and non-technical audiences. Remove all friction possible to implement and run these.

For now, focus on incrementally evolving the catch world. Improve, complexify, and beautify.

**color palette R,G,B**

These are all defined in core.tools.py

* copper shadow 25, 22, 20 (#191614)
* copper highlight 253, 249, 240 (#fdf9f0)
* light copper	242, 166, 108 (#f2a66c)
* copper 175,102,53 (#af6635)
* dark copper 132,73,36 (#844924)
* green 20, 120, 150 (#147896)

**unprioritized pool of TODOs**

* Should actions be binary or real valued? How should output levels be calculated?
* Include more than one action output?
* Should actions have magnitude < 1? maybe not from deliberation, only from reaction (predictive action based on past patterns) Have automatic (non-deliberate) actions of any sort?
* What do abstract/higher level/longer term actions look like?
* How to build/represent/execute sequences of actions?
* Treat actions as sensors also?
* Treat feature goals as actions?
* Develop a task that relies on attention and long-term planning

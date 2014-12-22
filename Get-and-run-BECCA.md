<a href="url"><img src="https://raw.github.com/brohrer/becca/master/doc/images/logo_plate.png" align="center" height="80" width="220" ></a>

## Where do I get the code?
You can download BECCA releases from the GitHub repository at
https://github.com/brohrer/becca.

## What tools do I need to run it?
BECCA is intended to be runnable on any hardware platform. This version was developed on

* Python 2.7
* NumPy 1.6.11
* matplotlib 1.2

BECCA has been run several different platforms (Mac OS 10.6.8, Ubuntu 12.04 and 13.04,
32-bit Windows Vista, and 32-bit Windows 7) and IDEs/editors (Eclipse, PyScripter,
IDLE, Stani’s Python Editor, emacs, vi, command line). Your experiences with successes or incompatibilities would be very welcome.

## How do I run it?
Run `benchmark.py` in your Python interpreter. The `benchmark.py` module
automatically runs BECCA on a collection of worlds that is included with the
download. It gives a report of BECCA’s performance in the worlds. The benchmark
can be used both to compare BECCA’s speed on different computing platforms
and, more importantly, to compare different variants of BECCA against each
other.

The worlds in `benchmark.py` are designed to be simple tests of BECCA’s
fundamental learning capabilities. BECCA is an agent, in the sense that it makes
decisions in order to achieve a goal, but it is designed to work in a wide variety of
settings. The worlds tested in `benchmark.py` include one and two dimensional
grid worlds and one and two dimensional visual worlds. The reward provided
by each world gives motivation to BECCA to behave in certain ways. When it
behaves correctly, it maximizes its reward. This is BECCA’s one and only goal.
Each world in the benchmark provides periodic updates and final reports of its
progress.

Nice job. Now for the fun part. [Write and run your first world](Write-and-run-your-first-world)
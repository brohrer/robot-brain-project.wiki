Share your agent with other BECCA
users
So you’ve modified your agent, it’s really cool, and now you want to share it.
Everything in Chapter 3 about sharing your worlds applies to sharing agents too.
Unlike other open source software projects, branching is not discouraged. The
motivation behind BECCA is not to produce a slick tool that can be used as a
black box. It is to make an architecture that gets used as often and as widely as
possible.
To some extent every implementation will be custom. Ideally, every implementation
will be driven by the well-articulated vision of one person or of a small
group. BECCA is intended to be a generic starting point for your work. If it were
an ice cream flavor, it would be vanilla. It will be up to you to create chocolate,
cappachino, and habanero. When you do, please pass them around so we can all
get a taste.
If you have modifications, edits, or additions that you think may improve the
core BECCA code, send a GitHub pull request to Matt Chapman, the curator of
the core repository. An informal discussion will ensue in the becca_users group,
and based on the outcome, your code will be incorporated into the core repository.
28
CHAPTER 5. SHARE YOUR AGENT WITH OTHER BECCA USERS 29
5.1 How do I make my code look like the rest of the
core?
For any code destined for the repository, please follow these high level style goals
(in rough order of priority):
1. Usability–a new user can apply it to their project with a minimum of effort
and pain
2. Readability–a new developer can get oriented in the code with a minimum
of effort and pain
3. Brevity–the number of packages, modules, methods, and lines of code are
minimized
4. Performance–it works well and quickly
The implications of these priorities are that if performance can be increased by
0.2% by importing another package or adding another module, it’s not worth it.
But an increase of 50% would probably merit it. This may also mean neglecting
some code development best practices because of their verbosity. Adding another
layer of abstraction in places may make the core more easily extensible, but that
may not be worth making it harder to navigate.
On low level style specifics, the PEP 8 Python style guide1 and PEP 257 Docstring
style guide2 are the default word on style. However if there is ever a conflict
between readability and PEP compliance, err in favor of readability.
Of course any work done to bring the existing core code into better alignment
with the style goals will be greatly appreciated and applauded.
1http://www.python.org/dev/peps/pep-0008/
2http://www.python.org/dev/peps/pep-0257/
Here is a process that I have found that works well for releasing a new version of becca. 
I’m posting this here as a reminder to myself. 


1. **Test locally**. Verify that performance is acceptable by running `test.py` from the `becca_test` package. 

1. **Commit and push**. Update the publicly-visible repositories on GitHub.

1. **Test development installation on a clean platform** by following the directions in [the wiki](wiki/Installation-walkthrough).

1. **Tag repositories** in GitHub with the new version.

1. **Update setup.py** with the new version number in all becca repositories.

1. Build distributions.
Test on test Paipai until clean.
Upload to Pipeye.
Test on clean platform

1. **Test quick installation on a clean platform** by following the directions in [`becca/README.md`](https://github.com/brohrer/becca/blob/master/README.md).

Update read me
  Easy demo
  Developers install

If there is a glitch at any point, fix it, then go back and start over at the top of the list.


Here is a process that I have found that works well for releasing a new version of becca. 
I’m posting this here as a reminder to myself. 


1. **Test locally**. Verify that performance is acceptable by running `test.py` from the `becca_test` package. 

1. **Commit and push**. Update the publicly-visible repositories on GitHub.

1. **Test development installation on a clean platform** by following the directions in [the wiki](wiki/Installation-walkthrough).

1. **Tag repositories** in GitHub with the new version.

1. **Update setup.py** with the new version number in all becca repositories.

1. **Build pypi distributions**. [The full instructions](https://packaging.python.org/tutorials/packaging-projects/) are helpful here.

1. **Upload to `test.pypi.org`**.

1. **Test a clean `test.pypi` install**.

1. **Upload to `pypi.org`**.

1. **Test a clean `pypi` install** by following the directions in [`becca/README.md`](https://github.com/brohrer/becca/blob/master/README.md).

1. **Publicize**.

If there is a glitch at any point, fix it, then go back and start over at the top of the list.


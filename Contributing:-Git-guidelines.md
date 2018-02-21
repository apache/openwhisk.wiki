## Code readiness

### scanCode

The continuous integration (CI) builds enforce certain coding conventions using a code scanning utility. 

If you "push" code that follows all conventions, you will see the message:
```bash
Scanning files starting at [./mycodepath/]...
All checks passed.
```
However, if you push code containing tabs, trailing whitespace or missing Apache License headers, your build will fail immediately with one of the following messages:
```bash
Scan detected 3 error(s) in 1 file(s):
  [./mycodepath/sourcecode.go]:
       1: file does not include required license header.
      18: line contains tabs.
      27: line has trailing whitespaces.
```

To make sure this never happens to you, you can run the same tests on your local machine every time you commit changes. 

1. Clone the OpenWhisk utilities project repo.:
```bash
$ git clone https://github.com/apache/incubator-openwhisk-utilities.git
```

2. Run the scancode utility against the root directory of your project or subdirectory where your code changes live:
```bash
# Invoke Python utility (works with either Python 2 or 3)
$ python ./incubator-openwhisk-utilities/scancode/scanCode.py $ROOTDIR
```

It is worth adding a Git [pre-commit hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) to automatically run the checks before you can even type in a Git commit message. Here is a sample `pre-commit` file:

```bash
$ cat /path/to/openwhisk/.git/hooks/pre-commit
#!/usr/bin/env bash

# determine openwhisk base directory
root="$(git rev-parse --show-toplevel)"
python /path/to/incubator-openwhisk-utilities/scancode/scanCode.py . --config $root/tools/
```

_Note_: A hook a locally installed, so if you check out the repository again, you will need to reinstall it.

3. If your project repo. is new or does not run scancode yet, you can choose to create a "pre-build" Bash script that can be included in your Travis CI integration that includes code similar to Step 1 and 2.  You can invoke this script within the ".travis.yml" file early in your _install_ or _build_ scripts.

For full documentation on the scancode utility, please reference its README:
[https://github.com/apache/incubator-openwhisk-utilities/tree/master/scancode](https://github.com/apache/incubator-openwhisk-utilities/tree/master/scancode)

### Scala

Scala is formatted using [scalafmt](http://scalameta.org/scalafmt/). Its configuration can be found in [.scalafmt.conf](https://github.com/apache/incubator-openwhisk/tree/master/.scalafmt.conf). To automatically reformat changed Scala files upon commit, you can use
the `git pre-commit` hook scripts in [tools/git](https://github.com/apache/incubator-openwhisk/tree/master/tools/git). Follow the instructions
in the [README](https://github.com/apache/incubator-openwhisk/blob/master/tools/git/README.md).

For example, add the following to your `git pre-commit` hook:

```
# -- Code formatting --
/path/to/incubator-openwhisk/tools/git/pre-commit-scalafmt-native.sh
```

## Work with forks

### Setup and fork maintenance

The instructions assume that the merger has set up a git remote with the name `upstream` to the root repository. We show next how to achieve this for the openwhisk Open Source repository. Concretely, you achieve this as follows:

  1. In GitHub, fork `apache/incubator-openwhisk` to `yourname/incubator-openwhisk`.

  2. Checkout your fork:

    ```
    git clone git@github.com:yourname/incubator-openwhisk
    ```

  3. Add upstream remote:

    ```
    git remote add upstream git@github.com:apache/incubator-openwhisk
    git fetch --all
    ```

After this setup, your local `master`, should point to the same commit as `origin/master` and `upstream/master`. You can confirm that by running, e.g., `git log -1 --decorate` (FWIW, for log inspection, I personally recommend using [`tig`](https://github.com/jonas/tig)).

Now your remotes are set up. It is probably good practice to always keep your `origin/master` in sync with `upstream/master`. You don't have to, but it makes your life easier. I do all my work in branches in my fork, and periodically sync up my master with `upstream` as follows:

    git fetch --all --prune
    git checkout master
    git merge --ff-only upstream/master
    git push origin master

Don't forget you can define [git aliases](https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases) and setup tab-completion for branch names to save you from carpal tunnel syndrome.

### Preparing pull requests

You have worked on a feature in your branch (in your fork) and are now ready to submit it for review by other developers, and eventually for it to be merged into `master`. A good procedure to follow is the following:

  1. Make sure your branch sits on top of `master`; this ensures the reviewer/merger will need only minimal effort to integrate your work by fast-fowarding `master`. You achieve this by running, from your branch:

  ```
  git rebase upstream/master
  ```

  (If you are nervous about rebasing, you can always save a pointer to the branch with e.g. `git branch -b <mybranch>-backup`.)

  2. If needed, reorganize the developement commits into logical units; most developement work involves trial and error, and there is no need to preserve every intermediate step in `master`. In principle, every commit in a pull request should:

    - be self-contained: ideally, the project should compile and run with only the history up to the commit.
    - have only permanent changes: edits that are altered or even reversed by other commits in the pull request make reviewing harder.
    - be documented: the commit message should be informative and describe the purpose of the commit and a summary of the changes (when non-obvious).

  To reorganize the commits, use:

  ```
  git rebase -i upstream/master
  ```

  This gives you the opportunity to squash (fuse) all spurious commits, and also edit all messages.

#### Example

As a simple illustration, consider the case where you have worked on a feature branch `power-ups` with three commits, and have fallen behind master. The history may look like this:

  ```
  o [power-ups] forgot *.pyc in .gitignore
  o Power-ups fully implemented.
  o Started working on power-ups
  │ o [master] {upstream/master} Added a Scala program.
  o─┘ Longer instructions
  o Instructions for attentive readers.
  ```

The first step is to rebase `power-ups` on top of `upstream/master`:

  ```
  git checkout power-ups
  git rebase upstream/master
  ```

In general, you may have to solve conflicts during the rebasing. When it completes, the history above now looks like this:

  ```
  o [power-ups] forgot *.pyc in .gitignore
  o Power-ups fully implemented.
  o Started working on power-ups
  o [master] {upstream/master} Added a Scala program.
  o Longer instructions
  o Instructions for attentive readers.
  ```

Note how all commits in `power-ups` now sit on top of `master`. The second step is to organize the commits into logical units. In this example, we have two spurious commits, and want to reduce the entire feature branch into a single commit. We achieve this by running:

  ```
  git rebase -i upstream/master
  ```

This opens your favorite editor (the same that you use to write commit messages), with the list of commits under consideration:

  ```
  pick 81b466d Started working on power-ups
  pick 862e8e4 Power-ups fully implemented.
  pick 1810a5c forgot *.pyc in .gitignore

  # Rebase 1d73a3f..1810a5c onto 1d73a3f (3 command(s))
  # ...
  ```

(The rest of the file includes instructions on interactive rebasing.) The oldest commit is on top. To reduce the number of commits, we _squash_ more recent ones into older ones. We achieve this by rewriting the word `pick` into `squash` (or just `s`), saving and exiting the editor:

  ```
  pick 81b466d Started working on power-ups
  squash 862e8e4 Power-ups fully implemented.
  squash 1810a5c forgot *.pyc in .gitignore
  ```

Git then squashes the commits, and reopens the editor with a concatenation of the previous commit messages:

  ```
  # This is a combination of 3 commits.
  # The first commit message is:
  Started working on power-ups

  # This is the 2nd commit message:

  Power-ups fully implemented.

  # This is the 3rd commit message:

  forgot *.pyc in .gitignore

  # Please enter the commit message for your changes.
  ```

In this case, we throw out everything but the text of the 2nd commit message. Maybe we take the opportunity to add text describing why power-ups are important. When done, we save and exit as is usual when editing commit messages. After this step, the history looks like this:

  ```
  o [power-ups] Power-ups fully implemented.
  o [master] Added a Scala program.
  o Longer instructions
  o Instructions for attentive readers.
  ```

The history is clean and compact. We can push our work to our fork and open a pull request:

  ```
  git push origin power-ups
  ```

(If we had a previous version of the `power-ups` branch in our fork, we can use `--force` to override it. Remember though to *never* use `--force` outside of your fork.)

For more information and examples on the topic, consider [reading this good guide on the topic](https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history).

### Reviewing pull requests

All pull requests should be reviewed - no matter how insignificant the changes may appear. Further, unless it really is a trivial change or an emergency, there is no reason to bypass this process or merge your own pull request. The benefits of a code review are many fold:

  1. generally leads to better code, more documentation, and more careful staging of changes

  2. spreads knowledge among developers

  3. improves our skills as individual developers as we learn from feedback

As a team, we can all benefit from this process even though it does add a little overhead. Merging code that breaks the system for our already large team of developers is unacceptable and breaking changes that take developers offline will be promptly reverted.

When you create a pull request, assign it to a reviewer. A qualified reviewer is familiar with the part of the system affected by the pull request *and* can reason about side-effects and impact on other parts of the system. If you are not sure who should review your code, use `git blame <filename>` to see who has worked on the same code you modified, or ask for help.

Changes that are cross-cutting, affect the build and deployment, or affect visible parts of the system (e.g., REST API) need to be scrutinized carefully. All commits on github.com are not permitted without a passing Travis CI build.

The reviewer (assignee of the PR) is responsible to pick-up and review the PR. Once the PR is ready to merge, the reviewer can either merge it or delegate to someone else to merge the PR (usually someone from the [Bots team](https://github.com/orgs/openwhisk/teams/bots) ). The developer is responsible to drive the review and contact the reviewer in case the PR is urgent or needs to be merged at a certain time.

### Merging in pull requests

Merging pull requests is primarily a mechanical process. Before merging, confirm that that the request underwent an adequate review. It is more important to pay attention to who does the review than to who does the merge. That said, the developer that performs the merge should be familiar with a few git operations and most cases are covered by the steps below. 

  1. Make sure your local git repository is in a clean state. Use `git stash` if needed. Make sure your `master` is up-to-date with `upstream/master` (see above).

  2. GitHub conveniently sets up a reference for pull requests. This means that contrary to what some parts of the Internet will have you believe, you don't need to add a new remote for every different developer who submits a pull request. Assuming you want to merge in pull request number 18, do the following:

    ```
    PR=18
    git fetch upstream pull/$PR/head:"pr-$PR"
    ```

    This will checkout all the commits in the pull request into a local branch called `pr-18` (that name is arbitrary).

  3. Since you're still in `master`, you can try `git merge --ff-only "pr-$PR"`. If this works, you're done and all you have to do is `git push upstream master`. GitHub automatically closes the pull request for you as it detects that all commits have been merged in.

  4. If the pull request was not constructed on top of `upstream/master` or if it had since diverged, 3. above will fail with `Not possible to fast-forward, aborting.`. You should rebase the branch:

    ```
    git checkout "pr-$PR"
    git rebase master
    # (fix conflicts, or ask requester to rebase themselves and update the pull request if too complex)
    git checkout master
    git merge --ff-only "pr-$PR"
    git push upstream master
    ```

    Now the pull request has been merged. GitHub may not have closed it automatically, though, as the commits have new hashes. You can close it manually and make a note that the commits are in master, with different hashes.
    

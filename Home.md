This wiki contains information useful to the development of puzztool.  Tips and tricks follow below:

## Making a change
1. Fork the repository
2. Make your changes in a branch on your fork
3. Submit a pull request from that branch to beckbria/puzztool

## Useful remotes
You often want to get the latest changes from master but push to your fork.  To do that, create remotes:
1. ``git remote set-url origin https://github.com/puzztool/puzztool.git``
2. ``git remote set-url <yourname> https://github.com/<yourname>/puzztool.git``
This allows you to do ``git pull`` to get the latest changes while doing ``git push <yourname> <branchname>`` to push your changes to the server

## Ignoring local changes to a file
If a file should never be uploaded to git, put it in .gitignore.  

There may be files in the repository (such as IDE settings for editors like VSCode) where it's useful to have global defaults checked into the repository, but also useful to make local changes you don't want to check in.  To avoid accidentally checking in such changes, run

``git update-index --assume-unchanged .vscode/launch.json``

Or replace launch.json with your desired file.

## Developing against local changes to puzzle-lib (or other NPM dependencies)
Dependencies in NPM modules must be checked in and pushed to those projects before they can go live in this project (the frontend).  You can write code against your changes before the NPM package is pushed, however:
1. cd to the directory of the project with the dependency (puzztool)
2. Run ``npm link /path/to/puzzle-lib/root/directory`` (or replace puzzle-lib with the dependency you're altering)

## Integrating PR Feedback
To amend a commit:
1. Make your changes 
2. ``git commit --amend``
3. ``git push -f <remote> <branch>``

To locally squash your changes prior to submitting:
1. ``git fetch --all``
2. ``git rebase -i origin/master``
3. ``git push -f <remote> <branch>``

## Updating the version number
npm version <major/minor/patch> -m "%s release"
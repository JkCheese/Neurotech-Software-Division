# Spring 2026 Neurotech Software Division

## Initial Setup

### Installation
If you do not have an IDE installed on your computer, be sure to get that done first. We recommend VSCode as it's the flagship IDE and simple to learn if you are a beginner.

Once you have your IDE installed, make sure to [install Git](https://git-scm.com/install/) on your system.

Finally, make sure you have [Python installed](https://www.python.org/downloads/). Make sure it is added to your PATH.

### Connect your local to the remote repository
We first recommend that you create a projects directory in your file system in which you will have all your projects stored in their own subfolders.

For example...
- On Windows: `C:\Users\Username\Projects` and `C:\Users\Username\Projects\Neurotech-Software`
- On MacOS:

Then, open a terminal and change your directory to wherever you will work on Neurotech... `cd C:\Users\Username\Projects\Neurotech-Software`

...and then clone the repo with `git clone https://github.com/JkCheese/Neurotech-Software-Division.git`.

## Working with the repo

Before starting to write new code, create files, or change anything that might affect your teammates' work, pull everything that is currently in the `main` branch with
```
git switch main
git pull
```

Never push your code directly to `main`, as it will affect other teammates' workflows and create unnecessary merging errors. Instead, create and switch into your own branch using `git switch -c branch-name`.

Add all of your changes, commit them, then push to your respective branch:
```
git add .
git commit -m "descriptive commit message"
git push -u origin branch-name
```


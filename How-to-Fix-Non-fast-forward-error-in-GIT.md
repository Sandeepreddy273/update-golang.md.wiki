# GIT Issues

## 1. Non fast forward error in GIT
### Error reason? 

 When 2 developers working on same repository and committed the changes but did not pushed the changes into remote repository.

Solution 1: Through Terminal 

git pull --rebase origin main —> It fixes the error through terminal

We may get merge conflict, resolve the changes then commit them & push into remote repository.

 
Solution: 2: Through Eclipse

### Note: These are manual option in the Eclipse IDE

a. Fetch from upstream option
b. Now perform rebase option >> select interactive rebase>>we will get conflicts>> resolve them & continue rebase option

## 2. How do update or sync a forked repository on GitHub?

Scenario : 
I forked a project and applied few fixes and created a pull request which was accepted. A few days later, another change was made by another contributor. So my fork doesn't contain that new changes(contributor changes).

Solution : 

1. In your local clone of your forked repository, you can add the original GitHub repository as a "remote". 
2. You can fetch all the branches from that upstream repository, and rebase your work to continue working on the upstream version.

# Add the remote, call it "upstream":

`git remote add upstream https://github.com/whoever/whatever.git` copy the URL from the GITHub

# Fetch all the branches of that remote into remote-tracking branches

`git fetch upstream`

# Make sure that you're on your main branch:

`git checkout main`

`git rebase upstream/main`

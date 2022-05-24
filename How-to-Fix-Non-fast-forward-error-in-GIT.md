# Non fast forward error in GIT

## # Error reason? 

 When 2 developers working on same repository and committed the changes but did not pushed the changes into remote repository.

Solution 1: Through Terminal 

git pull --rebase origin <main> —> It fixes the error through terminal

We may get merge conflict, resolve the changes then commit them & push into remote repository.

 
Solution: 2: Through Eclipse

### Note: These are manual option in the Eclipse IDE

a. Fetch from upstream option
b. Now perform rebase option >> select interactive rebase>>we will get conflicts>> resolve them & continue rebase option

Prerequisites: https://www.postgresql.org/download/windows/ get and install!

Welcome to the GenericSpringboot wiki!

We will be working on branches :)  Branches are like different version of the same repository... 

In our previous project we just had one branch - master. We commited our changes there, and everything was on it.
This time we will not commit to master... instead we will work on branch. Branches are more or less separate from each other! If you wanted to move changes between them you will have to manually decide how to merge conflicting changes (conflicting change = if we modify the same line (in terms of line number) in the same file (in terms of filename) on two different branches). We won't do that in this repository :)

What we want to achive?

We will have a master branch - with a stub project (something that just starts up and runs database... and that is all!)
If we want to start a new project we will create a branch from master (Let's say we create branch warehouse. It will contain all the files which were in master branch at the moment of creation. Later we can modify all we have in branch warehouse without actually modifying branch master and vice versa)

### How to create new branch project?

1. Open project page: https://github.com/Moszee/GenericSpringboot
2. on left side, just above list of files there is a select titled: "branch:master", press it
3. you will have a textfield there, and a list of branches. Enter new branch name (it has to be unique)
4. New option will appear: Create branch: ${chosen_branch_name} from master. Press it. New branch is created :)

In order to use new branch:

1. Open GIT Bash (from start menu)
2. Enter project working directory: use command: cd path\to\project
3. Make sure you have commited all the changes or reverted changes you won't need. Use command: git status
4. checkout desired branch. Use commands: <br />
          git fetch <br />
          git checkout ${chosen_branch_name}
5. Run application, work, commit, and have fun!
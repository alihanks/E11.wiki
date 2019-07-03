# Using Git
For this class, you will be working in groups on software development projects involving data acquisition and data analysis. Group work of this nature will be done using a shared git repository that everybody can access and that you and your partners can use to collaborate. To get familiar with git and gitHub, you should work through the [Version Control with Git](http://swcarpentry.github.io/git-novice/) lessons and exercises found through Software Carpentry. Specifically, you will be expected to be comfortable with the concepts discussed in lessons 1-9, and these key points:
1. [Automated Version Control](http://swcarpentry.github.io/git-novice/01-basics/index.html)
   * Version control is like an unlimited ‘undo’.
   * Version control also allows many people to work in parallel.
2. [Setting up Git](http://swcarpentry.github.io/git-novice/02-setup/index.html)
   * Use `git config` with the `--global` option to configure a user name, email address, editor, and other preferences once per machine.
   * NOTE: most of what you gain from this lesson is covered in our discussion of how to install Git
3. [Creating a respository](http://swcarpentry.github.io/git-novice/03-create/index.html)
   * `git init` initializes a repository.
   * Git stores all of its repository data in the `.git` directory.
4. [Tracking changes](http://swcarpentry.github.io/git-novice/04-changes/index.html)
   * `git status` shows the status of a repository.
   * Files can be stored in a project’s working directory (which users see), the staging area (where the next commit is being built up) and the local repository (where commits are permanently recorded).
   * `git add` puts files in the staging area.
   * `git commit` saves the staged content as a new commit in the local repository.
   * **Write a commit message that accurately describes your changes.**
5. [Exploring History](http://swcarpentry.github.io/git-novice/05-history/index.html)
   * `git diff` displays differences between commits.
   * `git checkout` recovers old versions of files.
6. [Ignoring things](http://swcarpentry.github.io/git-novice/06-ignore/index.html)
   * The `.gitignore` file tells Git what files to ignore.
7. [Remotes in GitHub](http://swcarpentry.github.io/git-novice/07-github/index.html)
   * A local Git repository can be connected to one or more remote repositories.
   * Use the HTTPS protocol to connect to remote repositories until you have learned how to set up SSH.
   * `git push` copies changes from a local repository to a remote repository.
   * `git pull` copies changes from a remote repository to a local repository.
8. [Collaborating](http://swcarpentry.github.io/git-novice/08-collab/index.html)
   * `git clone` copies a remote repository to create a local repository with a remote called `origin` automatically set up.
9. [Conflicts](http://swcarpentry.github.io/git-novice/09-conflict/index.html)
   * Conflicts occur when two or more people change the same lines of the same file.
   * The version control system does not allow people to overwrite each other’s changes blindly, but highlights conflicts so that they can be resolved.

I have highlighted the key takeaways from these lessons, but unless you would feel comfortable explaining to somebody new to git what these key points are actually getting at and provide examples, I would encourage you to work through the full lesson. You will not be tested on this information, but it will come up frequently during the course of your work for this course. Git is a powerful tool when used correctly, but it can be difficult to master, and one can easily find themselves struggling to make git work for them if they do not approach it with a healthy respect for the need to take the appropriate set of steps for what is trying to be accomplished. For this reason, it is not enough to simply use git and GitHub, but also to establish a procedure for how we use these tools collaboratively - a [workflow](https://en.wikipedia.org/wiki/Workflow). 


## Branches and Workflow
When using any version control tool, a major component of making that tool work optimally is establishing a structure to how you and your collaborators will maintain and connect your work through your shared central repository. The main issue with any collaboration like this is how to appropriately combined changes made to a project (document, codebase, etc.) by multiple parties. When using git, [Branching](https://git-scm.com/book/en/v1/Git-Branching) provides the basis for how we establish our workflow. We will be using what is called the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow), which facilitates seamless integration of new features to a codebase in a collaborative way - allowing discussion of changes and updates to code prior to acceptance of those changes - and the easiest path to keeping your local repository from getting out of line with the central repository in difficult to resolve ways.

You should read through the full discussion of git branches and the workflow tutorial linked above, but I will highlight the major steps here.
1. When beginning a new development project, for an existing repository, first create a _feature branch_, that is a branch dedicated to the development of the specific addition to the repository you are working on.
   * First create your feature branch locally (replacing `<my-feature>` with the appropriate feature/project name). 
```
git checkout -b <my-feature>
```
   * You can work for some time with your new feature as a local branch only, adding and committing changes locally.
```
git add <some-file>
git commit -m "<your comment>"
```
   * At some point, you should push that branch to the central repository (on GitHub in our case) to share with your team and your instructors. NOTE: subsequent pushes of additional changes can be done without specifying the remote branch.
```
git push -u origin <my-feature>
```
   * Once you are ready to merge your feature into the `master` branch, or to get feedback from collaborators about how to finalize your work, you should [create a pull request](https://help.github.com/en/articles/creating-a-pull-request) through GitHub. 
   * You can get feedback and continue to make additional changes that you `commit` and `push` to your feature branch prior to the pull request being accepted and merged into `master`.
   * Once a pull request has been accepted and merged into `master` several things should happen. The person that accepted the request should alert all developers that the `master` branch has been updated so that they can update their local repositories accordingly.
   * This applies to you as well. Even though you made these changes on your feature branch and created the pull request, your master branch will be behind like everybody else's. Once your pull request has been accepted, you will need to get your local `master` branch up-to-date
```
git checkout master
git pull
```
   * NOTE: there are other ways to do this that you will see come up a lot, such as simply merging your feature branch into your local master branch, but this will get your master branch out of sync with the central repository master branch, requiring you to rebase to get things back in line, and can get tedious. We strongly recommend that you **do not** update your local master in any way other than pulling from the central repository, and do all development on feature branches.
   * You should delete the feature branch once it has been fully merged into `master`, as you no longer need it.
```
git branch -d <my-feature>
```
   * NOTE: It is also critical that you keep your local repository up-to-date. When others make pull requests that get merged into the central master branch, you should do a fresh git pull and merge those changes into any feature branches you are working on. The first two steps here should look familiar, you need to do these first because your local master branch will be behind, and you need to get it up-to-date first before updating your feature branch.
```
git checkout master
git pull
git checkout <my-feature>
git merge master
```

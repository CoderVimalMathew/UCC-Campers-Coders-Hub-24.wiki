
# GitHub
GitHub is a platform where developers can work together on code and projects. It uses a tool called Git to keep track of changes, so we can see what was      updated, work on different parts, and combine changes easily. People use GitHub to share their code, fix issues, and improve projects. It’s great for both public and private projects, and we can also use it to show our coding skills or create a portfolio.


# Git
Git is a tool that helps to track changes in our code, making it easy to manage and collaborate on projects. It allow us to save different versions of our code, go back to previous versions if needed, and see who made changes and why. It’s especially useful when working with a team, as everyone can work on the same project without overwriting each other’s work. Git keeps everything organized and makes coding collaboration smooth.


# Websites
GitHub                   : https://github.com

Bash (Command Line)      : https://git-scm.com/downloads

Documentation            : https://git-scm.com/doc
## ## 


# Phases of VC
Phases of Version Control Process

Working Directory (or Working Tree): This is where you actively modify your files.

Staging Area (or Index): Before committing changes, you need to stage them. This area acts as a buffer

Commit State( or Repository): Once the files are staged, we can commit them. This will creates the snapshot of the files in the repository


# Configuration 

* git config –global user.name “[name]”
* git config –global user.email “[email address]”

1.Setup your name

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/config1.png)

2.Setup your email

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/config-gmail.png)

_After configuration, Git bash :_


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/after-config.png)


# Upload into remote 
_How to Upload Local Code to a Remote Git Repository_
_Upload the local code changes to a remote git repository by saving updates_

**Steps**
* Creates a new Git repository to track changes in the project files

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide-9.png)

* Preparing(staging) the File for Save and Adding it to the Git Repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide10_img5.png)

* Saving the Changes to the Git Repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide11_img6.png)

.git file will be created

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide12_img7.png)

* Create/Login to the GitHub

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide13_img8.png)

* Create a new remote repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide14_img9.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide15_img10.png)


* Linking Local Project to a Remote Repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide16_img11.png)

* Uploading  Local Changes to the Remote Repository On The Master Branch

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide17_img12.png)

 * Visible at GitHub as remote repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide18_img13.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide19_img15.png)

# Cloning
_Copy (clone) an Existing Repository to Local Machine_
_Copying an existing repository from remote server to create a local copy._

**Steps**
URL of the repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide21_img16.png)

* Creating Local Copy of a Remote Repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide22_img17.png)

* Remote repository is cloned in the local machine

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide23_img19.png)

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide23_img18.png)


* Status of the copied(cloned) repository

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide24_img20.png)

# Branching
_Creating a New Version for Different Changes_

**_Git branch commands_**
_git branch command is used to create, list, or delete branches in your Git repository._

**Steps**
*  List the git branches

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide27_img21.png)

*  Create a new branch

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide28_img22.png)

*  List branches

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide27_img21.png)

* Switching into new branch

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide28_img22.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide29_img23.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide30_img24.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide30_img25.png)

*  Modifying the statements in the file

![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide31_img26.png)


![](https://github.com/CoderVimalMathew/coolcodes/blob/main/git/images/slide31_img27.png)

* Checking the current status of the git repository using git status

* Preparing the Modified File for Saving
*  Staging the file for saving

* Saving Changes with a Message to Describe the Update

* Uploading the New Branch to the Remote Repository
  Branch added in the remote repository

* Checking the current branch
*  Switching the branch into master
*  Merge the changes to the master branch
   Merging Branch into the Master Branch with the Message
* Uploading Merged Changes to the master branch of the Remote Repository

Changes are updated in the remote repository

Changes updated in the local repository

# Pull Command
_Fetch(brings) and Combine changes from a  remote repository into current branch_
_We use pull command for this fetching and integrating_

**Steps**

* Setting the directory locally

* Clone(copying) an existing project from the git repository into the local repository.

* Navigate into the cloned directory.

* Create a new branch

* Switch into the new branch
_git checkout  can also be used for switching._


* Making changes to the file

* Preparing(staging) the changes for Saving

* Saving(commit) the Changes

*  Uploading(pushing) the Changes to the remote repository(Push the new branch into the remote repository(GitHub Repo))

_"origin" refers to the default name for the remote repository where the repository is hosted_


Branch will be visible on the Remote Repository

_ Suppose someone made changes to the master branch on the remote repository, and we wanted to incorporate those changes into our branch1._

 _In this case we can use **pull command** to fetch the latest changes from the master branch_

Steps

* Updating the master branch in the remote repository

* Make sure we are in the new branch

* Fetch the latest changes from remote repository .

This command will fetch the latest changes from the master branch and merge them into the current branch (here: branch1).

Changes are reflected from the Master branch(on remote repository)
                 to the New branch(branch1)


* Pushing the changes to the new branch in the remote repository

Changes are reflected in the remote repository

# Pull Request(PR)
_An alternative approach for Merging the changes_

_If there is a change in the new branch(branch1) and we needed to merge the changes to the master branch_

Changes in the new branch

**Steps**
* Create pull request to merge the new branch into the master branch






.








.

* Give the description of the push command(optional)





.











.






.

*  Click the merge the pull request










.






.

*  Click on confirm merge










.






.
Pull request merged successfully










.






.

Changes are updated in the new branch
_We can also use the git commands for staging and saving  the changes instead of doing manually in the GitHub_





.

_There is no specific Git command for directly merging a pull request. A pull request (PR) is a feature provided by Git hosting platforms like GitHub. It's not part of the core Git command-line functionality but rather a workflow enabled by these platforms_
_Saving the changes by using command:_


**Using Git commands for staging and saving the changes**
**Steps**
* Uploading(pushing) the Changes to the remote repository(Push the new branch into the remote repository(GitHub Repo))

Finally, after merging the changes from master into branch1, push(upload) the updated branch back to the remote repository.

# Quick Overview

### Basic Git Commands
_Git commands are used to manage and track changes in our project’s codebase._
_Common commands include :_
   * git init: Initializes a new Git repository.
* git clone: Copies an existing repository to our local machine.
* git add: Stages changes to be committed.
* git commit -m “ ”: Saves staged changes with a descriptive message.
* git push: Sends local commits to a remote repository.
* git pull: Fetches and merges changes from a remote repository.
* git status: Shows the current state of the working directory.


### Git Branching
_The git branch command in Git is used to manage branches in a repository. It allow us to create, list, rename, or delete branches. Branches are separate lines of development, enabling us to work on new features or bug fixes independently of the main code._


1. Create and Delete

   * git branch (list all branches)
   * git branch <branch_name> (create a new branch)
   * git branch -d <branch_name> (delete a branch)


2. Checkout
Switches to a different branch or creates a new one and switches to it.
   * git checkout <branch_name> (switch to an existing branch)
   * git checkout -b <new_branch_name> (create a new branch and switch to it)

3. Merge
Merges the changes from one branch into the current branch.
   * git merge <branch_name> (merge the specified branch into the current branch)

4. Rebase
Reapplies commits from the current branch on top of another base branch, maintaining a linear history.
   * git rebase <branch_name> (rebase the current branch onto another branch)

5. Rename
Renames the current or specified branch.
   * git branch -m <new_branch_name> (rename the current branch)
   * git branch -m <old_name> <new_name> (rename a specific branch)


6. Push
Sends the local commit into a remote repository.
   * git push origin <branch_name>
7. Pull
Fetches and merges changes from the remote branch to the local branch.
   * git pull origin <branch_name>
8. List
Lists all branches, both local and remote.
   * git branch -a

# Conclusion

_GitHub is a platform that helps developers store, share, and collaborate on code. It works with Git, a version control system, allowing multiple people to work on a project at the same time, track changes, and keep a history of their work. GitHub also makes it easy to showcase projects, contribute to open-source work, and manage software development tasks in one place. Think of it as a social network for coding and project management._


Thank you
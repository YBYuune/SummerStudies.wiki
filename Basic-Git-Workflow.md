# Using GitHub Desktop

### Contents
#### GitHub Desktop
1. [[Initial Setup|Basic-git-work-flow#initial-setup]]
2. [[Tracking and Committing|Basic-git-work-flow#tracking-and-committing]]
3. [[Discarding Changes|Basic-git-work-flow#discarding-changes]]
4. [[Reverting a Commit|Basic-git-work-flow#reverting-a-commit]]
5. [[Creating a Branch for your work|Basic-git-work-flow#creating-a-branch-for-your-work]]
6. [[Switching between Branches|Basic-git-work-flow#switching-between-branches]]

#### Command Line Interface (CLI)
1. [[Initial Setup|Basic-git-work-flow#initial-setup-1]]

***
## Initial Setup
Install GitHub Desktop: https://desktop.github.com/

Then login. After logging in, you'll want to set up your name and email address. This is so that people know who made what commits.

You should now see a screen like this: \
![GitHubDesktop Home](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/0GitHubHome.png)


Click on `Clone a repository` to download the git repo. You should see a list of your repositories under the **GitHub.com** tab. \
![Cloning a repository](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/1Cloning.png)


Click which repo you want to clone to your computer and choose a **Local path** near the bottom of the dialog.

*Cloning a repository refers to copying a repo to a specific file location. This creates a link to the repository, that allows you to add and save changes.*

***
## Tracking and Committing
*Similar to saving a file, a commit is a change to one or more files in your branch. Git assigns each commit a unique ID, called a SHA or hash, that tracks:*
* *The specific changes*
* *When the changes were made*
* *Who created the changes*

*When you make a commit, you must include a commit message that briefly describes the changes. You can also add a co-author on any commits you collaborate on. Commits will be created for the branch that is currently selected.*

Any file that is new will be displayed with a green `+`. \
![Tracking a file](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/2Tracking.png)

A commit in git is like bundling a package. You put all the changes you want to include in the package, and then give it a message. That bundling of changes is called `staging`. With the desktop client, it means selecting the files you want to include in the commit with a checkmark. Then you'll give is a Summary and you'll be able to commit to master. \
![Committing changes](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/3Committing.png)

Unlike SVN, git is not constantly synced with remote repos. This means that you can locally make a bunch of commits, and then update the remote repo all at once. This is called `pushing`. You'll be able to see all the local commits that have yet to be pushed in the bottom left corner of the client. \
![Pushing commits](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/4Pushing.png)

***
## Discarding Changes
You can discard all the uncommitted changes in one file, a range of files, or discard all changes in all files since the last commit.

1. In the list of changed files, select the files where you want to discard the changes since the last commit. To select multiple files, click `shift` and click on the range of files you want to discard changes from. \
![Selecting changes to discard](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/12SelectDiscard.png)

2. Click **Discard Changes** or **Discard Selected Changes** to discard changes to one or more files, or **Discard All Changes** to discard changes to all files since the last commit. \
![Discarding changes](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/13DiscardChanges.png)

3. To confirm the changes, review the files affected and click **Discard Changes**. \
![Changes to discard](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/14DiscardConfirm.png)

*The changes you discarded are saved in a file in the Recycle Bin and you can recover them until it is emptied.*

***
## Reverting a Commit
You can revert a commit to undo the last saved work on your branch.
When you revert to a previous commit, the revert is also a commit. The original commit also remains in the repository's history.

*When you revert multiple commits, it's best to revert in order from newest to oldest. If you erevert commits in a different order, you may see merge conflicts.*

1. Click **History** \
![Viewing History](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/15HistoryTab.png)

2. In the commit history list, click the commit you'd like to revert. \
![Selecting commit to revert to](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/16CommitHistory.png)

3. Right-click the commit and click **Revert This Commit** \
![Reverting to the commit](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/17CommitRevert.png)

***
## Creating a Branch for your work
*The first new branch you create will be based on the default banch, which is usually `master`. If you have more than one branch, you will be given a choice to base the new branch on the currently checked out branch or the default branch. Branches hold all changes made. This means that if you make changes to code while in a branch, and then you checkout to master, those changes will be reverted and you will see the current state of master branch (including any changes you made to master specifically).*

1. If you want to experiment and add changes, you should create a branch. At the top of GitHub Desktop, switch to the branch you want to base the new branch on by clicking the **Current Branch** button and choosing it from the list. \
![Click on the base branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/5ClickBranch.png)

2. Click **New Branch**. \
![Click new branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/6NewBranch.png)

3. Under **Name**, type the name of the new branch. \
![Type name of branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/7NameBranch.png)

4. Select either the current branch, or the default branch (usually master) to base the new branch on. \
![Select branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/8ChooseBranch.png)

5. Click **Create Branch**. \
![Create Branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/9CreateBranchSubmit.png)

***
## Switching between Branches
You can view and make commits to any of your repository's branches.

1. At the top of the app, click **Current Branch**. \
![Create Branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/10CurrentBranchMenu.png)

2. In the list of branches, click the branch you want to switch to. \
![Create Branch](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/11ClickBranch.png)


Some information was adopted from this link: \
https://help.github.com/desktop/guides/contributing-to-projects/

***

# Using Command Line Interface (CLI)
## Initial setup
Configure git so that your commits will have a name attached to them

    git config --global user.name "Sam Smith"
    git config --global user.email sam@example.com

Then you'll want to navigate to the folder you want to make your local git repo. You can either do this in Windows Explorer or through the CLI. If using Windows Explorer, Shift+RightClick and select 



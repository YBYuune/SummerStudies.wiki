# Using GitHub Desktop
### Initial setup
Install GitHub Desktop: https://desktop.github.com/

Then login. After logging in, you'll want to set up your name and email address. This is so that people know who made what commits.

You should now see a screen like this: \
![GitHubDesktop Home](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/0GitHubHome.png)


Click on `Clone a repository` to download the git repo. You should see a list of your repositories under the **GitHub.com** tab. \
![Cloning a repository](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/1Cloning.png)


Click which repo you want to clone to your computer and choose a **Local path** near the bottom of the dialog.

*Cloning a repository refers to copying a repo to a specific file location. This creates a link to the repository, that allows you to add and save changes.*

### Tracking and Committing
Any file that is new will be displayed with a green `+`. \
![Tracking a file](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/2Tracking.png)

A commit in git is like bundling a package. You put all the changes you want to include in the package, and then give it a message. That bundling of changes is called `staging`. With the desktop client, it means selecting the files you want to include in the commit with a checkmark. Then you'll give is a Summary and you'll be able to commit to master. \
![Committing changes](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/3Committing.png)

Unlike SVN, git is not constantly synced with remote repos. This means that you can locally make a bunch of commits, and then update the remote repo all at once. This is called `pushing`. You'll be able to see all the local commits that have yet to be pushed in the bottom left corner of the client. \
![Pushing commits](https://github.com/YBYuune/SummerStudies/wiki/images/workflow/4Pushing.png)

### Creating a branch for your work
*The first new branch you create will be based on the default banch, which is usually `master`. If you have more than one branch, you will be given a choice to base the new branch on the currently checked out branch or the default branch.*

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


# Using Command Line Interface (CLI)
## Initial setup
Configure git so that your commits will have a name attached to them

    git config --global user.name "Sam Smith"
    git config --global user.email sam@example.com

Then you'll want to navigate to the folder you want to make your local git repo. You can either do this in Windows Explorer or through the CLI. If using Windows Explorer, Shift+RightClick and select 



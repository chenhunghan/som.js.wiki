###### Please note: This page is written for developers who is willing to contribute to [som.js](https://github.com/chenhunghan/som.js) project.

### Prerequisites:
  * Check git installation by typing `git --version` in terminal. If you have not install git yet, go to <http://git-scm.com> and install the package.
  * Apply for a Github account
  * If you are not familiar with commands and workflows of git, take the free course on Udacity: ["How to Use Git and GitHub"](https://www.udacity.com/course/how-to-use-git-and-github--ud775). Useful!

### Start to Work with som.js:

* Clone som.js into your machine:
  * In terminal, type `git clone https://github.com/chenhunghan/som.js.git`. All files in the repository is now in your machine.

* Basic git commands for daily workflows
  1. Track the changes
    * `git add --all` staging all file in the repository, putting all files you have changed since last commit **on STAGE**, which means the edited files are **tracked** and **ready to be committed**. `git add --all` works the same as `git add . `, you could use either one to add all the changes.
    * **UNDO**: `git reset` will UNDO `git add` in case you make mistakes.
  2. Commit the changes
    * `git commit -m "some infos related this commit"` will **commit** all files **on STAGE** with the message you provide in the quotation, the message should indicate what you have done with these files.
    * **UNDO**:
       * If you find typos in the committed message, you should use `git commit --amend -m "corrected message"` to edit the commit infos without making a new commit.
       * If you want to add/remove some files or making some editing without making a new commit, you could simply type `git add --all` to stage the new changes and type `git commit --amend --no-edit`. This command will combine all the changes to the previous commit without making a new commit.

  3. Push changes to Github
     * `git push` push all committed changes to Github! There is no way to revert the remote push but you could revert to any commits if you find mistakes.

  4. Pull changes by other developers from Github
     * `git pull` will pull committed changes by other developers and compare those changes with your local version. You may need to resolve some conflicts before the merge. Don't worry, git will guide you through the merge process.

### Make a branch for new features or new experiments

  Making branches is a wonderful feature offer by git. You are freely to make new experiments on your code without effecting the stable master branch.
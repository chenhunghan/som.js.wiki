###### Please note: This page is written for developers who is willing to contribute to [som.js](https://github.com/chenhunghan/som.js) project.

### Prerequisites:
  * Check git installation by typing `git --version` in terminal. If you have not install git yet, go to <http://git-scm.com> and install the package.
  * Apply for a Github account
  * If you are not familiar with commands and workflows of git, take the free course on Udacity: ["How to Use Git and GitHub"](https://www.udacity.com/course/how-to-use-git-and-github--ud775). Useful!

### Start to Work with Git:

* Clone som.js into your machine:
  * In terminal, type `git clone https://github.com/chenhunghan/som.js.git`. All files in the repository is now in your machine.

* Basic git commands for daily workflows
  1. Track the changes (put them on stage)
    * `git add --all` staging all file in the repository, putting all files you have changed since last commit **on STAGE**, which means the edited files are **tracked** and **ready to be committed**.
    * UNDO: `git reset` will UNDO `git add --all` in case you make mistakes.
  2. Commit the staged changes
    * `git commit -m "some infos related this commit"` will **commit** all files **on STAGE** with the message you provide in the quotation, the message should indicate what you have done with these files.
  3. Push the commits to remote server
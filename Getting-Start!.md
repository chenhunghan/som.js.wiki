###### Please note: This page is written for developers who is willing to contribute to [som.js](https://github.com/chenhunghan/som.js) project by **git**.

### Prerequisites:
  * Check the installation of git by typing `git --version` in terminal. If you have not install git yet, go to <http://git-scm.com> and install the package.
  * Apply for a Github account
  * If you are not familiar with commands and workflows of git, take the free ["How to Use Git and GitHub"](https://www.udacity.com/course/how-to-use-git-and-github--ud775) course on Udacity. Super inserting and useful!

### Start to work with the code:

* Clone som.js on your machine:
  * In terminal, type `git clone https://github.com/chenhunghan/som.js.git`. All files in the repository is now in your personal computer.

* git commands when you have edited the repository and you want these changes
  1. to be tracked by git 
    * `git add --all` staging all file in the repository, putting all files you have changed since last commit **on STAGE**, which means the edited files are **ready to be committed**.
    * `git commit -m "some infos related this commit"` commit all files **on STAGE** with the message, the message should indicate what you have done with these files.
  2. push to remote server
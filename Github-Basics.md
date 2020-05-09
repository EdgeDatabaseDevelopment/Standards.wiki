# How does Github work?

Github is a very popular version control system used by countless developers. It not only provides a place to store code but also to manage projects, automate testing among a variety of other features. This Wiki page will go over the basic commands to get started using Github.

Shown here is a diagram displaying the overall workflow of Github. The commands shown in this diagram are explained in this document.
![](https://i.redd.it/nm1w0gnf2zh11.png) 

To begin, lets establish the following:

Repository: This is where the code is stored. As you can see in the diagram, there are two repos in the Github workflow:

Local Repository: This is a repository of the code that is stored on your local machine. 
Remote Repository: This is the repository of the code that is stored on the Github servers. 

_Why do you need two repos?_

Well, this is because the local repository allows you to have the full functionality of GitHub commits, reverting, tagging, etc. while offline. While the remote repository allows you too easily collaborate with a countless number of contributors on the same project.

## Commands

### _git clone_

* Usage in terminal: git clone
* It's important to note that you only have to
* What does git clone do?
* First, it "pulls" the repository from Github and creates a local repository on your machine.
* Then, it performs a "checkout" which, similar to a library book, checkouts the code from the new repository and puts it in the "working files" area such as a Netbeans Project or Android Studio project folder.

### _git pull_

* Usage in terminal: git pull
* Very similar to git clone, however, this is what you use after using git clone.
* If any changes are made in the remote repository, they won’t automatically sync with the local repository. You have to manually tell github to pull from the remote repository, which is where this comes in.
* “Pull” updates files in your local repository and your “Working files” area
* IMPORTANT: If there are two different versions of the same file, such as you edited User.java in your “Working files” or local repository and someone also edited User.java and pushed their version to remote, this will create what are called “Conflicts.”
* Conflicts will cause pull to fail, and since Github doesn’t know which parts of which files to keep, it will ask and you will have to manually go through each file and decide what to keep.
This will WASTE A LOT OF TIME, which is why communication and proper Github practices are important so no one in the development team will step over one another.

### _git add_

* Usage in terminal: git add <new file>
* Alternate usage: git add -a (adds all changes/new files to stage area)
* If you create a new file in your “Working files” area or change the code in an existing file, github will NOT * automatically push those changes to the local/remote repo
* Instead, you have to tell Github exactly what you want to commit using this command. 
* If you do git add <new file> it will put the specified file in the “Stage” area
* If you do git add -a, it will automatically take all of the changes and put them in the “Stage” area
* Going in the “Stage” area means that it’s set to be added to the local repository when you commit (explained next)

### _git commit_

* Usage if you added files to your “Stage” area:
* Usage in terminal: git commit <new file name>
* If you made changes in your “working files” area:
* Alternate usage: git commit -a
* “-a” automatically stages changes in your fies and then commits to your local repository
* You will probably end up using -a most of the time, but it’s important to know other variants as well
* This pushes all of your changes to your local repository, setting the stage to push it to the remote repository.
* Adding a commit message:
* It’s ESSENTIAL you add a commit message, which leaves a message on that file in the remote repository of the changes you made. 
* To add a commit message, you add the “-m” tag as shown:
* Git commit -a -m “message”
* Usually if you don’t supply the -m, your editor will ask for one.
* Messages MUST be descriptive of what you fixed. Examples include:
* Git commit -a -m “Fixed bug #24673”
* Git commit -a -m “Added user attributes name, email”
* Git commit -a -m “Added new function to return results of test”

### _git push_

* Usage in terminal: git push 
* This will push all changes committed to your local repository with “git commit” to the remote repository
* IMPORTANT: If you haven’t done the git pull command and haven’t downloaded the latest changes, it will fail and ask you to pull the most recent changes before pushing to the remote. 

## Editing Guidelines

Learning how to use Github is an exciting and long learning endeavor. As more is learned about best practices, please update this document to reflect new findings.

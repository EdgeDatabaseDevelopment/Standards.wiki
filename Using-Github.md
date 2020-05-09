Learning how to use Github is an exciting and long learning endeavor. As more is learned about best practices, please update this document to reflect these finding.

**How does Github work?**

Github is a very popular version control system used by countless developers. It not only provides a place to store code but also to manage projects, automate testing among a variety of other features. This Wiki page will go over the basic commands to get started using Github.

Shown here is a diagram displaying the overall workflow of Github. The commands shown in this diagram are explained in this document.
![](https://i.redd.it/nm1w0gnf2zh11.png) 

To begin, lets establish the following:

Repository: This is where the code is stored. As you can see in the diagram, there are two repos in the Github workflow:

Local Repository: This is a repository of the code that is stored on your local machine. 
Remote Repository: This is the repository of the code that is stored on the Github servers. 

_Why do you need two repos?_

Well, this is because the local repository allows you to have the full functionality of GitHub commits, reverting, tagging, etc. while offline. While the remote repository allows you too easily collaborate with a countless number of contributors on the same project.

**Commands**

**_git clone_**

* Usage in terminal: git clone
* It's important to note that you only have to
* What does git clone do?
* First, it "pulls" the repository from Github and creates a local repository on your machine.
* Then, it performs a "checkout" which, similar to a library book, checkouts the code from the new repository and puts it in the "working files" area such as a Netbeans Project or Android Studio project folder.

**_git pull_**

**Setting up your Work Environment**

Now that we've established the basics, you're probably wondering: 
_How do I setup my workspace to work with our Github Repositories?_

That's a great question! 

To begin, you'll need the url's of the repositories 
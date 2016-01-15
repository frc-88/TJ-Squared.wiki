# Setup to Program at Home

All the software you need to be able to work on robot code at home is freely available online. This guide will help you to get everything set up so you can contribute code and make our robot awesome!

First, you will need to install Java and Eclipse, just like we did for the laptops we use when we work with the robot. You can follow the same steps to get everything installed. You can find them [here](https://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java).

Once that is all set, you will need to set up a GitHub account, if you don't already have one. This is fast and easy and you can do it from [the GitHub home page](https://github.com/).

You will need to be a member of our GitHub team in order to see the code for our current robot, which we keep in a private code repository until we are ready to reveal it. Let Mr. Nick know your GitHub user name and he'll add you to the team. You don't need to be a member of the GitHub team to be able to see the public code repositories from past years and from our training in the fall, so you can continue with these steps to learn how things work while you wait for your user to be added to the team.

Now that you have your own account on GitHub, you can start storing your code there. The easiest way to start is by copying another project, called "forking" in GitHub terms. If you go to the team's GitHub page [here](https://github.com/frc-88). You will see a list of our projects. Click on either the Training or Robot projects from this year.

This will take you to that projects page. In the upper right, you should see a button that says "Fork" with a funny symbol. Click on this button to create your own copy of the project. Once this is complete, you will automatically be taken to the project page for your copy of this project.

Now that you've created your own fork of our project, you will need to "pull" a copy of the project to your own computer so you can work on it. GitHub makes this easy by providing a quick way to copy the information you will need. In the information for the project you will see something that looks like a web site address. Next to it is a "Copy to Clipboard" button. Click that and the URI for the project will be copied for you. That's all you need to pull the code to your computer.

Start up Eclipse if it isn't running already. Accept the default workspace if it asks and then click File, Import. This will start an import wizard to help you through the process. Expand the "Git" item on the list of import sources and choose "Projects from Git" and click "Next". The next page will ask if you want to use an existing local repository or if you want to clone a URI. We want to clone the URI, which in non-technical terms means we want to make a copy of the code that is in the repository pointed to by the web site address we copied from GitHub. (Technically, we're really making a fork of your personal fork of our project). Choose Clone URI and click "Next".

Eclipse will now ask you for the URI. Sometimes it checks the clipboard and this field is already filled out for you. If it isn't, paste the URI into the URI field. Most of the other fields will automatically fill in. You will need to enter your GitHub username and password on this page as well, so that Eclipse can tell GitHub who you are when we push code back.

After clicking Next, you'll be brought to a page asking you to select a branch. It's usually best to select all of the branches shown so that you'll have them all if you need them. Early in the project's life we will probably only have a single "master" branch. Select that branch and click Next.

We're almost done! The next page asks where you want to store the project on your computer. You can just accept the default and click Next.

The next page asks how it should treat this project being imported. Select "Import existing Eclipse projects" and click Next.

Finally, we can accept the defaults on the last page and click "Finish".

Once you have done this, you should see this project in the list on the left in Eclipse. You can now begin working on the robot code.

When you are happy with your changes, you should save them and then right click your project in the list on the left in Eclipse. Select Team and then Commit. Write a meaningful comment describing the changes you made and then click "Commit and Push". This will save your changes to your local repository and also push them out to your fork on GitHub.

Once you are ready for your changes to be considered for inclusion in the real robot code, you will want to generate a pull request.


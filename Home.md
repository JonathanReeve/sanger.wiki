# Instructions for Contributors

1. Make yourself a GitHub account if you don't already have one. It's free. [Register here](https://github.com/join). Make sure you use a secure password. 
1. Make a working copy of the project, which is on [my GitHub repository](https://github.com/JonathanReeve/sanger). To do this, click the "fork" button at the top of the page. ![Fork](wiki/images/github-fork.jpg)
1. Download [GitHub for Windows](https://windows.github.com/). (Or [GitHub for MacOS](https://mac.github.com/).)
1. Install the app and log in to your GitHub account. 
1. Click `+`, and then select "clone." Select the "sanger" repository. Select the location you want to clone it to. (It doesn't really matter where.) Now you have a copy of the whole MSPP website, including all the documents, on your computer's hard drive. ![Clone](wiki/images/clone.jpg)
1. Click the "settings" icon on the top right, and click "Open In Explorer." Here you can see all the MSPP files. ![Explorer](wiki/images/open-in-explorer.jpg)
1. Make a *single* change to these files. For example, I'll open the README file in a text editor, and change the heading "New Features" to "New Features in Version 2.0."  
1. Once you have made a change, switch back to the GitHub app, and you'll see that now there is a section that says "Uncommitted changes." Click on the "show" button next to it. ![Commit](wiki/images/commit.jpg)
1. Describe you change in the first box that says "Summary." I'll enter "Specify version number for changelog," since that's the edit I made to the README file. If you removed parentheses from a document type, your summary would be "Remove parentheses from document type declaration." **If your change is a fix for an issue on GitHub, reference that issue by writing something like `fixes #22` if it fixes issue #22. This will automatically close that issue on GitHub when the commit is merged.** ![Commit Message](wiki/images/commit-message.jpg)
1. Optionally, provide a fuller description of your change in the box below. If your change is a minor change, this might not be necessary, but if it's a bigger change, you might want to describe your reasons for the change, or detail a few different changes you made. For my readme update, I wrote "Here, I'm updating the README file so that it is clear that the "new features" were actually features for version 2.0."
1. Click the "commit to master" button. This will register the commit. ![Fork](wiki/images/commit.jpg)
1. Make more changes, and after each change, describe and commit your change. 
1. Once you have a few commits, press the "sync" button in the top right. This will upload your changes to GitHub. ![Sync](wiki/images/sync.jpg)
1. Once you're satisfied with the changes you've made, go to the GitHub website for your fork (it should be at `http://github.com/<your-GitHub-user-name-here>/sanger`, and click "Pull Requests," then "Create a new Pull Request." This will request a merge between your fork and the master repository. ![Pull Request](wiki/images/pr.png)

#Instructions for Editors / Directors

##Making your Own Edits
Since you're a core editor, you can skip the process of forking and pull requesting, since you already know you'll accept the requests. Instead, you can make edits directory to the main repository. 

1. Submit pull requests for any changes you've made on your local copy or forks, so that the master repo is up to date. 
1. Now that the master copy is the same as your forks, you can safely delete your forks. First, right-click on the repository name in the left pane of GitHub for Windows, and click "remove." This deletes your local copy on your computer's hard drive. Next, go to GitHub and find your fork of the project. Navigate to "Settings" and click "Delete this repository." 
1. Now we can make a local copy of the master repository in GitHub for Windows. Click the `+` icon in the upper left, and you should see `sanger` listed among your repositories. (If you still have a fork, you should see it twice, once with a book icon, and again with a fork icon. Click the book icon to get the master repository.)
1. Make any edits you want to your local copy of the master repository. 
1. Follow steps 7-13 from "Instructions for Contributors" above to commit and sync your copy with the master repository. 
1. That's it! No pull requests or merges necessary, since the changes you make will directly affect the main repository at http://github.com/JonathanReeve/sanger. 

##Creating and Assigning Issues
1. If you see issues in the text(s) or software that need fixing, create new GitHub issues for them at https://github.com/JonathanReeve/sanger/issues/new. 
1. Label those issues as you see fit. If an issue is really important, attach the label "priority." 
1. Assign those issues to me (Jonathan Reeve) or to another collaborator. 

##Reviewing and Merging Pull Requests
1. Once a contributor has submitted a pull request with changes, head to the pull requests page at https://github.com/JonathanReeve/sanger/pulls. You should see the contributor's changes there. 
1. Review the changes by clicking the "Files changed" tab and looking at the differences between the old and new files. You can see a word-by-word differences view by clicking the icon that looks like a document, with the tooltip "Display the rich diff." 
1. If everything looks good, click the "merge" button on the Conversation tab to merge the changes. 

#Resources

 * [GitHub Guides](https://guides.github.com/) is a great set of tutorials for learning Git and GitHub. Check out the tutorial on [forking a repository](https://guides.github.com/activities/forking/). 
 * [Here's GitHub's tutorial](https://help.github.com/categories/bootcamp/). You can skip the section called "create a repo," since we already have a project repo. 
 * Git, and distributed version control in general, has a lot of terminology. [Here's a glossary of git terms from GitHub](https://help.github.com/articles/github-glossary/). 
 * Here's [an 11-minute video](https://www.youtube.com/watch?v=u12zHGRfiKU) tutorial for using GitHub for Windows. 
 * If you want to learn git on the command-line (the original tool, and much more powerful than the Windows app), try [this 15-minute interactive tutorial](https://try.github.io).

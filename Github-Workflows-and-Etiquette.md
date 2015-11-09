#If you have more knowledge of Git (the short version):

- Enter an issue in the repo for the problem you're about to address.  
- Fork the repo.  
- Create a new branch (if you believe it's warranted, or just work on the master branch).  
- Fix your problem
  - N.B. significant changes may indicate the need for a new CTS URN. Exactly when a new URN is required is ultimately the decision of the Perseus editorial board and if you are unsure [please check first](Questions-and-Decisions,-Asking-and-Reaching). Update from P4 to P5/Epidoc/CTS *does* require a new URN. 
  - If your change warrants a new URN:
    1. [reserve the new URN in the Catalog and update the tracking file](Assigning-and-Updating-URNs)!   
    2. change the filename to [reflect a new URN](Assigning-and-Updating-URNs) 

- Commit, referencing the issue you just addressed. Limit commit to a minimal set of files. Use the identifier of the textgroup, the work or the version if relevant at the start of the commit message : 
  - `(1294) Updated Textgroup informations` For Martial
  - `(1294.001) Added \_\_cts\_\_.xml` for De Spectaculis
  - `(1294.001.lat2) Updated to Epidoc` for the version
- Send a pull request for the commit that fixed the problem, again referencing the issue.  
- Once it's been accepted, close the issue with reference to the commit.   
- Keep checking your 'participating' notifications for future communication. 

#If you have little to no knowledge of Git (the long version):

I'm assuming, here, that you've already signed up for a Github account and username, or are able to do so. If you aren't already signed up, please sign up. 

## 1. Working on Git repos from the Desktop

###With a GUI

I (@srdee) recommend and have been using [SourceTree](https://www.sourcetreeapp.com/), so that's what I'd recommend for a GUI. It's available for both Mac and Windows. 

Choose whether you're going to start off using a Graphical User Interface (GUI), such as Github for Windows, Github for Mac, or SourceTree, or the command line. You can also use a combination. 

Once SourceTree is downloaded and installed, open it up. It'll guide you through steps to sync your SourceTree software with your Git account. 

In an internet browser, navigate to the Perseus repo you want to work on, for example, the canonical repository of Latin literature at [https://github.com/PerseusDL/canonical-latinLit](https://github.com/PerseusDL/canonical-latinLit). In the upper righthand corner of this page, you'll see a box that says "Fork". Click on it, and then select your personal account. Github will create a copy of the repository in your account. So if your username is "Perseus-editor", you'll end up with a copy of the repo at https://github.com/Perseus-editor/canonical-latinLit (this is currently an empty link, because there's no such user). 

After you've forked the repo, re-open or return to SourceTree on your Desktop. Click on File and then New/Clone. When the New/Clone window opens, click on the +New Repository button at the top, and then click on "Clone from URL". Copy URL of your copy of the repo into the Source URL field, for example https://github.com/Perseus-editor/canonical-latinLit. The Destination Path is where the repository will end up on your computer--feel free to modify the path so that the repository ends up in a convenient place, for example in a dedicated "Development" folder. When you're finished, click "Clone", and the repository should download to your computer. If all of these steps completed successfully, you're ready to proceed to step 2, editing a particular text. 

###From the command line

Follow [the instructions here to install Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

In an internet browser, navigate to the Perseus repo you want to work on, for example, the canonical repository of Latin literature at [https://github.com/PerseusDL/canonical-latinLit](https://github.com/PerseusDL/canonical-latinLit). In the upper righthand corner of this page, you'll see a box that says "Fork". Click on it, and then select your personal account. Github will create a copy of the repository in your account. So if your username is "Perseus-editor", you'll end up with a copy of the repo at https://github.com/Perseus-editor/canonical-latinLit (this is currently an empty link, because there's no such user). 

Open Terminal (on Mac) or the Command Prompt (on Windows or Linux), and type `git clone https://github.com/Perseus-editor/canonical-latinLit` (or whatever your username and repo combination are). 

Then navigate to the repo you just cloned via the command line, probably using a combination of `cd` and `ls` commands. For more help on this, see [the Github instructions for forking a repo](https://help.github.com/articles/fork-a-repo/). 

Once you're in the repo via the command line, type `git remote add upstream https://github.com/PerseusDL/canonical-latinLit.git` (or whatever Perseus repo you cloned). You can find the correct URL by navigating to the Perseus repo in a web browser, and then clicking on the "HTTPS clone URL" on the righthand side of the page. 

If all of these steps completely successfully, you're ready to proceed to step 2, editing a particular text. If you need more help, feel free to consult see [the Github instructions for forking a repo](https://help.github.com/articles/fork-a-repo/). 

## 2. Editing a particular text

If an issue in the Perseus repo already exists for the problem that you're going to resolve, great. If not, write one. For example, if you're working on PerseusDL/canonical-latinLit, feel free to navigate to https://github.com/PerseusDL/canonical-latinLit/issues and click on the green "New Issue" button to enter your issue.

### With the SourceTree and Github GUIs

Open up the text you want to work on in your text or XML editor of choice, for example Oxygen, and make your edits. Alternatively, make your edits programmatically. When you're done editing for the session, open up SourceTree, and navigate to the repo you're working on in SourceTree, by double-clicking on it from the New/Clone window. 

Under "unstaged files" you should see the files you changed. Drag and drop the ones you want to commit into the upper window. In the box at the bottom that says "Commit message", type the message that communicates the contents of the commit. Click "commit". At the top of the window, click "Push" and then click "OK". 

Open your copy of the repository in a web browser, for example https://github.com/Perseus-editor/canonical-latinLit. Click "Compare". You should see your changes. Click the green "Create pull request" button, and write a message describing your changes, making sure you copy the link to the issue you entered describing the problem. 

If you completely resolved the issue with your commit, feel free to go close the issue, citing the commit number that closed it. You can figure out this commit number by clicking on the clock near the top of the main page of the repo, that says a number and then "commits". For example, "*clock icon* 999 commits". If you click on that, you'll see a list of commits with their commit numbers. 


### From the command line

`git checkout -b BRANCH_NAME` (where branch name is whatever you want to call the branch for this set of edits)

Edit your files. 

When done:

`git checkout master`

`git pull upstream master`

`git checkout BRANCH_NAME`

`git rebase master`

## 3. Sending a pull request

After you've committed your changes to your own copy of the repo, you'll need to send a pull request to enter those changes in the Perseus repositories. Please see [the excellent Github instructions on pull requests](https://help.github.com/articles/using-pull-requests/) for help with this step.  Please make sure your pull request references the issue that sparked the edits. 

## 4. Keeping track of progress

Be sure you're following [procedures for tracking data](Tracking-Data), committing these changes, and sending pull requests for them as well. 

Also please be sure each commit references an issue that it's resolving, and each issue is closed with the number of the commit that closed it. 

## 5. Remaining in communication. 

Please check your notifications regularly. To do so, click on the small inbox icon in the upper righthand corner. Click on the word "Participating" in the lefthand sidebar to view and respond to those threads where you've been mentioned, especially those with a green "i" in a circle, because those are issues that are still open. 

## 6. Asking questions and getting help

For questions or problems about data, feel free to enter a Git issue in the repo you're editing. For example, if you're working on PerseusDL/canonical-latinLit, feel free to navigate to https://github.com/PerseusDL/canonical-latinLit/issues and click on the green "New Issue" button to enter your issue (but be sure there's not already an issue for the same problem!). 

For questions or problems about scripts or data conversion tools, feel free to enter a Git issue in this repo: https://github.com/PerseusDL/tei-conversion-tools/issues

For other questions and problems, see [Questions and Decisions, Asking and Reaching](Questions-and-Decisions,-Asking-and-Reaching).






Although not required, many collaborators use Sourcetree to manage the GitHub workflow.

Here are some setup tips and hints.

1. Install Sourcetree. https://www.sourcetreeapp.com and Skip any account linking during installation.
2. Once installed, go to Preferences -> Accounts -> Add. 
Enter your GitHub user name and email address and choose Host: GitHub, Auth Type: Basic, Protocol: HTTPS
3. Choose File -> New -> Clone from URL and use the source URL found on the repo page. 
![](/images/stwiki02.tiff)
The program will auto fill Destination Path and Name, so verify that those are what you want. In our example, we have created a Development directory in the user folder.
![](/images/stwiki03.tiff)
4. Once the clone is complete, Sourcetree will look something like this:
![](images/stwiki04.tiff)
If you check the Settings (upper right corner of window), you may verify that you are pointing to a remote repo:
Settings -> Remotes
![](images/stwiki05.tiff)
5. To work on a file, you will want to create a branch. In this example, let's fix a typographical error. So I create a branch named, "typo-fixes". 
My sample typo is the word θένα in Euripides, Iphigenia in Aulis 427. (This should read θέαν). I open the work in question (tlg0006.tlg018.perseus-grcX) and make the edit in a text editing application. 
6. Now in Sourcetree, the File status on the left hand side bar has a "1" next to it, reflecting the edits I just made. Click on File status to see this window:
![](/images/stwiki07.tiff)
Because this is one small change, Sourcetree shows us the before and after of the edits. Now we can commit the change.


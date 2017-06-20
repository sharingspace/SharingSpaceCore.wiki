### Github Workflow
These are general guidelines for standard workflow for Anyshare devs. 


1. Find a ticket in [sprintly](https://sprint.ly/tickets/) and create a branch for this issue, ie 
_git branch issue_543_. This way every branch can be tracked against a ticket.

2. Before commit, check your changes. Also do a "git pull" to make sure you are working on the latest files.

3. Please try and commit full solutions to an issue where possible. Partials solutions can be forgotten about.

4. After committing your changes to your local repo push them up to the main dev branch: 
     git push -u origin  issue_543

5. Logon on to GitHub and create a pull request (see below). We do not merge to either the main dev branch or prod branches ourselves, rather we give Alison the opportunity to review our changes before Alison merges.

6. Login to GitHub, navigate to the [massmosaic-L5](https://github.com/snipe/massmosaic-L5/) repo and you should see your newly pushed branch. Click "Compare & pull request"![](https://preview.ibb.co/mMtRoQ/Screen_Shot_2017_06_19_at_10_16_49_PM.png)

7. From the first pull-down, select the branch we want to create this pull request against. For devs this should always be "develop". ![](https://preview.ibb.co/i9gU8Q/Screen_Shot_2017_06_19_at_10_24_24_PM.png)

8. On the "Open pull request" page double check that you are:
* Creating this pull request against "develop"
* You see the text "Able to merge". If you don’t see this it will tell you that you have a merge conflict which can is usually caused when pushing out of date code. If you see a merge conflict, follow the instructions on GITHub to resolve it.

9. Once you have satisfied the above two requirements you are all good to "Create pull request".
 

### Useful Git tools 
[Git Tower]( https://www.git-tower.com/mac/), which is used by Alison and David, [Git Desktop](https://desktop.github.com/), [Git Kracken](https://www.gitkraken.com/), [Smart Git](http://www.syntevo.com/smartgit/), and [Source Tree](https://www.sourcetreeapp.com/). 

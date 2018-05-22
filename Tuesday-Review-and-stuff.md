This is always okay:

`       -- feature1`

      `/  \               `
`-*---*----*--*----------------------*---* master`

                 `\               /`

                  `* ----------- * feature2`


This is the traditional git conflict example
`
      ---------------------- feature1
     /                      \
----*------------------------*--------- master
        \               /
         * ----------- *  feature2
`


Is this what we did? Or did I forget a git add .? Is this not bad?

      --------------- feature 1
     /               \
----*-----------------*--------- master
 \               /
  * ----------- *  feature2


What I detailed in the review document and will do in a minute...


--------------*-----------------
  \                        /
   *----------------------*






Here's all the cool stuff you missed because you didn't come to the instructor led, onsite class last week!

https://github.com/cameronmcnz/git-morning/wiki/Cheat-Sheet


## Did you fork the repository? Clone it?

Remember the project named roshambo-js. Log into your own github account and fork this project if you like. Otherwise you can use the clone you made yesterday. You're probably best just to use the clone.

https://github.com/rawr-dragon/roshambo-js

Q: Why would you fork a repository and not clone it?

## Create branches

Create three new branches in your forked repository. 

git branch 

1. git branch feature-cameron
2. git branch fix1-cameron
3. git branch fix2-cameron

Q: Can you create branches on the cameronmcnz/roshambo-js repository?

## From yesterday: Need to clone the repository?

Just a review if you didn't do a clone yesterday.

Create a folder on your hard drive to host the cloned repository such as (We used a different folder yesterday):

`C:\_repositories\tuesday`

Right clicking on the tuesday folder in Windows Explorer gives you an option to Open Git Bash. Do that, and then use Git Bash to clone your forked repo.

`git clone https://github.com/cheeky-monkey/roshambo-js.git`

## Explore the app

Double click on the testScore.html file and open it in Chrome. Notice there's something wrong with it.

Open up the roshambo.html file in Chrome. There's a few problems there. You'll fix them.

## Move into your repository

After you have cloned the repository, move into it:

cd roshambo*

## Switch branches

List all of your branches:

`git show-branch --all`

Now check out your feature branch:

`git checkout feature-cameron`

Make sure you are on the feature branch after checking it out

`git branch`
`git status`


## Create your own results file

In the /results folder, you will find a file named result.js and cwm-result.js. Create your own file named yourname-result.js.

The current result.js file looks like this:

`function Result() {
	this.WIN  = "Win";
	this.LOSS = "Loss";
	this.TIE  = "Tie";
}`

Change Win Loss and Tie in your own yourname-result.js file to something more fun, like "You are a winner!" or "That is a nice tie". **Save the file.**

## Add commit push

add your new file to the index.

`git add .`

Make sure it's added to the index:

`git status`

commit your change and push it to your forked repository.

`git commit -m "result file added"`
`git push`

## Editing a file

Edit the roshambo.html file and have the script tag reference your newly created result.js file.

`<script src="results/cheeky-monkey-result.js"></script>`

The plurality gets switched around there, so be careful with the letter 's' on result/s.

**Save** your changes.

## Commit, push, etc...

Do the whole commit and push thing.

`git add .`
`git status`
`git commit -m "updated roshambo"`
`git push`
`git reflog`

Q: Why was there no merge conflict with the updated file?

## Merge onto master

To merge your code change onto master, you must first be on master, so switch to the master branch

`git checkout master`

`git status`

Now merge the feature branch into the master branch

`git merge feature-cameron`

Q: Why was this considered a 'fast forward merge?'
Q: Again, why was there no merge conflict with the updated file? How would you create one?

## Generate a conflict

The following steps will generate a conflict with the roshambo.html file.

### Switch back to the feature branch

`git checkout feature-cameron`

Change the script file in roshambo.html to the following:

`<script src="results/bad-result.js"></script>`

Add and commit the file.

`git add .`
`git commit -m "added bad script"`

### Switch to the master branch

`git checkout master`

Make sure you are on the master branch.

`git status`

Change the script file in roshambo.html to the following:

`<script src="results/result.js"></script>`

Add and commit the file.

`git add .`
`git commit -m "added bad script"`

Now merge the master branch with the feature-cameron branch. Which branch must you be on to merge the feature into master?

`git merge feature-cameron`

This should trigger a conflict and the merge will fail.

> $ git merge feature-add-results-cameron
> Auto-merging thegame/webroot/roshambo.html
> CONFLICT (content): Merge conflict in thegame/webroot/roshambo.html
> Automatic merge failed; fix conflicts and then commit the result.

Find out more about the merge conflict:

`git status`

## Fix the conflict

Open the roshambo.html file in Notepad++ and you will notice Git has described the conflict

----------------------------------------
<html>
<head>
**<<<<<<< HEAD**
<script src="results/good-result.js"></script>
=======
<script src="results/bad-result.js"></script>
**>>>>>>> feature-add-results-cameron**

<script src="javascript/score.js"></script>
<script src="javascript/gamesummary.js"></script>
<script src="javascript/gameservice.js"></script>

----------------------------------------

Choose which script you want to use. In fact, you should probably use one that works as neither of these do. 

Edit the roshambo.html file appropriately, save the file, add to the index and commit the change. Adding it to the index marks it as being successfully merged.

`git add .`

Before merging, check what the status says.

`git status`

Commit the changes and then push to the your Github repository.

## Delete the feature branch

Delete the branch after the merge

`git branch -D feature-cameron`

## Now fix some stuff

There are two items that need to be fixed:

1. a weird problem in testscore.html
2. two mistakes in roshambo.html

Use the two fix branches to fix these issues.
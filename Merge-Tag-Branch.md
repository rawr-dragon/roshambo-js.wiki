To leave a conflict mid-merge:

$ git merge --abort

To tag and list tags:

$ git tag -a v1.4 -m "my version 1.4"
$ git tag -l "v1.8.5*"

When I quickly did this i typed -l instead of -m. The -a is to 'annotate' the tag with extra data.

Here's the branch deletion tomfoolery:

$ git branch -d branch_name
$ git branch -D branch_name

$ git push -d <remote_name> <branch_name>
$ git branch -d <branch_name>

Look at the number of points attached to the first answer in StackOverflow. That one answer has more points than 99% of contributing members.

https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely


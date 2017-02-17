Welcome to the guide of how to get your HTML project to your git hub account!!

1.Open Terminal.![terminal](http://icons.iconarchive.com/icons/trysoda/soda-red/512/Terminal-icon.png)

2.Change the current working directory to your local project.

3.Initialize the local directory as a Git repository.

git init

4.Add the files in your new local repository. This stages them for the first commit.
git add.


 5.Add the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.

6.Commit the files that you've staged in your local repository.

git commit -m "First commit"
# Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.

7.Copy remote repository URL fieldAt the top of your GitHub repository's Quick Setup page, click to copy the remote repository URL.

8.In Terminal, add the URL for the remote repository where your local repository will be pushed.

git remote add origin remote repository URL
# Sets the new remote
git remote -v
# Verifies the new remote URL

9.Push the changes in your local repository to Git Hub.

git push origin master
# Pushes the changes in your local repository up to the remote repository you specified as the origin.

I hope that you have now been able to understand a bit more how you transfer your HTML project to your Git Hub account!!


For example for updating my code to git hub i followed these easy steps:

1. I saved it under index.html
2. Then I git commit -m "first code" index.html
3. git push -u origin master


  

 



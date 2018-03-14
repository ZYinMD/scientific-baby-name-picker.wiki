
## This is a guide for team members

### Principles:

1. The default branch of this repo is called "development". It's where everybody's code will merge into. It'll then be merged into master periodically.
2. Both the development and master branches are protected. Create your Pull Requests to the development branch.
3. The master branch is pipelined to Heroku.

### Initial Setup:
1. Clone the repo:


   ```
   git clone git@github.com:ZYinMD/scientific-baby-name-picker.git
   ```


2. Enter the repo:


   ```
   cd scientific-baby-name-picker
   ```


3. You'll see the default branch is shown as "development".


### Step-by-step workflow:
1.  Find an issue you want to work on, assign the issue to yourself.
2.  Go to terminal, update your local development branch.


   ```
   git checkout development
   ```



   ```
   git pull
   ```


3.  BEFORE ANY CODING, create and switch to a working branch:


   ```
   git checkout -b my-feature-branch-name
   ```


    Do not use spaces or apostrophes in your branch name.

4.  Start coding.
5.  From time to time, update your local development branch. It’s a good habit to do it often.


   ```
   git pull origin development:development
   ```


6.  Read the feedback of step 4, if it says "already up to date", skip to step 7. If it says some updates were pulled down, merge those updates into your working branch:


   ```
   git merge development
   ```


7.  Read the feedback of step 5, if it doesn't mention a conflict, skip to step 7. If it mentions a conflict, follow what it says: check the conflicted files, edit it, and commit the edit.
8.  Keep coding, and repeat step 4-6 several times a day.
9.  When you’re done, repeat step 4-6 one more time, then push your working branch to Github:
If it's the first time you push this branch:


   ```
   git push --set-upstream origin my-feature-branch-name
   ```


If it's not the first time:


   ```
   git push
   ```


9.  Go to Github and create a pull request of
```
development <= my-feature-branch-name
```
.  (If you keep pushing new commits after the PR was submitted, the PR will update. But the idea is to not do it)
11. On the right hand side of the PR, pick Zhi as the reviewer.
12. Repeat.

## This is a guide for team members

### Principles:

1. The "development" branch is where everybody's code will merge into. It'll then be merged into master periodically.
2. Both the development and master branches are protected. Create your Pull Requests to the development branch.
3. The master branch is pipelined to Heroku.

### Git setup (one time only):
1. Clone the repo:

  `git clone git@github.com:ZYinMD/scientific-baby-name-picker.git`

2. Enter the repo:

  `cd scientific-baby-name-picker`

3. Create the development branch off of remote development branch:

  `git checkout -b development origin/development`


### Step-by-step Git workflow:
1.  Find an issue you want to work on, assign the issue to yourself.
2.  BEFORE ANY CODING, create and switch to a working branch:

  `git checkout -b my-feature-branch-name`

    Do not use spaces or apostrophes in your branch name.
3.  Start coding.
4. From time to time, update your local development branch. It’s a good habit to do it often.

  `git pull origin development:development`

5.  Read the feedback of step 4, if it says "already up to date", skip to step 7. If it says some updates were pulled down, merge those updates into your working branch:

  `git merge development`

6.  Read the feedback of step 5, if it doesn't mention a conflict, skip to step 7. If it mentions a conflict, follow what it says: check the conflicted files, edit it, and commit the edit.
7.  Keep coding, and repeat step 4-6 several times a day.
8.  When you’re done, repeat step 4-6 one more time, then push your working branch to Github:
If it's the first time:

  `git push --set-upstream origin my-feature-branch-name`

If it's not the first time:

  `git push`

  9.  Go to Github and create a pull request of `development <= my-feature-branch-name`
10. On the right hand side of the PR, pick Zhi as the reviewer.
11. Repeat.

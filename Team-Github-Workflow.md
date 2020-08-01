--- _in progress_ ---

**So you want to make some changes to the `master branch`, eh? Here's how!** 

1. From `master`, create a new branch to work in.
    `git checkout -b mp-main-background-animation-js`
2. Add and commit changes.
    `git add --all`
    `git commit -m “Added event listeners to BirthdayButton and BalloonSurprise function. Removed unused images from images folder."`
3. Push committed changes.
    `git push origin mp-main-background-animation-js`
5. Open a detailed Pull Request on Github and ping #haphazard-hobbits on Slack to notify the team.

**So you want to review a Pull Request, eh? Here's how!**

0. Send a quick reply of some sort letting your teammate know you saw their Slack message.
1. Open the PR on Github and assign yourself as a reviewer if not already assigned.
2. Follow steps to review the PR 
3. Always review the code to confirm the changes, and serve to the browser to confirm expected behavior.
4. Submit comments or change requests on Github until discrepancies are resolved and PR can be approved.
5. If it's outside regular class hours and a PR is ready to merge, ping #haphazard-hobbits on Slack to notify the team.

**So you want to pull down the origin `master`, eh? Here's how!*

1. Commit and push your current branch changes.
2. Switch to your master branch to pull in the updated master.
    `git checkout master`
    `git pull origin master`
3. Switch back to your branch and merge it with the updated master.
    `git checkout mp-main-background-animation`
    `git merge master`
4. Continue working on your now up-to-date branch.

**Team Policies** 

_Naming Branches_ 
_Branch names should begin with the branch owner's initials and include a descriptive title, like `art-reposition-navbar-css` or `mgj-criminals-sorted-by-officer`. The title should define the branch's purpose and, when applicable, specify the feature it is responsible for._

_Feature Branches_
_Once created, a branch should only be used to make changes that are related to the branch's defined purpose and fall within the scope of the branch's specified feature._

_Commitment Issues_
_Every time a significant change is made, make a commit. Commits should include a meaningful comment describing the changes made.

_Pull Requests_
Include the following details in Pull requests:
	- Title: Descriptive, clearly communicates changes being made.
	- Comment: Include instructions on how to access your branch, how to view the changes in the browser, and what they should inspect/verify/confirm.

		**Steps to Test**

		1. ‘git fetch —all’
		2. ‘git checkout <‘mp-add-balloon-button-js’>`

		3. Make sure your web server is running
		4. Load the main UI in Chrome
 
		5. Verify that there is a button element in the middle of the screen. 			
                6. Confirm that upon clicking the button, balloons fall down from the top of the screen.

_Merge Conflicts_
_If you’re unsure how to resolve them, connect with a teammate or an instructor before ‘Accepting’ any changes._



--- _in progress_ ---

**So you want to make changes, eh?**

1. `git checkout -b <‘yourInitials’-‘specificFeatureThisBranchIsFor’>`
>Team Policy: Be specific when naming branches, like `ms-editing-team-form-css`, or `cb-add-event-listeners`. 
>Working on multiple features? Great! Just be sure to make a new branch for each feature. 

2. `git add - -all`
3. `git commit -m “”`
4. `git push origin <‘yourBranchName’>`

>Team Policy: Confront #commitmentIssues by `git commit`-ing  our changes often, and effectively `-m “with a meaningful comment that keeps us all in the loop.”`

5. Open a Pull request on Github

>Team Policy: Include the following details in Pull requests:
	- Title: Descriptive, clearly communicates changes being made.
	- Comment: Include instructions on how to access your branch, how to view the changes in the browser, and what they should inspect/verify/confirm.

		**Steps to Test**

		1. ‘git fetch —all’
		2. ‘git checkout <‘mp-add-balloon-button-js’>`

		3. Make sure your web server is running
		4. Load the main UI in Chrome
 
		5. Verify that there is a button element in the middle of the screen. 			6. Confirm that upon clicking the button, balloons fall down from the top of the screen.

6. Ping #haphazard-hobbits on Slack.
>/”Just opened a snazzy new PR!”/

>Team Policy: Each Pull request must be reviewed by two other teammates before merging to master. Before approving the Pull request, reviewers must confirm the code works by looking at both the `code`, and the `webpage`. 

`TIP - Toss a ::eyes:: on that Slack message so your teammate knows you’re on it!`

7. 

**/WOAH someone made changes to the master branch, but I haven’t merged my branch yet!/**

1. /commit your changes to your branch first/
2. `git checkout master`
3. `git pull origin master`
4. `git checkout <‘yourBranchName>`
5. `git merge master`

**Merge conflicts?**

>No worries! If you’re unsure how to resolve them, connect with a teammate before ‘Accepting’ any changes.



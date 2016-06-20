Welcome to the git-merge-waterfall wiki!

I was asked to write up something about how I use git. If people have questions, I'll edit this post until it feels complete. Well, here I go. If you don't have git installed, on OSX install Xcode which will bring Git along for you. On Windows, go search for git bash and install it.

Git is a distributed version control system. Everyone who uses git will have a full clone of the repository on their local system. Anytime that you work on a feature, you are expected to create your own local branch for your work. Here's the command for that.

"git checkout -b myBranch"

Now, you're in your own local branch. Make all the changes you want. If you feel like your current set of changes was experimental and should be wiped out use this command.

"git reset --hard"

All change in git must be staged in order to be committed. You can stage all your current files at once using

"git add -A"

or you can stage individual files using

"git add myFilename"

Once you've staged a file, the former "git reset --hard" will no longer reset those staged files. Use this command to unstage all of the files. Note, this will not change or reset the content of any of these files.

"git reset ."

Once you're happy with your changes in your branch, it's time to commit them. -a adds the files, -m adds a commit message. You can add both of these flags at the same time like this,

"git commit -am 'adding in the autonomous merging system'"

Now, you'll need to push up your "feature" changes for others to review. I think it's a best practice to review your changes before forcing someone else to do that. So, I use a plugin called diffall. Get the plugin here

https://github.com/thenigan/git-diffall

You'll also need a good tool for merging. I prefer Diffmerge by Sourcegear. You can get Diffmerge here. 

https://sourcegear.com/diffmerge/downloads.php

(Optional OSX only) Lastly, you'll want to use TextMate. Install TextMate, then go to Preferences -> Terminal -> Install Shell Support. This will allow you to invoke text mate from within terminal or via internal git commands to write your commit messages. 

Ok, now modify your .gitconfig to set diffmerge as your mergetool and TextMate as your editor.

[core]
	editor = mate -w
[diff]
	tool = diffmerge
[difftool "diffmerge"]
	cmd = diffmerge \"$LOCAL\" \"$REMOTE\"
[merge]
	tool = diffmerge
[mergetool "diffmerge"]
	cmd = "diffmerge --merge --result=\"$MERGED\" \"$LOCAL\" \"$(if test -f \"$BASE\"; then echo \"$BASE\"; else echo \"$LOCAL\"; fi)\" \"$REMOTE\""

Ok, now you've set up all of your tools 

Now that you've committed, you're in position to merge with other branches. With my teams, we usually use pull requests on github for merges. So, here is what we do. Let's assume two branches "develop" and "feature". If you are working in "feature", you'll need to pull any changes that have gone into "develop".

"git pull origin develop"

If there were any changes that were automatically merged, TextMate will open up. Save the changes and close TextMate.

If any changes come in that require you to merge them, DiffMerge will open. To learn more about actually merging files is beyond the scope of this document, but you should seek out information if you need it.

Let's assume you had to manually make changes for the merge to succeed. The first thing you should do is open up your IDE and check that the code still compiles. You'd be amazed how often a weird commit breaks the compilation. You'll now need to once again commit your changes. I would write something like this,

"git commit -am 'merged develop into feature and fixed merge conflicts'"

Now, open up your changes using diffall and look at every file. Look for any code that you wrote quickly and meant to finish later or code that you added in but don't need to go into the final merge. Here are the commands for diffmerge assuming you are on local branch "feature"

"git diffall develop" This will open up diffmerge and allow you to view changes.

"git diffall --copy-back develop" This will open up diffmerge. Any changes you make will be copied into the source code. This is what I typically use for my code review because it allows me to remove any stray code or white space and have it saved directly.

Now, you're ready to push to origin for the pull request.

"git push origin feature"

**Not recommended, but you should still know how to merge the branches manually.
If you are the sole manager of your code, then you're not really going to benefit from a pull request. You've already done your own personal code review using diffmerge, so this is what you would do.

"git checkout develop"
"git pull origin develop"
"git merge feature"
"git push origin develop"

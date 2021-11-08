
    * Clone your fork of the T-MON Repository
      Git clone https://github.com/<your-github-username>/T-MON.git

    * Change directories into your cloned repository
      cd T-MON

    * Set your origin (your fork) and your upstream

    * You have to do this every time you re-clone your repo, which likely is not often
      Git remote set-url origin https://github.com/<your-github-username>/T-MON.git
      Git remote add upstream https://github.com/trillium-infosec-systems/T-MON

    * Update your forked master branch to match T-MON's repo

    * Do this right before creating a feature branch and working on it
          * git checkout master
          * git fetch --all
          * git rebase upstream/master
          * git push origin master

    * Create a new branch from master to work on your new feature and switch to it (replace <branch-name> with whatever name you would like to use for 
      your branch)
      git checkout -b <branch-name>

    * Add and commit your new/modified files to your local branch (not on the web), use "git status" to see what is new/changed
      git add /path/to/new/changed/readme    # repeat for multiple files as needed
      git commit -m "This should be a short message describing what changed."

    * Push the changes out to your repository residing in GitHub on the web

    * The output from this command will tell you where to go on the web to submit the PR
      git push origin <branch-name> 
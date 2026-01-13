there are 6, now 7 branches

  dev
  feature1, which has basic commits for hints
  feature2, which has mesages for players, maxattempts and game over logic
  feature3, quitting logic, game loop logic, and other hints as well as documentation
  hotfix
  main





• Differences between merge, rebase, squash, and cherry-pick

Merge combines the changes (commits) from two branches and allows you the chance to address conflicts from the command line
Rebase is like a more in-depth version of merge where multiple commits can be added to a new branch
Squash allows for simplifying commit comments into one
Cherry-pick allows us to take a commit from one branch and graft it onto another

• What you observed in the git history for feature1 vs feature2 vs feature3

feature1 had the hint logic, feature2 had tfeature1, which has basic commits for hints.
feature2 had mesages for players, maxattempts and game over logic.
feature3 had quitting logic, game loop logic, and other hints as well as documentation.


• When you would use each strategy in real projects

I was surprised at how much thought was required to resolve the conflicts between these braches since they had relatively little overlap in what they were trying to do.
The biggest lesson from it would be that keeping logic seperated and making VERY detiled commit messages will save myself and others from a lot of trouble

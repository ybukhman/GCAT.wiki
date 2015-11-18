Proposal: split GCAT's GitHub repository into R and Rails parts.

Why do this?

1. To set up Travis CI for both Rails and R.  Travis CI would automatically run all regression tests on every push.  However, it can only be set up to run a single language, not two different ones. 

2. To simplify distribution of the R package separately from the Rails front end.  E.g., see http://r-pkgs.had.co.nz/git.html

How this could be done?

Apparently, the best way to do this would be to split R and Rails sub-folders into their own repositories and then register them as git submodules in the original GCAT repository.  This post discusses how to do that and provides additional references: http://stackoverflow.com/questions/33173214/splitting-github-releases

See also the following:

* [Splitting a subfolder out into a new repository](https://help.github.com/articles/splitting-a-subfolder-out-into-a-new-repository/)
* [How to tear apart a repository: the Git way](http://blogs.atlassian.com/2014/04/tear-apart-repository-git-way/)
* [Git Tools - Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

Why not do this?

1. In addition to managing code, we also use GitHub to track issues and organize them into milestones.  As far as I can see, we can split the code and revision history out, but the issues and milestones will remain in the old repository.  Moving them over could be a pain.

2. How important is setting up CI for this small project?

3. It's simple to build a source R package in RStudio and to simply tell users where to get it.


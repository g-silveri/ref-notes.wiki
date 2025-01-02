git reset --soft


<<<<<<< HEAD<br>
Your changes here
=======
Their changes here
>>>>>>> branch-name


The following command will delete all remote-tracking branches that are not called "upstream/main", "upstream/HEAD", "origin/main" and "origin/HEAD" and set "upstream/main" as the only remote-tracking branch:
git branch -r | grep -v -E 'upstream/main$|upstream/HEAD$|origin/main$|origin/HEAD$' | xargs git branch -r -d && git config --replace-all remote.upstream.fetch +refs/heads/main:refs/remotes/upstream/main

    The following command will delete all tags and prevent them from being re-added when fetching upstream:

git tag -d $(git tag -l) && git config remote.upstream.tagopt --no-tags



### What's the difference between Git and GitHub?
Simply put, Git is a version control system that lets you manage and keep track of your source code history. GitHub is a cloud-based hosting service that lets you manage Git repositories. If you have open-source projects that use Git, then GitHub is designed to help you better manage them.

***

### Terms and Commands

>***

> * #### [clone](https://github.com/g-silveri/bEssEx/wiki/GitHub#clone-1)
> * #### [head](https://github.com/g-silveri/bEssEx/wiki/GitHub#head-1)
> * #### [pull request (PR)](https://github.com/g-silveri/bEssEx/wiki/GitHub#pull-request-pr-1)
> * #### [push request](https://github.com/g-silveri/bEssEx/wiki/GitHub#push-request-1)
> * #### [checkout](https://github.com/g-silveri/bEssEx/wiki/GitHub#checkout-1)
> * #### [fetch](https://github.com/g-silveri/bEssEx/wiki/GitHub#fetch-1)
> * #### [merge](https://github.com/g-silveri/bEssEx/wiki/GitHub#merge-1)
> * #### [reset](https://github.com/g-silveri/bEssEx/wiki/GitHub#reset-1)
> * #### [rebase](https://github.com/g-silveri/bEssEx/wiki/GitHub#rebase-1)
> * #### [fast-forward](https://github.com/g-silveri/bEssEx/wiki/GitHub#fast-forward-1)
> * #### [stash](https://github.com/g-silveri/bEssEx/wiki/GitHub#stash-1)
> * #### [reflog](https://github.com/g-silveri/bEssEx/wiki/GitHub#reflog-1)
> * #### [ls-remote](https://github.com/g-silveri/bEssEx/wiki/GitHub#ls-remote-1)
> * #### [fsck](https://github.com/g-silveri/bEssEx/wiki/GitHub#fsck-1)
> * #### [Recurrent Queries](https://github.com/g-silveri/bEssEx/wiki/GitHub#recurrent-queries-1)
> * #### [Known Issues](https://github.com/g-silveri/bEssEx/wiki/GitHub#known-issues-1)
> * #### [Useful Scripts](https://github.com/g-silveri/bEssEx/wiki/GitHub#useful-scripts-1)
> * #### [Hash Values](https://github.com/g-silveri/bEssEx/wiki/GitHub#hash-values-1)

> >***

> > ### [clone](https://github.com/g-silveri/bEssEx/wiki/GitHub#clone)
> In Git, to "fast forward" means to update the HEAD pointer in such a way that its new value is a direct descendant of the prior value.
> >ㅤ

> >***

> > ### [head](https://github.com/g-silveri/bEssEx/wiki/GitHub#head)
> In Git, to "fast forward" means to update the HEAD pointer in such a way that its new value is a direct descendant of the prior value.
> >ㅤ

> >***

> > ### [pull request (PR)](https://github.com/g-silveri/bEssEx/wiki/GitHub#pull-request-pr)
> A "pull request" is you requesting the target repository to please grab your changes. pull means merge
> >ㅤ git pull does that AND brings (copy) those changes from the remote repository.

> >***

> > ### [push request](https://github.com/g-silveri/bEssEx/wiki/GitHub#push-request)
> ㅤA "push request" would be the target repository requesting you to push your changes.
> >ㅤ

> >***

> > ### [checkout](https://github.com/g-silveri/bEssEx/wiki/GitHub#checkout)
> ㅤThe git checkout command lets you navigate between the branches created by git branch.
> >ㅤ

> >***

> > ### [fetch](https://github.com/g-silveri/bEssEx/wiki/GitHub#fetch)
> ㅤgit fetch is the command that tells your local git to retrieve the latest meta-data info from the original (yet doesn't do any file transferring. It's more like just checking to see if there are any changes available).
> >ㅤ

> >***

> > ### [merge](https://github.com/g-silveri/bEssEx/wiki/GitHub#merge)
> The "merge" command is used to integrate changes from another branch.
> >ㅤ

> >***

> > ### [reset](https://github.com/g-silveri/bEssEx/wiki/GitHub#reset)
> reset is the command we use when we want to move the repository back to a previous commit , discarding any changes made after that commit.
> >ㅤ

> >***

> > ### [rebase](https://github.com/g-silveri/bEssEx/wiki/GitHub#rebase)
> git rebase rewrites the commit history.
> >ㅤ

> >***

> > ### [fast-forward](https://github.com/g-silveri/bEssEx/wiki/GitHub#fast-forward)
> In Git, to "fast forward" means to update the HEAD pointer in such a way that its new value is a direct descendant of the prior value.
> >ㅤ

> >***

> > ### [stash](https://github.com/g-silveri/bEssEx/wiki/GitHub#stash)
> In Git, to "fast forward" means to update the HEAD pointer in such a way that its new value is a direct descendant of the prior value.
> >ㅤ

> >***

> > ### [hash values](https://github.com/g-silveri/bEssEx/wiki/GitHub#hash-values)
> Hash values can be thought of as fingerprints for files. The contents of a file are processed through a cryptographic algorithm, and a unique numerical value – the hash value - is produced that identifies the contents of the file. If the contents are modified in any way, the value of the hash will also change significantly. Two algorithms are currently widely used to produce hash values: the MD5 and SHA1 algorithms.
> >ㅤ

> >***

### Known Issues

* [X ahead, Y behind means that your local branch has one commit unknown to the remote, and the remote branch has two commits unknown to the local one. Very common situation, for example when you work on a branch locally while a coworker pushes something to the remote branch. Also after a rebase.](https://stackoverflow.com/questions/70196063/this-branch-is-1-commit-ahead-2-commits-behind-master#comment124088896_70196063)
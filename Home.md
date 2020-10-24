# GNU FreeFont

This repository is a direct GitHub mirror of the original GNU FreeFont SVN
repo:

    svn://svn.savannah.gnu.org/freefont/trunk/freefont

Updates to the parent repository are pulled in weekly (on Mondays).

I am not affiliated with the [GNU FreeFont project]. – I have, however, created
a fork (called [GNU FreeFont SWL]) which includes the glyphs needed for writing
[Swedish Sign Language transcription][transcription] (page in Swedish), a
transcription system which have been in use by sign language researchers in
Sweden since the 1970s. (GNU FreeFont SWL is used by *[Swedish Sign Language
Lexicon]*).

I created this repository to simplify keeping my own font up-to-date with stuff
happening in GNU FreeFont, and to not have to go through the hassle of having
to work with SVN while doing so.

[Swedish Sign Language Lexicon]: https://teckensprakslexikon.su.se/
[GNU FreeFont SWL]: https://github.com/zrajm/gnu-freefont-swl
[GNU FreeFont project]: https://www.gnu.org/software/freefont/
[transcription]: https://zrajm.github.io/teckentranskription/intro.html

## Repository Cronjob

This repository is kept up-to-date by the following cronjob, which runs weekly
on one of my home machines (as I write this in October 2020, that machine is
running Lubuntu 20.04 Focal Fossa).

`/etc/cron.d/update-gnu-freefont`

```
# /etc/cron.d/anacron: crontab entries for the anacron package

# This cronjob synchronizes my 'gnu-freefont' repository on GitHub with the
# official gnu-freefont SVN repo with at four o'clock in the morning on Mondays.
# No output it produced, so this will just silently fail if it fails.
# /zrajm [2020-09-29]

SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
DIR=/home/zrajm/Web/gnu-freefont.cron

0  4    * * 1   zrajm	cd $DIR; git svn rebase; git push

#[eof]
```

## Repository Setup for the Cronjob

For the above cronjob to be able to pull updates from the upstream SVN repo, a
a local git repo must also be created. Min local git repo resides in
`/home/zrajm/Web/gnu-freefont.cron` (as can be seen in the cronjob file above).
And was created using the following commands:

    cd ~/Web
    git svn clone svn://svn.savannah.gnu.org/freefont/trunk/freefont gnu-freefont.cron
    git remote add origin git@github.com:zrajm/gnu-freefont.git
    git push --set-upstream origin master

Note that the `git svn` command above has to check out each and every commit
from the SVN repo one-by-one in order to build up the git repo. This takes about
1–2 seconds per commit, and there are more than four thousand commits! (You'll
want to do this over night.)

The above commands will have created a git repo, with the following stuff at the
end of the repository config file:

`.git/config`

```
[svn-remote "svn"]
        url = svn://svn.savannah.gnu.org/freefont/trunk/freefont
        fetch = :refs/remotes/git-svn
[remote "origin"]
        url = git@github.com:zrajm/gnu-freefont.git
        fetch = +refs/heads/*:refs/remotes/origin/*
```

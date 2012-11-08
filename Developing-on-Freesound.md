# Developping on Freesound

### Use your own branch

    $ git branch -a
    * master
      remotes/origin/HEAD -> origin/master
      remotes/origin/bram
      remotes/origin/frederic
      remotes/origin/groma
      remotes/origin/john
      remotes/origin/jordif
      remotes/origin/marius
      remotes/origin/master
      remotes/origin/stelios
      remotes/origin/vincent

    $ git branch --track jordif origin/jordif
    Branch jordif set up to track remote branch jordif from origin.

### Switch to your branch

    $ git checkout jordif
    Switched to branch 'jordif'
    $ git branch 
    * jordif
      master

### Get changes from master

    $ git pull
    $ git merge origin/master

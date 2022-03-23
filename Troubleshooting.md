## IndexError: No item found with id 'origin/HEAD'

This can occur if you have modified your `remote` since your project was intially cloned.

The following command will set the reference `origin/HEAD`, allowing `farmit` to determine the default branch.

`git remote set-head origin -a`

If that doesn't work, try the following:
`git remote set-head origin main`
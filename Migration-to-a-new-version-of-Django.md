## Preparation

- Make sure that there are no outstanding deprecation warnings for the version of django that we are upgrading to.

      python -Wd manage.py test

Check for warnings of the form `RemovedInDjango110Warning` (TODO: Make tests fail if a warning occurs)

- Check each item in the Django release notes to see if it affects code in Freesound. In the final pull request, list each item and if affects us, and a link to the commit if a change was made.

- For the 'remember password' form we had copied django code and modified it to accept an email or a username, changes in django code could break this part. Check if there are changes that could imply a modification on this form.

- Check if `django.contrib.auth.forms.PasswordResetForm` method's code has changed with respect to the previous version. If it has changed see how this should be ported to our custom version of the form in `accounts.forms.FsPasswordResetForm`.

## Upgrade

If the upgrade requires a database migration for django models, indicate this in the pull request. Include an estimate of the time required to perform this migration by first running the migration on fs-test

## Validation

After doing all the changes follow this list as a guideline to check if things are working fine:

- Upload new sound
- Moderate sound
- post comment on sound
- Download sound
- follow user
- search and filter sounds
- create new post on forum 
- search post on forum
- send message to user 
- check that cross-site embeds work
- ...

- Check that CORS headers are working, by using a javascript app

## Testing

Deploy on test.freesound.org

## Release

Release
For doing a migration to a newer version on Django the first step would be to go over the release notes and for each change check if affects freesound.

From django 1.11 warnings are disabled so you have to run tests with `python -Wd ` to see the warnings.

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

After doing all the changes check if there is a database upgrade, and if so, list it in the PR that it has to be done.
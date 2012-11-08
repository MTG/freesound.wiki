### Telling other machines that we changed to south (only do this once for each machine)

    sudo pip install south
    ./manage.py syncdb
    ./manage.py migrate --all --fake 0001



### Working with south:

Adding a NEW application:

    ./manage.py startapp myAppName
    ./manage.py schemamigration myAppName --initial
    ./manage.py migrate myAppName

Changing the Model of an existing application:

    # this tells south we changed a model in myAppName
    ./manage.py schemamigration myAppName --auto
    # make the actual change in the DB
    ./manage.py migrate myAppName

After pulling changes:

    ./manage.py migrate

### Problems with django permissions and South

When creating permissions for the different applications (those that are automatically created by django but also manually created ones), syncdb is the command that generates the needed db entries to handle them. South does not handle this functionality, therefore those applications under the control of south do not update their django permissions when running "migrate" or "schemamigration".

The solution is to user syncdb --all, which bypasses south control and takes all applications. BUT, this command should be executed ALWAYS after a ./manage.py migrate, otherwise south will get unsynchronized with the DB and only god knows what the consequences could be!
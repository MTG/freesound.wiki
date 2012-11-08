
      
      
      
      
      
      
      <p></p><h3>Telling other machines that we changed to south (only do this once for each machine)</h3>sudo pip install south<br>./manage.py syncdb<br>./manage.py migrate --all --fake 0001<br><h3>Working with south:</h3><u>Adding a NEW application:<br></u>./manage.py startapp myAppName<br>./manage.py schemamigration myAppName --initial<br>./manage.py migrate myAppName<div><br><u>Changing the Model of an existing application:</u><br># this tells south we changed a model in myAppName<br>./manage.py schemamigration myAppName --auto<br># make the actual change in the DB<br>./manage.py migrate myAppName<br><br></div><div><u>After pulling changes:</u><br>./manage.py migrate<div><p></p>
    </div>
    
    </div><div><br></div><div><h3>Problems with django permissions and South:</h3>When creating permissions for the different applications (those that are automatically created by django but also manually created ones), syncdb is the command that generates the needed db entries to handle them. South does not handle this&nbsp;functionality, therefore those applications under the control of south do not update their django permissions when running "migrate" or "schemamigration".</div><div>The solution is to user syncdb --all, which bypasses south control and takes all applications. BUT, this command should be executed ALWAYS after a ./manage.py migrate, otherwise south will get unsynchronized with the DB and only god knows what the consequences could be!</div>
    
    
    
    
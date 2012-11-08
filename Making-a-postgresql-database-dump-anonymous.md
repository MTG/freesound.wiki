<p>To prevent sharing the email addresses of the Freesound users to others the database dump has to be made anonymous.</p>
<p><strong>SQL method</strong></p>
<p>The anonymous database dump has been created by importing the normal one, updating all the email addresses to anonymous@example.org and exporting it again. This takes considerable time and the 'sed' method should be much quicker, but, as mentioned, needs some work.</p>
<p><strong>Sed method</strong></p>
<p>Use the script 'db_anonymizer.sh' from the freesound repository under /utilities/ (currently in branch 'vincent'):</p>
<pre>you@localhost$ ./db_anonymizer.sh dump.gz dump-anonymous.gz
</pre>
<p>N.B. Make sure you use a gzipped dump.</p>
<p>This should not take more than about 10 minutes.</p>
    
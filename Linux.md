<p style="margin-bottom: 0in;">&nbsp;</p>
<h1 class="western">Postgresql</h1>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install postgresql</span></span></p>
<ol>
<li>
<p style="margin-bottom: 0in;">Check if postgresql is already installed</p>
<pre class="western">dpkg -l|grep postgres</pre>
<p style="margin-bottom: 0in;">&nbsp;</p>
</li>
<li>
<p style="margin-bottom: 0in;">Install postgresql</p>
<pre class="western">sudo apt-get install postgresql</pre>
</li>
<li>
<p style="margin-bottom: 0in;">The location of the files will normally be:</p>
</li>
</ol>
<p style="margin-bottom: 0in;">&nbsp;</p>
<p style="margin-bottom: 0in;"><em> postgresql: /var/lib/postgresql/8.4/main</em></p>
<p style="margin-bottom: 0in;"><em> config files: /etc/postgresql/8.4/main</em></p>
<p style="margin-bottom: 0in;">&nbsp;</p>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Server Setup</span></span></p>
<p style="margin-bottom: 0in;">We need to change the postgres password in order to acess the server:</p>
<ol>
<li>
<p style="margin-bottom: 0in;">Access the server</p>
<pre class="western">sudo -u postgres psql postgres</pre>
</li>
<li>
<p style="margin-bottom: 0in;">Change the password</p>
<pre class="western">\password postgres</pre>
</li>
<li>
<p style="margin-bottom: 0in;">Exit: CTRL+D</p>
</li>
</ol>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Administration [OPTIONAL] – pgAdmin3:</span></span></p>
<ol>
<li>
<p>Execute</p>
<pre class="western">sudo apt-get install pgadmin3</pre>
</li>
<li>
<p>Run pgadmin3 from console to get to the graphic interface. There you can add the local server(127.0.0.1), using the user and password you created for postgresql.</p>
</li>
</ol>
<p style="margin-bottom: 0in;"><em>R</em><em>eference</em><em>s</em><em>: </em></p>
<p style="margin-bottom: 0in;"><a href="https://help.ubuntu.com/community/PostgreSQL"><em>https://help.ubuntu.com/community/PostgreSQL</em></a></p>
<p style="margin-bottom: 0in;">&nbsp;</p>
<p style="margin-bottom: 0in;">&nbsp;</p>
<h1 class="western">Python</h1>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install python</span></span></p>
<ol><ol>
<li>
<p>Execute</p>
<pre class="western">sudo apt-get install python-gtk2 python-glade2</pre>
</li>
<li>
<p>Check if it was installed</p>
</li>
</ol></ol>
<pre class="western">python</pre>
<p style="margin-bottom: 0in;">&nbsp;</p>
<p style="margin-bottom: 0in;">&nbsp;</p>
<h1 class="western">Install packages</h1>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install pip</span></span></p>
<ol>
<li>
<p>Install easy install</p>
<pre class="western">sudo apt-get install python-setuptools python-dev build-essential </pre>
</li>
<li>
<p>Install pip - it might require specifying the proxy server to connect:</p>
<pre class="western">sudo easy_install -U pip [--proxy=proxy.upf.edu:8080]<br><code class="western">easy_install pip</code></pre>
</li>
</ol>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install Debian packages</span></span></p>
<p>Some Debian packages are required. Some of these could be installed with 'pip' in your virtualenv but they have non-Python dependencies or are hard to compile.</p>
<pre class="western" style="margin-left: 0.52in;"><code class="western">sudo apt-get install sndfile-programs libsndfile1-dev \</code><br><code class="western"> </code><code class="western">mplayer lame memcached python-cjson python-feedparser vorbis-tools flac \</code><br><code class="western"> </code><code class="western">python-psycopg2 ipython python-imaging python-dev \</code><br><code class="western"> </code><code class="western">python-numpy</code></pre>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install Python packages</span></span></p>
<ol><ol>
<li>
<p>Install git</p>
<pre class="western">sudo apt-get install git</pre>
</li>
<li>
<p>Download freesound – you must download it in a different directory than your environment</p>
<pre class="western">git clone git@git.assembla.com:freesound.git</pre>
</li>
<li>
<p>Install the packages required for freesound virtualenv delete – the working directory should be <code class="western">python-environments</code></p>
<p>a. If you are not working in an environment use:</p>
<pre class="western"><code class="western">pip install -r /</code><code class="western">&lt;freesound_path&gt;</code><code class="western">/_docs/requirements-python.txt</code></pre>
</li>
b. If you are working in an environment called freesound use:</ol></ol>
<pre class="western">export PYTHONPATH=<br>pip install -E freesound -r /&lt;freesound_path&gt;<code class="western">/_docs/requirements-python.txt</code></pre>
<p><em>[Warning] This might not always work for all the packages due to the different paths in the environment. We recommended installing the environment for freesound afterwards. A solution could be clearing the pythonpath.</em></p>
<h1 class="western">Configuration</h1>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Create a database</span></span></p>
<ol><ol>
<li>
<p>Make sure that all the database commands are run by the user postgres</p>
<pre class="western"><code class="western">sudo su postgres</code></pre>
<p>&nbsp;</p>
</li>
<li>
<p>Create the freesound user</p>
<pre class="western"><code class="western">createuser -SDR -P &lt;freesound_db_user&gt;</code></pre>
</li>
</ol></ol>
<pre class="western"><code class="western">Enter password for new role:</code></pre>
<pre class="western"><code class="western">Enter it again:</code></pre>
<ol><ol>
<li>Create a database</li>
</ol></ol>
<pre class="western"><code class="western">createdb --owner &lt;freesound_db_user&gt; --encoding=UTF-8 &lt;freesound_db&gt;</code></pre>
<p style="margin-left: 0.53in;"><strong>*troubleshooting tip:</strong> it's possible here to receive the following error:</p>
<pre class="western"><code class="western">createdb: database creation failed: ERROR:&nbsp; new encoding (UTF8) is incompatible with the encoding of the template database (SQL_ASCII)<br>HINT:&nbsp; Use the same encoding as in the template database, or use template0 as template.</code>If the webserver is on another machine, you must allow access to the database and restart the server.</pre>
<p>This can happen if the db was initialized with a different character set than UTF-8. You can check the default db character set by logging in the postgres shell (<strong>psql</strong>) and running <strong>\l</strong>. To circumvent the problem you can run:</p>
<pre class="western">createdb --owner freesound --encoding=UTF-8 freesound --template template0</pre>
<pre class="western">	In <code class="western"><strong>/etc/postgresql/8.3/main/pg_hba.conf</strong></code><code class="western"> ADD the line:</code><br><br><code class="western"> host &lt;freesound_db&gt; &lt;freesound_db_user&gt; 193.145.55.3/32 md5</code></pre>
<ol>
<li>
<p>Create the language plpgsql in the database.</p>
<pre class="western"><code class="western">createlang -d &lt;freesound_db&gt; plpgsql</code></pre>
</li>
</ol>
<p>&nbsp;</p>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Create the local settings</span></span></p>
<ol>
<li>Change the path to the directory:
<pre class="western"><code class="western">/&lt;freesound_path&gt;/freesound/</code></pre>
</li>
<li>
<p>Copy the settings file</p>
<pre class="western"><code class="western">cp local_settings.example.py local_settings.py</code></pre>
</li>
<li>Apply for a <a href="http://www.google.com/recaptcha">recaptcha key</a>:&nbsp;</li>
<li>
<p>Edit the settings file <code class="western">local_settings.py</code></p>
<pre class="western"><code class="western">DATABASE_ENGINE = 'postgresql_psycopg2</code><code class="western">' #try to use sqlite3 </code><code class="western">instead of sqlite</code><code class="western"> if you </code><code class="western">receive </code><code class="western">some errors when syncdb</code><br><code class="western">DATABASE_NAME = '</code><code class="western">&lt;freesound_db&gt;</code><code class="western">' </code><br><code class="western">DATABASE_USER = '</code><code class="western">&lt;freesound_db_user&gt;</code><code class="western">' </code><br><code class="western">DATABASE_HOST = '</code><code class="western">localhost</code><code class="western">' </code><code class="western">#should specify localhost</code><br><code class="western">DATABASE_PORT = '</code><code class="western">5432</code><code class="western">' </code><code class="western">#change it to your port</code><code class="western"> </code><br><code class="western">DATABASE_PASSWORD = '</code><code class="western">&lt;freesound_db_</code><code class="western">pass</code><code class="western">&gt;</code><code class="western">' </code></pre>
</li>
</ol>
<pre class="western" style="margin-left: 0.5in;">MEDIA_URL = '<a href="http://localhost:8080/fsmedia/">http://localhost:8080/fsmedia/</a>' #change the port to 8000<br>SECRET_KEY = ''                              #write your secret key and set it to at least 16 chars</pre>
<pre class="western" style="margin-left: 0.5in;">RECAPTCHA_PRIVATE_KEY = '&lt;copy-your-private-key-here&gt;'<br>RECAPTCHA_PUBLIC_KEY = '&lt;copy-your-public-key-here&gt;'</pre>
<p><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Other configuration operations<br></span></span></p>
<ol>
<li>
<p>Create a directory for logs</p>
<pre class="western"><code class="western"> </code><code class="western">sudo mkdir /var/log/freesound</code><br><code class="western"> </code><code class="western">sudo chown &lt;local_user&gt;: /var/log/freesound</code></pre>
</li>
<li>
<p>Copy the log settings file</p>
<pre class="western"><code class="western">cp </code><code class="western">logger.example.ini </code><code class="western">logger.ini</code></pre>
</li>
<li>
<p>Edit the logger.ini otherwise you will get the error:&nbsp;</p>
<code class="western"><span style="font-family: Liberation Serif,serif;"><em>ConfigParser.NoSectionError: No section: 'formatters' </em></span></code>
<p style="padding-left: 60px;">Change the path to the following:</p>
<p style="margin-bottom: 0in;"><code class="western"><span style="font-family: Liberation Serif,serif;">/&lt;logs_path&gt;/audio.log</span></code></p>
<p style="margin-bottom: 0in;"><code class="western"><span style="font-family: Liberation Serif,serif;">/&lt;logs_path&gt;/web.log</span></code></p>
<p style="margin-bottom: 0in;"><code class="western"><span style="font-family: Liberation Serif,serif;">/&lt;logs_path&gt;/search.log</span></code></p>
<p style="margin-bottom: 0in;"><code class="western"><span style="font-family: Liberation Serif,serif;">/&lt;logs_path&gt;/upload.log</span></code></p>
</li>
<li>Run syncdb<br>
<pre class="western"><code class="western"><span style="font-family: Liberation Serif,serif;"><span style="font-style: normal;">python manage.py syncdb </span></span></code></pre>
If you are installing from scratch, rather than migrating databases, you must instead run:
<pre><code>python manage.py syncdb --all</code></pre>
</li>
<li>Please note, if you wish to maintain your db users independently of the unix system users you should modify the pg_ hba.conf file, which is found in /etc/postgresql/8.4/main on ubuntu 10.10. Change the following lines to use <em>md5</em> instead of <em>ident</em>:</li>
<li>
<pre class="western"><code class="western">local all postgres ident</code></pre>
</li>
<li>
<pre class="western"><code class="western">local all all ident</code></pre>
</li>
<li>Restart the server before continuing:</li>
<li>
<pre class="western"><code class="western">sudo /etc/init.d/postgresql restart</code></pre>
</li>
<li>
<p>Install the sql triggers in the database. Make sure you grant permissions to the file.&nbsp;&nbsp; Ignore errors due to failure of the drop trigger command which will occur the first time you run this script.</p>
</li>
<li>
<pre class="western">psql -U &lt;freesound_db_user&gt; -f /&lt;freesound_path&gt;/freesound/_sql/nightingale_triggers.sql <code class="western">&lt;freesound_db&gt;</code></pre>
</li>
<li>
<p>Run the initial setup wich fixes the num_counts</p>
<pre class="western"><code class="western">psql -U &lt;freesound_db_user&gt; -f /&lt;freesound_path&gt;/freesound/_sql/nightingale_</code><code class="western">sql_setup</code><code class="western">.sql </code><code class="western">&lt;freesound_db&gt;</code></pre>
</li>
<li>
<p>Start the server</p>
<pre class="western"><code class="western"><span style="font-family: Liberation Serif,serif;"><span style="font-style: normal;">python manage.py</span></span></code><code class="western"><span style="font-family: Liberation Serif,serif;"><span style="font-style: normal;"> runserver</span></span></code></pre>
</li>
</ol>
<p style="margin-top: 0.17in; page-break-after: avoid;"><span style="font-family: Liberation Sans,sans-serif;"><span style="font-size: medium;">Install Solr</span></span></p>
<ol>
<li>
<p>Install solr</p>
<pre class="western">sudo apt-get install solr-tomcat</pre>
</li>
<li>
<p>Configure local_settings.py to modify the Solr path to</p>
<pre class="western">SOLR_URL = "ḧttp://localhost:8080/solr/"</pre>
</li>
<li>Copy the solr config file and schema from the &lt;freesound_directory&gt;/freesound/utils/search/config-1.4/conf<br>
<pre class="western">sudo cp schema.xml /etc/solr/conf<br><br>sudo cp solrconfig.xml /etc/solr/conf</pre>
</li>
<li>Modify the solrconfig.xml in etc/solr/conf to change the data directory (datadir)<br>
<pre class="western">/var/lib/solr/data </pre>
</li>
<li>Add the current sounds to Solr for indexing<br>
<pre class="western">python manage.py shell</pre>
<pre class="western">from utils.search.search import add_all_sounds_to_solr<br><br>add_all_sounds_to_solr()</pre>
</li>
</ol>
    
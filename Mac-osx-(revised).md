## Freesound Installation Guide for Mac OSX

## Freesound Installation Guide for Mac OSX

### 1. Getting the source code

- Clone repository from GitHub.

	```
	git clone git@github.com:MTG/freesound.git
	```

	Instructions on how to install Git can be found [here](http://git-scm.com/	book/en/Getting-Started-Installing-Git).

### 2. Installing python dependencies

1. Make sure you have a vanilla python installation.

	```
	brew install python
	```

	For installation instructions for Homebrew, please check [here](http://	brew.sh/).

2. Installing ``virutalenv`` (optional).

	[virtualenv](http://www.virtualenv.org/) allows to maintain different python 	environments which can be useful when working on projects with different 	dependencies. If you are not sure about this, then just skip it.

	- Create the virtual environment.

	```
	virtualenv env
	```

	- Activate the virtual environment to use the project specific settings.

	```
	source env/bin/activate
	```

	- At anytime, use the following command to leave the virtual environment 	and use the system settings.

	```
	deactivate 
	```

3. Install the python dependencies.

	```
	pip install -r _docs/utilities/requirements.txt
	```

	If you have used ``brew`` to install python it will already have come with ``pip``.
	
	You might run into some problems installing these dependencies. If that's the case it's probably because of the ``pil`` 	library. Make a copy of ``requirements.txt`` removing that line and install everything again. Check if your problem is the one discussed in this [StackOverflow 	thread](http://stackoverflow.com/questions/20325473/error-installing-python-image-library-using-pip-on-mac-os-x-10-9)
	and then try again to install ``pil``.

### 3. Configuring Database

1. Download and install Postgres from the [offical website](http://www.postgresql.org/download/macosx/). You will probably want the one under ``Postgres.app``.

2. Download and install [pgAdmin3](http://www.pgadmin.org/download/macosx.php).

3. Connect pgAdmin to Postgres.
	
	```
	File -> Add Server..
	```

	The default configurations should be ok. Make only sure that the username and 	password are correct. The default credentials should be:
	
	```
	username: <your osx username>
	password: <blank>
	```

4. Create a database for the project in pgAdmin.

	The name that is already configured in freesound configurations files is for 	``freesound``, so we advise you to use that as well.


5. Populate the database with an SQL dump.

	You should get this from a Freesound developer.
	
	```
	psql -d <name_of_database> -f <sql_dump_file>
	```
	
	This will probably take quite some time (from 30 minutes to one hour.)
	
	Note: if ``psql`` is not in your ``PATH`` you can always run it from the 	``Open psql`` option from the Postgres application in the menu bar and see 	where it is installed. It will probably be ``/Applications/Postgres93.app/	Contents/MacOS/bin/psql``. You can then add it to your PATH with adding a 	line at the end of your ``.bash_profile`` file in your home folder like this: 	``export PATH="<psql_bin_folder>:$PATH"``.
	
6. Make sure everything worked by accessing the database via ``pgAdmin`` and seeing all the tables there.
	
### 4. Running the server

1. Copy and configure (if needed) your local server settings.

	There are already local settings configuration example files that you should copy and modify according to your needs (users, passwords, addresses, etc.)

	```
	cp local_settings.example.py local_settings.py
	cp tagrecommendation/tagrecommendation_settings.example.py tagrecommendation/tagrecommendation_settings.py 
	cp similarity/similarity_settings.example.py similarity/similarity_settings.py 
	```

2. Create a logs folder for Freesound

	```
	mkdir -p /var/log/freesound
	```


3. Finally, run the server.
	
	```
	python manage.py runserver
	```
	
### 5. Creating an admin user locally (optional)

1. Open django shell plus.

	```
	python manage.py shell_plus
	```

	You will need ``ipython`` for this, which can be installed with ``pip install 	ipython``.
	
2. Find your Freesound.org username in the database (if you have one already that is in the SQL dump provided to you by a developer).

	```
	u = User.objects.get(username=<your_username>)
	```
	
	**	If you found your username already then you can skip the rest of this 	step.**

	If you don't have a username in the SQL dump, then you will need to create one. 	You will need to do this at the website and not the console. To register you 	will to **replace** these two variables at the ``local_settings.py`` file:
	
	You will then need to run an command line utility that will server as a fake smtp server to get the email confirmation link in the console.
	
	```
	cd _docs/utilities
	./fake_smtp
	```
	
	*You might need to ask a freesound developer for the repatcha keys in order to register a user locally.*
	
	Now, you can go to your local Freesound website and register. You should receive the email confirmation link in the ``./fake_smtp`` output and change the address to your local address leaving the last part of the address, which is the confirmation link.
	
	Then in the django shell plus, you should be able to get a reference to your newly created user:
	
	```
	u = User.objects.get(username=<your_username>)
	```
	
3. Finally, make your username administrator.
	
	```
	u.is_superuser = True
	u.is_staff = True
	u.save()
	```
	
	Confirm that it all worked by logging in to your local website and see if you can access ``localhost:8000/admin``.
	
### 6. Configuring Solr

1. Download Solr version 4.5.1 from the [offical website](http://archive.apache.org/dist/lucene/solr/4.5.1/).

2. Create another project folder. (*this is just a suggestion*, you can use your own folder structure naturally)

	```
	mkdir freesound
	```

	Move all the project contents to this new ``freesound`` folder.

3. Extract Solr to the top level ``freesound`` folder.

	The folder structure should look like this: (*suggestion again*)
	
	```
	freesound
		|_____freesound (git versioning starts here)
		|_____solr-4.5.1
	```
	
	Note: You will need to restart your server after this.

4. Copy the contents of folder ``solr.home`` you get from a developer to ``freesound/solr-4.5.1/example/solr``.

5. Create an empy folder named ``data`` for each of the ``forum`` and ``fs2`` folders.

6. Change the data paths in the configurations files.

	Open the the ``<index_folder>/conf/solrconfig.xml`` for the both ``forum`` and 	``fs2`` and edit the ``dataDir`` xml variable to the ``data`` folder you just 	created.

7. Copy the ``jts-1.8.jar`` file you also got from a developer into ``freesound/solr-4.5.1/example/solr-webapp/webapp/WEB-INF/lib``.

8. Run the jts server.

	```
	java -jar jts-1.8.jar
	```
	
9. Check that you access Solr web interface at ``http://localhost:8983/solr/``.
	
10. Run Solr to index both forum and sounds data.

	From the freesound code folder, run:
	
	```
	python manage.py reindex_solr
	```
	
	and
	
	```
	python manage.py reindex_solr_forum
	```
	Note: the forum indexing script won't ouput anything until its complete.
	

### All done!
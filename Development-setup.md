# Freesound Development Setup for Mac OSX / Ubuntu

*NOTE: there is a [Windows subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10), however it has limited capabilities and has not been tested yet.*

## Getting the source code

Use [Git](https://git-scm.com/) to download the source code. For Mac you might already have it if you are using Xcode, otherwise you should download the most recent version from [here](https://git-scm.com/download/mac). For Linux there are distro-specific instructions [here](https://git-scm.com/download/linux).

To clone repository from GitHub run following command in directory of your choice:
*NOTE: if you are going to install other modules like Solr and Gaia, we recommend to clone inside of new directory (e.g. `freesound-project`)*
```
git clone git@github.com:MTG/freesound.git
```

## Installing python dependencies

### Python 2

For Mac we recommend using [Homebrew](http://brew.sh/) as a package manager. Once you installed it, to install `python` and `pip` run:
```
brew install python
```

For Ubuntu/Debian simply install them by running:
```
sudo apt-get install python python-pip
```

### Virtualenv (optional)

[`virtualenv`](http://www.virtualenv.org/) allows to maintain different python environments which can be useful when working on projects with different dependencies. If you are not be working with other python projects, you can skip it, however it is still recommended to use it. 

For Mac simply run
```
pip install virtualenv
```

For Ubuntu/Debian to install it globally run:
```
sudo -H pip install virtualenv
```

Go to the root of cloned repository and create the virtual environment.
```
virtualenv .env
```

Activate the virtual environment to use the project specific settings.
```
source .env/bin/activate  # run deactivate to exit
```

### Dependencies
On Debian/Ubuntu it is recommended to first install `libyaml-dev` for python package `pyyaml`.

```
pip install -r requirements.txt
```

On Mac, if you have used `brew` to install python it will already have come with `pip`.
	
You might run into some problems installing these dependencies. If that's the case it's probably because of the `pil` library (you can check this [StackOverflow thread](http://stackoverflow.com/questions/20325473/error-installing-python-image-library-using-pip-on-mac-os-x-10-9)).

## PostgreSQL

Install PostgreSQL from package manager.

Debian/Ubuntu:
```
sudo apt-get install postgresql
```

Mac:
```
brew install postgresql
```

For Debian/Ubuntu:
```
sudo su postgres  # switch system user
createuser freesoundpg  # create user
createdb freesound  # create database
psql  # open DB shell
```

In the shell:
```
\password freesoundpg   # change password
GRANT ALL ON DATABASE freesound TO freesoundpg;  # grant permissions
\q  # quit
```

### Import data

If you received a SQL dump (e.g. `dump.sql`) from a developer, you should import it into the `freesound` database:

```
psql freesound < dump.sql
```

If you do **not** have access to a SQL dump, you can generate the database using the following command:

```
python manage.py migrate
```

For Debian/Ubuntu make sure that your system user can access `freesound` postgres.
Edit `/etc/postgresql/X.X/main/pg_ident.conf` and create mapping:
```
# MAPNAME       SYSTEM-USERNAME         PG-USERNAME
local_map       <systemuser>            freesoundpg
```

Then add mapping to `/etc/postgresql/X.X/main/pg_hba.conf` 
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local   all             all                                     peer map=local_map
```

As an alternative, you can also enable all users to connect to all databases:
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD
local	  all		      all					          trust
```

Reload postgres to apply changes:
```
sudo systemctl reload postgresql 
```

*TODO: check if there are any steps necessary for mac for user access*

Finally check access:
```
psql -U freesoundpg freesound
```

## Configuring Freesound

For all settings use example config as base.

### Local settings
```
cp freesound/local_settings.example.py freesound/local_settings.py
```
Fill `SECRET_KEY` with data and set following fields in `DATABASES['default']`:
```
'NAME': 'freesound',
'USER': 'freesoundpg',
'PASSWORD': '<password>',
```
### Logging
```
cp freesound/logger.example.py freesound/logger.py
```
Change `LOGGING['handler']['file']['filename']` to `/var/log/freesound/debug.log`.
Create directory and change permissions:
```
sudo mkdir -p /var/log/freesound
sudo chown $USER:$USER /var/log/freesound
```

### Other
```
cp tagrecommendation/tagrecommendation_settings.example.py tagrecommendation/tagrecommendation_settings.py
cp similarity/similarity_settings.example.py similarity/similarity_settings.py
```

Finally you should be able to run server:
```
python manage.py runserver
```

### Creating an admin user (optional)
Open django shell
```
python manage.py shell_plus
```
Create a user:
```
u = User.objects.create_superuser('admin', 'admin@example.com', '<password>')
```
Verify by starting server, logging into web and accessing `localhost:8000/admin`

### Changing site url (optional)
This change is QoL that will render some links (e.g. in API UI) to refer to your local dev machine instead of `freesound.org`. Run following commands in the django shell:
```
s = Site.objects.first()
s.domain = s.name = 'localhost:8000'
s.save()
```

## Solr

Solr is the search engine that is responsible for search of the sounds and forum by text. 

### Download
Go to one level higher from your git root (`freesound-project`), download and unpack `solr`:
```
wget http://archive.apache.org/dist/lucene/solr/4.5.1/solr-4.5.1.tgz
tar xvf solr-4.5.1.tgz
rm solr-4.5.1.tgz
```

### Configuration
```
cp -r solr-4.5.1/example solr-4.5.1/freesound  # create freesound directory
cp -r freesound/utils/search/solr4.5.1/solr.home/* solr-4.5.1/freesound/solr  # copy configurations
cp freesound/utils/search/solr4.5.1/jts-1.8.jar solr-4.5.1/freesound/solr-webapp/webapp/WEB-INF/lib/  # copy extension
```

For Debian/Ubuntu create a default data directory and make it accessible:
```
sudo mkdir /var/lib/solr  # create directory for data and indices
sudo chown $USER:$USER /var/lib/solr  # change permission
```

For Mac you can create a data directory somewhere else (e.g. `solr-4.5.1/freesound/data`), but make sure to replace all occurences of `/var/lib/solr` with a new path in following config files:
- `solr-4.5.1/freesound/solr/forum/conf/solrconfig.xml`
- `solr-4.5.1/freesound/solr/fs2/conf/solrconfig.xml`

### Running
Start `solr` with
```
java -jar solr-4.5.1/freesound/start.jar
```

Check if you can access web interface at `localhost:8983/solr`. 

Perform initial indexing:
```
python manage.py reindex_solr
python manage.py reindex_solr_forum
```

## Similarity server 

### Gaia

Gaia is responsible for sound similarity computation. Clone and install it from [its repository](https://github.com/MTG/gaia). The instructions are in README.

### Configuration

In the `similarity/similarity_settings.py`:
- Change `INDEX_DIR` to `path/to/freesound-project/freesound-similarity`
- Change `LOG_TO_STDOUT` to `True`
- Change `LOG_TO_GREYLOG` to `False`

Create separate virtual environment for similarity server and install dependencies.
```
cd freesound  # go to git root
virtualenv venv_similarity --system-site-packages  # we need access to Gaia
pip install -r requirements_similarity.txt
```

### Running
```
python similarity/similarity_server.py
```

Check `localhost:8008/similarity`

### Populating it with data

#### From scratch:
Extract the `freesound-data` dump that you have received from dev into the same level as freesound git root (in `freesound-project`). Freesound server should then find it automatically.

Make sure similarity server is running and execute the django command from the freesound virtual environment:
```
python manage.py similarity_update --force --limit 1000000  # make sure that the limit is larger than number of sounds
```

#### From existing index:
Extract and put the `fs_index.db` into `freesound-similarity` folder so it can be picked up by similarity server.

## Processing (gearman)

*TODO*


## Installation on Windows

The above guide was successfully used up to the point of hosting the freesound website (so far without Solr working) on a Windows 10 machine, to the knowledge of the tester without the use of the *Windows subsystem for Linux* and although cygwin and git bash were installed on the testing machine, they are probably not needed.

1. Install Python2.7* and PIP, this guide might help: https://github.com/BurntSushi/nfldb/wiki/Python-&-pip-Windows-installation. If you have Python 2 and 3 installed, you might need to rename the `python.exe` of Python 3 to `python3.exe`.

2. Continue the above guide from the `pip install -r requirements.txt` step. This will automatically direct you to the download website of *Visual C++ Compiler for Python 2.7*, which you need to install.

3. You might need to comment out `    'dsn': 'DSN_PROVIDED_BY_SENTRY',` in `RAVEN_CONFIG`.

*Note: Python 2.7 will deprecate 2020. Watch https://pythonclock.org/ and https://github.com/MTG/freesound/issues/1083
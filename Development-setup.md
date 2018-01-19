# Freesound Development Setup for Mac OSX / Ubuntu

NOTE: there is a [Windows subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10), however it has limited capabilities and has not been tested yet. 

## Getting the source code

Use [Git](https://git-scm.com/) to download the source code. For Mac you might already have it if you are using Xcode, otherwise you should download the most recent version from [here](https://git-scm.com/download/mac). For Linux there are distro-specific instructions [here](https://git-scm.com/download/linux).

To clone repository from GitHub run following command in directory of your choice:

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

Import data into `freesound` DB from SQL dump that you should get from the dev (e.g. `dump.sql`):
```
psql freesound < dump.sql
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

## Solr

TODO

## Processing (gearman)

TODO

## Gaia / similarity

TODO

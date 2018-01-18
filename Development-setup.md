# Freesound Development Setup for Mac OSX / Ubuntu

TODO: add experimental Windows support notice with Bash for Win

## Getting the source code

We recommend you use [Git](https://git-scm.com/) to download the source code. For Mac you might already have it if you are using Xcode, otherwise you should download the most recent version from [here](https://git-scm.com/download/mac). For Linux there are distro-specific instructions [here](https://git-scm.com/download/linux). 

To clone repository from GitHub run following command in directory of your choice:

```
git clone git@github.com:MTG/freesound.git
```

## Installing python dependencies

### Python 2
For Mac we recommend using [Homebrew](http://brew.sh/) as a package manager. Once you installed it, to install python and pip run:

```
brew install python
```
For Ubuntu/Debian simply install them by running:
```
sudo apt-get install python python-pip
```

### Virtualenv (optional)

[virtualenv](http://www.virtualenv.org/) allows to maintain different python environments which can be useful when working on projects with different dependencies. If you are not be working with other python projects, you can skip it, however it is still recommended to use it. 

For Mac simply run
```
pip install virtualenv
```

For Ubuntu/Debian to install it globally run:
```
sudo -H pip install virtualenv
```

------------------------------------------
2. Virtualenv
   * `pip install -r requirements.txt`
3. Configuration
   * Settings 
     * `cp freesound/local_settings.example.py freesound/local_settings.py`
     * TODO: database necessary settings
   * Logging
     * `cp freesound/logger.example.py freesound/logger.py`
     * Change handler.file.filename to /var/log/freesound/debug.log 
     * `sudo mkdir -p /var/log/freesound`
     * `sudo chown $USER:$USER freesound`
   * Similarity
     * `cp similarity/similarity_settings.example.py similarity/similarity_settings.py`
   * Tag recommendations
     *

# Postgres
# Solr
# Processing (gearman)
# Gaia / similarity
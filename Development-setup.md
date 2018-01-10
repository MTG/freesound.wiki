# Webserver

0. Python, git
1. Git clone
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
Some local data sources, like 4chan, require a full-text search engine for keyword
search. 4CAT is currently compatible with the [Sphinx](https://sphinxsearch.com)
full-text search engine. We recommend using version 3.3.1 downloadable [here](https://sphinxsearch.com/downloads/current). 
You should make sure this Sphinx instance is running locally before enabling this data source.
Installing and running Sphinx:
1. [Download the Sphinx 3.3.1 source code](https://sphinxsearch.com/downloads/current).
2. Create a sphinx directory somewhere, e.g. in the directory of your 4CAT instance `4cat/sphinx/`. In it, paste all the unzipped contents of the sphinx-3.3.1.zip file you just downloaded (so that it's filled with the directories `api`, `bin`, etc.). In the Sphinx directory, also create a folder called `data`, and in this `data` directory, one called `binlog`.
3. Add a configuration file. You can generate one by running the `generate_sphinx_config.py` script in the folder `helper-scripts.py`. *Ensure that the desired datasources requiring Sphinx (e.g., 4chan, 8chan, 8kun) are enabled in Control Panel -> Settings -> Datasources* before running the script and following the instructions in their READMEs to create their respective SQL databases. After running `generate_sphinx_config.py`, a file called `sphinx.conf` will appear in the `helper-scripts` directory. Copy-paste this file to the `bin` folder in your Sphinx directory (in the case of the example above: `4cat/sphinx/bin/sphinx.conf`).
4. Generate indexes for the posts that you already collected (if you haven't run any scrape yet, you can do this later). Generating indexes means Sphinx will create fast lookup tables so words can be searched quickly. In your command line interface, navigate to the `bin` directory of your Sphinx installation and run the command `./indexer --all` (Linux) or `indexer.exe --all` (Windows). This should generate the indexes.
5. Finally, before executing any searches, make sure Sphinx is active by running `./searchd` (Linux) or `searchd.exe` (Windows) in your command line interface, once again within the `bin` folder.

[See the Sphinx docs for more information](http://sphinxsearch.com/docs/sphinx3.html#getting-started-on-linux-and-macos).

Note: As you add more data from your scrapes, you will need to rerun `indexer` to ensure the new data is searchable. We do this nightly on our own servers.

# Known Issues
- On Windows, you might encounter the error `The code execution cannot proceed because ssleay32.dll was not found` ([see also this page](https://www.sqlshack.com/getting-started-with-sphinx-search-engine/)). This can be solved by downloading Sphinx version 3.1.1. and copy-pasting the following files from the 3.1.1. `bin` directory to your 3.3.1 `bin` directory:
 - libeay32.dll
 - msvcr120.dll
 - ssleay32.dll
- On Linux, you might run into permission issues. Make sure to execute the scripts with the right user.

# Sphinx w/ Docker
Sphinx has been tested to work alongside the Docker setup. Development and testing may be done in the future to incorporate it natively.

## Step 1: set up 4chan, 8chun, and other datasources per individual instructions
### I.e., set up 4chan database in backend
```
docker exec -it 4cat_backend /bin/bash
cd datasources/fourchan/
psql --host=db --port=5432 --user=fourcat --dbname=fourcat -f database.sql
```
### Also update config.py if not done prior to installation
```
# edit config.py
DATASOURCES = {
  "4chan": {  # should correspond to PLATFORM in the data source's __init__.py
            "interval": 60,  # scrape interval for boards
            "boards": ["pol", "v", "lgbt", "k"],  # boards to scrape (and generally make available)
            "autoscrape": True,
            },
# backend will do scraping
docker cp config.py 4cat_backend:/usr/src/app/config.py
# frontend needs to know 4chan is active datasource
docker cp config.py 4cat_frontend:/usr/src/app/config.py
```

## Step 2: create sphinxsearch container
[Docker image here](https://hub.docker.com/r/macbre/sphinxsearch)
```
docker run -it --publish 9306 macbre/sphinxsearch:3.3.1 /bin/sh
```

## Step 3: create sphinx.conf
### Create sphinx.conf file per [above instructions](https://github.com/digitalmethodsinitiative/4cat/wiki/Installing-and-running-Sphinx-for-local-data-sources)

## Update sphinx.conf file
 - change sql_host to 4cat db container name `sql_host = db`
 - change listen host to 0.0.0.0 (not sure exactly why change is needed TBH)
 ```
 listen = 0.0.0.0:9213
 listen = 0.0.0.0:9306:mysql41
 ```
## Step 4: connect sphinx container to existing 4cat network 
`docker network ls`
`docker network connect network_id sphinx_container_id`

## Step 5: update datasources/fourchan/search_4chan.py
- change `MySQLDatabase` host to docker IP address
- found via inspecting 4cat docker network `docker network inspect 4cat_default`
- push to 4cat_backend

## Step 6: [setup sphinx per instructions inside container](https://github.com/digitalmethodsinitiative/4cat/wiki/Installing-and-running-Sphinx-for-local-data-sources)
```
# copy sphinx.conf file
docker cp sphinx.conf sphinx_container_id:/path/to/somewhere/
# connect to container
docker exec -it sphinx_container_id /bin/bash
# create data and data/binlog folders IN sphinx folder (sphinx-3.3.1/data/)
mkdir data
mkdir data/binlog
# run indexer
./indexer --all
# start searchd
./searchd

## Troubleshooting
- can check what sphinx is listening for  
`netstat -nlp`
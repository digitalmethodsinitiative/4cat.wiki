Some local data sources, like 4chan, require a full-text search engine for keyword
search. 4CAT is currently compatible with the [Sphinx](https://sphinxsearch.com)
full-text search engine. We recommend using version 3.3.1 downloadable [here](https://sphinxsearch.com/downloads/current). 
You should make sure this Sphinx instance is running locally before enabling this data source.
Installing and running Sphinx:
1. [Download the Sphinx 3.3.1 source code](https://sphinxsearch.com/downloads/current).
2. Create a sphinx directory somewhere, e.g. in the directory of your 4CAT instance `4cat/sphinx/`. In it, paste all the unzipped contents of the sphinx-3.3.1.zip file you just downloaded (so that it's filled with the directories `api`, `bin`, etc.). In the Sphinx directory, also create a folder called `data`, and in this `data` directory, one called `binlog`.
3. Add a configuration file. You can generate one by running the `generate_sphinx_config.py` script in the folder `helper-scripts`. *Ensure that the desired datasources requiring Sphinx (e.g., 4chan, 8chan, 8kun) are enabled in Control Panel -> Settings -> Datasources* before running the script and following the instructions in their READMEs to create their respective SQL databases. After running `generate_sphinx_config.py`, a file called `sphinx.conf` will appear in the `helper-scripts` directory. Copy-paste this file to the `bin` folder in your Sphinx directory (in the case of the example above: `4cat/sphinx/bin/sphinx.conf`).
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

## Step 1: Add database tables for 4chan, 8chun, and 8kun as desired (found in there respective `datasources/` folders, e.g. `datasources/fourchan/`).
There are README.md files with additional context in the `datasources` folders, but 4chan, 8chan, and 8kun all follow this setup.
### Example adding necessary tables for 4chan to the `fourcat` database
```
docker exec -it 4cat_backend /bin/bash
cd datasources/fourchan/
psql --host=db --port=5432 --user=fourcat --dbname=fourcat -f database.sql
```

## Step 2: create sphinx.conf
### Enable the desired datasources prior to creating the `sphinx.conf` file
Navigate to Control Panel -> Settings -> Datasources in 4CAT and enable the desired datasources.
![image](https://github.com/digitalmethodsinitiative/4cat/assets/32108944/f2a4fb43-8713-4d31-8fa6-4002e87f076a)

### Create sphinx.conf file
After enabling the desired datasources, you can create a `sphinx.conf` file.
- run `docker exec 4cat_backend python3 helper-scripts/generate_sphinx_config.py`
- copy the `sphinx.conf` file to host current directory in order to edit the file `docker cp 4cat_backend:/usr/src/app/helper-scripts/sphinx.conf ./`

### Update sphinx.conf file
 - ensure `sql_host` is the 4CAT database container name, e.g., `sql_host = db` (older 4CAT versions did not do this automatically)
 - change the `listen` hosts to `0.0.0.0` from `localhost` (allowing Sphinx to receive connections from other containers and, if desired, your host machine)
 ```
 listen = 0.0.0.0:9213
 listen = 0.0.0.0:9306:mysql41
 ```
## Step 3: create sphinxsearch container
[Docker image here](https://hub.docker.com/r/macbre/sphinxsearch)
```
docker run -it --publish 9306 --name 4cat_sphinx -d macbre/sphinxsearch:3.3.1 /bin/sh
```

## Step 4: connect sphinx container to existing 4cat network 
`docker network ls`
`docker network connect network_id sphinx_container_id`

## Step 5: Update Sphinx host setting in 4CAT
Edit the "Sphinx host" setting in 4CAT via Control Panel -> Settings -> 4CAT Tool Settings
- run `docker network inspect 4cat_default` after adding the sphinx container to the network and find the new sphinx container in the Container section and record the IPv4Address.
- edit the "Sphinx host" setting in the 4CAT Control Panel to the Sphinx IP address

### Note on older 4CAT versions
Prior to 2023-07, the host for Sphinx was hard-coded to run alongside 4CAT, but it must be updated for a Docker container setup.
The 4chan datasource alone must be edited. Change [this line in `datasources/fourchan/search_4chan.py`](https://github.com/digitalmethodsinitiative/4cat/blob/c2f04c60afb10027fdc178110cd27273e40e69c2/datasources/fourchan/search_4chan.py#L804) to the Sphinx container IP address.
- Change `MySQLDatabase` host (default is `localhost`) to docker IP address found via inspecting 4cat docker network `docker network inspect 4cat_default`. (You can copy the file to your host directory in order to edit via `docker cp 4cat_backend:/usr/src/app/datasources/fourchan/search_4chan.py ./` or edit directly in the container if desired.)
- after updating, copy to `4cat_backend` container (i.e., `docker cp datasources/fourchan/search_4chan.py 4cat_backend:/usr/src/app/datasources/fourchan/`)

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
- can check what sphinx is listening for by running the following in the sphinx container (`docker exec -it sphinx_container_id /bin/bash`)
`netstat -nlp`
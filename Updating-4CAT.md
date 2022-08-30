Occasionally new version of 4CAT are released with fixes as well as new data-sources and processors. Released are shown [here](https://github.com/digitalmethodsinitiative/4cat/releases) and recently new versions of 4CAT are being posted as imaged to [Docker Hub](https://hub.docker.com/repository/docker/digitalmethodsinitiative/4cat). You may wish to update to a new version.

Generally it should be easy to update from one version to another and may not require anything more than `git pull`, but some changes require update to python libraries, the 4CAT database, or other larger structural changes. In those instances a migrate script will be created [here](https://github.com/digitalmethodsinitiative/4cat/tree/master/helper-scripts/migrate) which can be run via `python helper-scripts/migrate.py`.

# Docker versions
For Docker, you can rebuild the images if you built from a local clone of the repository or pull a different version from [Docker Hub](https://hub.docker.com/repository/docker/digitalmethodsinitiative/4cat).

In earlier versions of 4CAT ([v1.25 February 2022 Snapshot](https://github.com/digitalmethodsinitiative/4cat/releases/tag/v1.25) and before), configuration options were stored in the `config.py` file instead of the database. If you made any changes to that file, you will want to copy it from your 4CAT container prior to recreating it via `docker cp 4cat_backend:/usr/src/app/config.py ./` to copy it to your current working directory.

## Local clone v1.26 and later
1. Stop 4CAT
    - `cd your/4cat/directory/`
    - `docker-compose down`
2. Get latest version of 4CAT
    - `git pull`
    - optionally: `git checkout COMMIT_ID` or `git checkout BRANCH_NAME`
3. Rebuild images/containers
    - `docker-compose -f docker-compose_build.yml up --build -d`

## Docker Hub v1.26 or later
1. Stop 4CAT
    - `cd your/4cat/directory/`
    - `docker-compose down`
2. Download the latest `docker-compose.yml` file [located here](https://github.com/digitalmethodsinitiative/4cat/blob/master/docker-compose.yml)
    - Optionally use a different version of 4CAT from Docker by editing the `latest` tag in `.env` to your desired tag found on Docker Hub
```
# 4CAT Version: Update with latest release tag or 'latest'
# https://hub.docker.com/repository/docker/digitalmethodsinitiative/4cat/tags?page=1&ordering=last_updated
DOCKER_TAG=latest
```
3. Check the latest `.env` file [located here](https://github.com/digitalmethodsinitiative/4cat/blob/master/.env) to ensure your existing `.env` does not require additional settings and edit as needed.
4. Run `docker-compose -f docker-compose.yml up -d`

## Docker PRIOR to v1.26
v1.26 migrated configuration settings from `config.py` to the database. Docker will lose those settings if you rebuild the image. If you never changed `config.py`, you can update per the instructions above. You may want to copy `config.py` from your 4CAT container prior to recreating it via `docker cp 4cat_backend:/usr/src/app/config.py ./` in case there are issues migrating. A migrate script was developed to move your `config.py` settings to the new database (where they will be permanent and editable via the 4CAT web interface).
1. Update the 4cat_backend
    - `docker exec -it 4cat_backend /bin/bash`
    - `git pull`
    - optionally: `git checkout COMMIT_ID` or `git checkout BRANCH_NAME`
    - `python3 4cat-daemon.py stop`
    - `python3 helper-scripts/migrate.py`
2. Update the 4cat_frontend
    - `docker exec -it 4cat_backend /bin/bash`
    - `git pull`
    - optionally: `git checkout COMMIT_ID` or `git checkout BRANCH_NAME`
    - `python3 helper-scripts/migrate.py`
3. Restart the containers
    - `cd your/4cat/directory/`
    - `docker-compose stop`
    - `docker-compose start`

# Update Manual Installation
1. Stop 4CAT
    - `python3 4cat-daemon.py stop`
    - ctrl + c to stop flask (or whatever you may be running)
2. Pull the version of 4CAT you would like to upgrade to from git
    - `git pull`
    - optionally: `git checkout COMMIT_ID` or `git checkout BRANCH_NAME`
3. Run the `migrate` script to check for any necessary updates
    - `python3 helper-scripts/migrate.py`.

# Known Issues
1. The `helper-scripts/migrate.py` script works based on a `.current-version` file that is created in the main 4CAT directory. This file is not maintained by Docker and is lost on rebuild. Normally this does not matter as Docker creates the environment itself, however, it is possible that necessary changes do not take place (particularly with the database). You can force migrate to run by deleting the `.current-version` file and running `helper-scripts/mirgate.py`. E.g.:
    - `docker exec -it 4cat_backend /bin/bash`
    - `python3 4cat-daemon.py stop`
    - `rm .current-version`
    - `python3 helper-scripts/migrate.py`
    - `python3 4cat-daemon.py start`
2. 4cat_frontend container crashes when running `python3 helper-scripts/migrate.py`. Sometimes updates can cause guinicorn/flask to fail and crash the container before migrate.py is complete. You may then need to rebuild the container via either the local or Docker Hub updates above. As long as migrate run on the 4cat_backend successfully any database corrections will have already been made.
   
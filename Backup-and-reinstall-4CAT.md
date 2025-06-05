# 4CAT Data structure


# Installing 4CAT using previous data
You may wish to redeploy 4CAT in the future using previously collected data. This can be done in principle though we of course cannot guarantee complete compatibility between datasets and analyses over time. As a general principle, we aim to keep the collected datasets as closely as possible to their original sources and we do not modify them. With that being said, sometimes the original sources modify their data and so datasets can contain different information depending on when they were collected.

### Required data
The two most important pieces needed are your 4CAT database and the accompanying dataset files. There is also a version file that will let the migrate process know from what version your previous 4CAT instances needs to be updated.

#### Docker Install
1. 4CAT database: stored in the Docker volume listed under `db` service in the `docker-compose.yml` file used (default name is `4cat_db`)
2. 4CAT dataset files: stored in the Docker volume listed under `backend` and `frontend` services in the `docker-compose.yml` file used (default name is `4cat_data`)
3. 4CAT `config/.current-version` file: stored in the Docker volume listed under `backend` and `frontend` services in the `docker-compose.yml` file used (default name is `4cat_share`)

If you still have these volumes, you can download a new `.env` file and new `docker-compose.yml` file and install normally. If the volumes have not been deleted from Docker and are named them same as in your new `docker-compose.yml` file, then when setting up the new 4CAT instance, the installation process should use these existing files (`docker volume ls` or `docker system df -v` to find more information). If you have copied/moved the volumes from a different source/system, you can modify the `docker-compose.yml` file to point to the directory containing those files (e.g. `/path/to/local/dir:/usr/src/app/data/` for the `4cat_data` volume). Use `docker-compose pull` to ensure you have the desired version (as you define in `.env`) and `docker-compose up -d` to redeploy 4CAT.

#### Manual Install
1. 4CAT database: this PSQL database was created by you; edit the `config/config.ini` file database section to connect to this database
2. 4CAT dataset files: files are stored in the `path_data` folder listed in the `config/config.ini` file
3. 4CAT `config/.current-version` file: file stored in your 4CAT working directory in the config folder: `config/.current-version`.
Once you have these files, you can upgrade by [following these instructions](https://github.com/digitalmethodsinitiative/4cat/wiki/Upgrading-4CAT#manual-installation). The `migrate.py` step will ensure you database is upgraded from the version listed in `.current-version`.
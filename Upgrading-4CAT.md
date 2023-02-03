If you have already installed 4CAT and want to upgrade to the [latest release](https://github.com/digitalmethodsinitiative/4cat/releases), you can use the following methods:

## When running 4CAT inside Docker containers

### Via the web interface

1. Log in with an admin account
2. Navigate to the 'Control Panel' via the navigation bar at the top of the interface
3. Click the 'Restart or Upgrade' button at the top
4. If a new version is available, click the 'Upgrade' button. Make sure to carefully read the instructions on the page first.

### Via the command line

1. Navigate to the folder in which the `docker-compose.yml` file you used to build the containers is contained
2. Replace the `.env` and `docker-compose.yml` files with their latest versions. You can find these in the .zip file you download via the [releases](https://github.com/digitalmethodsinitiative/4cat/releases) page.
3. Run the `docker-compose down` command to stop the existing containers
4. Run the `docker-compose up -d` command to restart the containers and make them install the latest versions

## When running 4CAT outside of a container

1. Open a terminal and navigate to the folder 4CAT is running from
2. (Optionally) activate the virtual environment
3. (Optionally) Stop the 4CAT back-end daemon (when running non-interactively) with `python3 4cat-daemon.py stop`
4. Run `python3 helper-scripts/migrate.py --release --restart` and follow the instructions


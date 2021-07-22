Some local data sources, like 4chan, require a full-text search engine for keyword
search. 4CAT is currently compatible with the [Sphinx](https://sphinxsearch.com)
full-text search engine. We recommend using version 3.3.1 downloadable [here](https://sphinxsearch.com/downloads/current). 
You should make sure this Sphinx instance is running locally before enabling this data source.
Installing and running Sphinx:
1. [Download the Sphinx 3.3.1 source code](https://sphinxsearch.com/downloads/current).
2. Create a sphinx directory somewhere, e.g. in the directory of your 4CAT instance `4cat/sphinx/`. In it, paste all the unzipped contents of the sphinx-3.3.1.zip file you just downloaded (so that it's filled with the directories `api`, `bin`, etc.). In the Sphinx directory, also create a folder called `data`, and in this `data` directory, one called `binlog`.
3. Add a configuration file. You can generate one by running the `generate_sphinx_config.py` script in the folder `helper-scripts.py`. Ensure that the datasources requiring Sphinx (4chan, 8chan, 8kun) are already listed in your config.py file before running the script and follow the instructions in their READMEs to create their respective SQL databases. After running `generate_sphinx_config.py`, a file called `sphinx.conf` will appear in the `helper-scripts` directory. Copy-paste this file to the `bin` folder in your Sphinx directory (in the case of the example above: `4cat/sphinx/bin/sphinx.conf`).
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
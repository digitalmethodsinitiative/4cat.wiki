# Data sources
 
4CAT is a modular tool. Its modules come in two varietes: data sources and processors. This article covers the former.

Data sources are a collection of workers, processors and interface elements that extend 4CAT to allow scraping, processing and/or retrieving data for a given platform (such as Instagram, Reddit or Telegram). 4CAT has APIs that can do most of the scaffolding around this for you so data source can be quite lightweight and mostly focus on retrieving the actual data while 4CAT's back-end takes care of the scheduling, determining where the output should go, et cetera.

Data sources are defined as an arbitrarily-named folder in the `datasources` folder in the 4CAT root. It is recommended to use the datasource ID (see below) as the data source folder name. However, since Python files included in the folder will be included as modules by 4CAT, folder names should be allowed as module names. Concretely this means (among other things) that data source folder names cannot start with a number (hence the `fourchan` data source).

*WARNING:* Data sources in multiple ways can define arbitrary code that will be run by either the 4CAT server or client-side browsers. Be careful when running a data source supplied by someone else.

A data source will at least contain the following:
* An `__init__.py` containing data source metadata and initialisation code
* A *search worker*, which can collect data according to provided parameters and format it as a CSV or NDJSON file that 4CAT can work with.

It may contain additional components:
* Any [processors](https://github.com/digitalmethodsinitiative/4cat/wiki/How-to-make-a-processor) that are specific to datasets created by this data source
* Views for the web app that allow more advanced behaviour of the web tool interface
* Database or Sphinx index definitions

The instructions below describe how to format and create these components (work in progress!)

## Initialisation code
The data source root should contain a file `__init__.py` which in turn defines the following:
```
DATASOURCE = "datasource-identifier"
```
This constant defines the data source ID. This is most importantly used in `config.py` to enable the data source.

```
def init_datasource(database, logger, queue, name):
    pass
```
This function is called when 4CAT starts, if the data source is enabled, and should set up anything the data source needs to function (e.g. queueing any recurring workers). A default implementation of this function can be used instead (and when defining your own, it is advised to still call it as part of your own implementation):
```
from backend.lib.helpers import init_datasource
```

## Search workers
The search worker is run when a dataset is created by someone, and collects the data for that dataset (i.e. the posts from the platform matching the given dataset parameters), writing it to the dataset result file. It is contained in an arbitrarily named Python file in the data source root (we recommend `search_[datasource].py`). The file should define a class that extends `backend.abstract.search.Search`. This class should define the following attributes and methods:

### Attributes

* `str type`: Identifier used by the scheduler to know what code to run for jobs for this data source. Should be `[datasource-id]-search`, `datasource-id` being equal to the ID defined in `__init__.py`.
* `str extension`: Optional. The extension (format) of the output data file. If omitted, `csv` is assumed; the other format currently supported is `ndjson`. Using any other extension will result in a `NotImplementedError` being raised.
* `int max_workers`: Optional, default 1. The amount of search workers that may run in parallel for this data source. Usually, you want to keep this at 1, unless you are confident your server can handle multiple parallel workers of this type.
* `dict options`: Optional, default empty. Defines parameters that can be configured when querying this data source. These can be defined via a dictionary here, or via the `get_options()` method: see [Input fields for data sources and processors](https://github.com/digitalmethodsinitiative/4cat/wiki/Input-fields-for-data-sources-and-processors) for more information.

### Methods

* `validate_query(dict query, Request request, User user) -> dict`: Called statically by the web tool whenever a new dataset is created by someone. `query` contains the form fields as set in the web interface; this method should return a sanitised version of that query, containing only fields and values relevant to this search worker. On invalid input, a `backend.lib.exceptions.QueryParametersException` should be raised which will prompt the one creating the dataset to change their input and resubmit.
* `get_search_mode(self, dict query) -> str`: Optional. Should return `simple` or `complex`, determining what method will be called to actually retrieve data for a query. The `query` parameter is equivalent to the return value of `validate_query()`. By default, returns `complex` if `query` contains either `body_match` or `subject_match` parameters.
* `get_posts_simple(self, dict query) -> list`: Takes a set of `query` parameters (equivalent to the return value of `validate_query()` and uses that to retrieve a list of items. The method should return a list of dictionaries, each dictionary being a field -> value map where each field corresponds to a column in the final csv file for the dataset. Alternatively, if the output format for the search worker is set to `ndjson`, items can be objects of arbitrary structure as long as they can be serialised as JSON.
* `get_posts_complex(self, dict query) -> list`: Equivalent to `get_posts_simple()`, but will be called if `get_search_mode()` returns `complex`.
* `after_search(self, list posts) -> list`: Optional. If defined, this will be called after all posts have been retrieved with the methods listed above and, if appropriate, any sampling or such. This method should return a list of posts, like `get_posts_*`. You can use it to e.g. perform additional post filtering or processing should your data source require it.
* `get_options(cls, parent_dataset, user) -> dict`: Optional. If defined, this will be called to determine the options displayed in the 4CAT web interface when querying the data source, analogous to the `options` class property (this method overrides that property, if present). See [Input fields for data sources and processors](https://github.com/digitalmethodsinitiative/4cat/wiki/Input-fields-for-data-sources-and-processors) for more information. 

The standard data source allows for various methods of retrieving posts; simply per post, or all posts in a thread containing a matching post, or a random sample (see e.g. `/datasources/fourchan/webtool/query-form.html`). The following three methods allow this to happen. If your data source does not allow for these retrieval modes, you can define these as stubs (i.e. `pass`).
* `fetch_posts(self, list post_ids) -> list`: Should be used by `get_posts_*()` to retrieve the actual item data. Takes a list of `post_ids` and retrieves data for those post IDs, e.g. via an API or a local database.
* `fetch_threads(self, list thread_ids) -> list`: Retrieves all posts for the given `thread_ids`.
* `get_thread_lengths(self, list thread_ids, int min_length) -> dict`: Should return a dictionary with thread IDs as keys and amount of posts per thread as values, for all threads with at least `min_length` posts.

Additionally, because search workers are (after a fashion) architecturally equivalent to processors, they have access to all the attributes a processor has access to, e.g. `dataset`. See the page for [processors](https://github.com/digitalmethodsinitiative/4cat/wiki/How-to-make-a-processor) for more information on these.

## Web Tool Interface
People can use 4CAT to create new datasets with your data source. To this end, the data source should define an interface through which dataset parameters may be set via the `options` property or `get_options()` method (see above). Data sources can additionally contain a folder `webtool` with the following files:

* `tool.js`: Optional. This file will be loaded when the data source is selected in the web interface and can run arbitrary Javascript code to enhance your query form's behaviour.
* `views.py`: Optional. This can define additional views for the 4CAT Flask app. Any function defined in this file will be available as a view via `/api/datasource-call/[datasource-id]/[function name]/`. Functions should have the signature `function(request, user, **kwargs)`: `request` and `user` are objects supplied by Flask, `**kwargs` is all HTTP GET parameters as keyword arguments. The function should return an object (remember that in Python everything is an object), which will be serialised as JSON as the view output.
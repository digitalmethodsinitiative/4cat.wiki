# Data sources

4CAT is built on the concept of data sources. A data source represents a searchable forum, where a forum can mean
anything from an imageboard to a traditional phpBB or vBulletin forum to a weblog or a Facebook page. The 
unifying characteristic of these web entities is that they can be represented as data structures built around
threads that have posts attached to them:

- On an image board, the thread would tie together the OP with any replies
- On a forum, the thread would be the forum thread, linking any posts within it together
- For a blog post, the thread would be the blog post and is replies
- A Facebook page would have each post with replies to it as a thread

A thread thus is a collection of metadata, to which all posts refer. Generally, this translates to a database
structure akin to the following:

## Threads
|Field    |Purpose                           |
|---------|----------------------------------|
|id       |Thread ID                         |
|id_seq   |Sequential ID (internal)          |
|timestamp|Timestamp of first post           |
|board    |Name of forum or board.           |

These fields are required; depending on the affordances of the data source, other fields such as the number of replies, the timestamp the thread was deleted, et cetera, may be added as well.

## Posts
|Field    |Purpose                           |
|---------|----------------------------------|
|id       |Post ID.                          |
|thread_id|ID of thread this post belongs to |
|id_seq   |Sequential ID (internal)          |
|timestamp|When the post was created         |
|author   |Name or identifier of post author |
|subject  |Post subject (may be empty)       |
|body     |Post contents                     |

Again, these are the fields 4CAT expects, but other fields may be added depending on the data source's affordances.

## Files

The data source is defined as a folder within the `datasources` folder in the 4CAT root. This folder can contain any worker definition (see `backend/README.md`) but *should* contain the following files:

- `database.sql`: Definitions for the data source's database tables, if applicable. If you store data locally and want to use the `backend.abstract.search` search class, this should define at least two tables, one for
  threads and one for posts, ideally following the `posts_[platform]` and `threads_[platform]` naming convention.

- `sphinx.conf`: Definitions for post and thread sources for this data source to be used by Sphinx for searching, if applicable. Should follow the `[platform]_posts` and `[platform]_threads` naming conventions. Usually these are the only two sources you need to configure.

- `__init__.py`: Should contain an `init_datasource` function that is called with `database`, `logger`, `queue`
  and `name` as arguments when the data source is registered when the 4CAT backend starts. You can use this to
  queue initial scrapes, for example. A default method which you may import for this purpose is available from
  `backend.lib.helpers.init_datasource`.

  This file should also define a constant `PLATFORM` that contains the internal identifier for this platform. This
  is used (among other things) to look up further platform settings defined in `config.py`; the key used for the
  platform's settings in there should be equal to the value of this constant.

- `search.py`: The search query handler. Will usually inherit from the abstract class
  `backend.abstract.string_query.StringQuery`. The following three methods need to be defined to fit with the rest
  of your data source configuration:

  - `fetch_posts(post_ids)`: Takes a list of Post IDs as an argument, and should return a list of posts (as 
    dictionaries representing their database records)
  - `fetch_threads(thread_ids)`: Similar to `fetch_posts`, but should return all posts for the given Thread IDs.
  - `fetch_sphinx(where, replacements)`: Gets a list of matching posts from Sphinx, returning a list of posts 
    (each as a dictionary with the `thread_id` and `post_id` keys). `where` contains a drop-in WHERE clause 
    (minus the `WHERE` keyword itself) for the SphinxQL query; `replacements` contains values for any parameters
    in `where` that should be parsed by the SphinxQL database handler.

- You may also define scrapers. You can inherit from `backend.scraper.BasicJSONScraper` if your data can be
scraped as JSON. Scrapes may be initially queued via `init_datasource`; the default implementation of that method
queues a job of the type `[platform]-board` that repeats every n seconds, where n is equal to the `interval` 
setting configured for the platform in `config.py`.

- Furthermore you can add workers inheriting from `backend.abstract.postprocessor.BasicPostProcessor`. These will 
be available as analysis options in the web interface, like any workers in the `backend/postprocessors` folder, 
but only for datasets that were extracted from this particular data source.

Take a look at the default data sources to see how this works in practice. The `fourchan` data source implements
all of the above and contains comments to explain what's going on. `eightchan` furthermore is a good example of a data source that takes most of its functionality from another, similar data source.
4CAT allows exploring and annotating datasets within a customisable Webpage. The idea of 4CAT's 'Explorer' is that it presents posts and annotation fields in a more convenient and legible manner than spreadsheet software. The Explorer also answers to 4CAT's call for ['traceability'](https://deliverypdf.ssrn.com/delivery.php?ID=931009020100121074091106082111010098096084018006060085124106030024105022086027082096056033123048021034111125082090099106072093123076062000041116084093030104065094123005012001092093088094119087093108066081095015114076114007018102067026030084112081088099&EXT=pdf&INDEX=TRUE) whereby one can navigate between micro- and macro-views on a dataset. 

To access the Explorer, click the "Explore & Annotate" button on the top-left of a dataset page. This will show the first posts from your data collection.

<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/explorer1.png"></p>

## Annotate your data
The bottom-right of the Explorer page features the annotation controls. If no annotation fields have been added yet, it is not . To add a new annotaton fields, click 'Edit fields'.

<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/explorer2.png"></p>

Clicking 'New field' in the field editor will add a new annotation field. The 'Label' field determines the name, the 'Input type' dropdown what type of annotation field this should be, and 'Options' determines possible pre-selected options.

Currently you can choose between a text field, a large text field (textarea), a dropdown, and checkboxes.

<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/explorer3.png"></p>

Clicking 'Apply' will save your annotation fields to the database and apply them to the page. After this, you can thus safely close the page - the annotation fields will stay. Note that changing the input type of existing annotation fields will delete any old values you've already saved.

After applying, you can click 'Show annotations' to show the annotation fields for every post. When you have made changes, you can save the annotations to the database by clicking 'Save annotations'. You can collaborate with others by annotating posts on different pages. Any new changes to existing annotations will override the old ones.

<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/explorer4.png"></p>

If you check 'Also write to dataset', 4CAT will create a .csv file with the original data plus your annotations. This can take a while for large datasets, so be sure to only do this when you're done annotating.

## Add custom fields
By default, the Explorer shows the author, thread ID, post ID, timestamp, and body for every post. However, it can be useful to show additional information from your dataset. 4CAT therefore allows to customise what data is shown per data source. To do so, make sure there is a directory called `explorer` in the data source's folder within `datasources/` (e.g. `datasources/reddit/explorer/`). In it, make a JSON file with the name of the data source appended by `-explorer.json` (e.g. `datasources/reddit/explorer/reddit-explorer.json`). This JSON file provides any custom values. The format looks like this:

```
{
    "original_key1": "{{ column_to_use1 }}",
    "original_key2": "Label: {{ column_to_use2 }}
}
```
The keys will be the title of the field (shown on mousehover) and the value represents what is actually shown. With the curly brackets you can retrieve a value from a specific column or key in your original dataset. For instance, `{{ subreddit }}` will retrieve the value of the `subreddit` column for the respective post. You can also insert HTML to add things like icons or anchor tags. For instance, we added the following custom fields, links, and icons for Reddit datasets:
```
{
	"subreddit": "<a href='https://reddit.com/r/{{subreddit}}' target='__blank'>r/{{subreddit}}</a>",
	"score": "<i class='fas fa-arrow-up'></i> {{score}} <i class='fas fa-arrow-down'></i>",
	"external_url": "https://reddit.com/r/{{subreddit}}/comments/{{thread_id}}/comment/{{id}}",
	"image": "{{ image_file }}",
	"subject": "{{ subject }}",
	"subject_url": "<a href='{{ url }}'>{{ domain }}</a>"
}
```
The values from the `author`, `thread_id`, `id`, and `body` columns will be shown by default, but can be overwritten or hidden. Some fields moreover have special rules:
- Adding an `external_url` will add a link to the original post. This might not be available when the data was pseudonymised.
- Adding an `image` field with an image URL as a value will add an image to the post.
- Adding an `images` field that uses a column with comma-separated image URLs as a value will add multiple images to the post.

## Customise the look
You can add custom CSS for different data sources. To do so, make sure there is a directory called `explorer` in the data source's folder within `datasources/` (e.g. `datasources/reddit/explorer/`). In it, make a CSS file with the name of the data source appended by `-explorer.css` (e.g. `datasources/reddit/explorer/reddit-explorer.css`). This CSS file can be edited to override the original formatting from `webtool/static/css/explorer.css`. As such, it is possible to mimic the look and feel of the website the data is derived from. For instance, we created the following look for Reddit posts:
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/explorer5.png"></p>

4CAT's Explorer allows you to explore and annotate datasets in an environment similar to the one of the original data source source. For example, the Explorer will render a collected tweet as an HTML object with images, names, clickable links, and retweet metrics. Much better than starting at a row in Excel! To access the Explorer, click the `Explore & annotate` button on the dataset page.

**Note for admins: Settings for the Explorer can be found at `Control panel`->`Settings`->`Explorer`.**

The Explorer shows the first items from your dataset by default. You can also *sort* the dataset via any of its fields by using the dropdown. The example below shows the Explorer view of a dataset collected from Twitter/X via [Zeeschuimer](https://github.com/digitalmethodsinitiative/zeeschuimer), here sorted by the default dataset order.

<img src="https://github.com/user-attachments/assets/54392289-3e59-42ed-b64f-485e53ec322f" width="800">

Not all data sources have Explorer templates; check [this folder](https://github.com/digitalmethodsinitiative/4cat/tree/master/webtool/templates/explorer/datasource-templates/) for supported data sources.  If no template is present, a generic template is used, which shows the `id`, `thread_id`, `timestamp`, `author`, `subject`, and `body` fields of uploaded items.

<img src="https://github.com/user-attachments/assets/a579980a-f4dc-434f-a594-986122af1426" width="600">

## Anonymisation
When a dataset is anonymised, the Explorer will also only show anonymised items and removes any links to the original post. This enables ethical research practices while retaining other contextual information. The example below shows an anonymised Tumblr dataset. Note: some fields may still contain personal data.

<img src="https://github.com/user-attachments/assets/2308fa47-9955-4352-8959-2e06802b89b8" width="800">

## Annotate your data
The Explorer allows adding manual annotations per item. Annotations can range from messy field notes to structured categories. The values are added to the dataset and can function as input for processors.

To make an annotation, you first need an *annotation field*. On the top of the Explorer page, click `Edit fields` to add, change, and delete annotation fields. You must insert a `Label` and choose the type of annotation. The following types are currently supported:
- *Text*: a simple text input.
- *Text (large)*: a larger text input.
- *Single choice*: a dropdown menu that lets you select one option.
- *Multiple choice*: checkboxes where you can select multiple options.

Clicking `Apply` will save your annotation fields and apply them to the page.

<img src="https://github.com/user-attachments/assets/fd70945e-b5f3-46e9-883c-2a3b8dd2b73f" width="800">

After applying, you can click `Show annotations` to show the annotation fields for every item in your dataset. Annotations save automatically after you edited them. You can also use the `Save annotations` button on the top of the page to be sure. Annotations can be made simultaneously by different users, but new changes will override old ones.

Annotations are shown as new columns when you download or preview the dataset on the dataset overview page. You can also use these annotation columns in processors that ask for column values, for instance by using a filtering processor that removes post with a certain annotation value.

## Let a processor annotate your data
On top of manual annotations, some processors can also be used to add fields to the collected data. For example, most LLM processors can be used to add annotations to the parent dataset. Processor-made annotations function the same as human-made annotations: you can view and edit them in the Explorer and use them in further processors.

<img src="https://github.com/user-attachments/assets/a646034f-747d-43e3-b012-d917a8ed66c1" width="600">

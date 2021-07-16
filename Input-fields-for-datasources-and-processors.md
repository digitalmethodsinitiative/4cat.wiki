4CAT offers a range of input options you can use when configuring a datasource or processor. Here we outline how to use these.

## Adding an input field
The input fields should be inserted in with an `options` dictionary in the class definition of your datasource or processor. Make sure to import the UserInput script:

```
from backend.abstract.processor import BasicProcessor
from common.lib.helpers import UserInput

class SuperCoolProcessor(BasicProcessor):
    """
    A dummy processor to show input fields.
    """
    type = "dummy-processor"
    title = "Dummy Processor"
    extension = "csv"

    options = {
		"sample-input": {
			"type": UserInput.OPTION_TEXT,
			"default": "",
			"help": "A sample text input",
			"tooltip": "This text will show when hovering over the question mark."
		}
	}
    
    ...
```
This will show the following input field:

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input1.png"></p>
</kbd>

The general options for the `options` dictionary include:
- `type`: The type of processor (explained below):
  - `OPTION_TEXT`
  - `OPTION_TEXT_LARGE`
  - `OPTION_CHOICE`
  - `OPTION_MULTI`
  - `OPTION_MULTI_SELECT`
  - `OPTION_INFO`
  - `OPTION_DATERANGE`
  - `OPTION_DIVIDER`
  - `OPTION_FILE`
- `default`: The default value if nothing is inserted.
- `help`: The text to be displayed next to the input field.
- `tooltip`: Creates a question mark button which will show this text when hovering over it.
- `min`: The minimum insertable value.
- `max`: The maximum insertable value.

### OPTION_TEXT
A simple text input field as shown above. Useful for strings or numbers. Example:
```
"sample-text-input": {
	"type": UserInput.OPTION_TEXT,
	"default": "",
	"help": "A sample text input",
	"tooltip": "This text will show when hovering over the question mark."
}
```
<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input2.png"></p>
</kbd>

### OPTION_TEXT_LARGE
The same as `OPTION_TEXT`, but with a larger `textarea`.
```
"sample-text-large-input": {
	"type": UserInput.OPTION_TEXT_LARGE,
	"default": "",
	"help": "A sample text input",
	"tooltip": "Text to show as placeholder."
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input7.png"></p>
</kbd>

### OPTION CHOICE
An input field for a simple dropdown. Create an `options` dictionary to list the options. Example:
```
"sample-choice-input": {
	"type": UserInput.OPTION_CHOICE,
	"help": "A sample choice input.",
	"tooltip": "This text will show when hovering over the question mark.",
	"options": {
		"option1": "option1",
		"option2": "option2",
		"option3": "option3",
	} 
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input10.png"></p>
</kbd>

### OPTION_MULTI
An input field for multiple checkmarks. Create an `options` dictionary to list the options. Example:
```
"sample-multi-input": {
	"type": UserInput.OPTION_MULTI,
	"default": "",
	"help": "A sample multi input",
	"tooltip": "This text will show when hovering over the question mark.",
	"options": {
		"option1": "Option 1",
		"option2": "Option 2",
		"option3": "Option 3"
	}
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input3.png"></p>
</kbd>

### OPTION_MULTI_SELECT
A scrollable multi-select field. Useful for input fields with a lot of different options. Use an `options` dictionary to list the options. Clicking the checkmarks shows labels below the list. These can be clicked to be deselected.
```
"sample-multi-select-input": {
	"type": UserInput.OPTION_MULTI_SELECT,
	"default": "",
	"help": "A sample multi select input",
	"tooltip": "This text will show when hovering over the question mark.",
	"options": {
		"option1": "Option 1",
		"option2": "Option 2",
		"option3": "Option 3",
		"option4": "Option 4",
		"option5": "Option 5",
		"option6": "Option 6",
		"option7": "Option 7",
		"option8": "Option 8",
		"option9": "Option 9"
	}
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input4.png"></p>
</kbd>

### OPTION_INFO
Not an input, but can be used to add extra explanation to your processor or dataset.
```
"sample-info-input": {
	"type": UserInput.OPTION_INFO,
	"help": "A sample info input. Add your explanatory text here.",
	"tooltip": "This text will show when hovering over the question mark."
}
```

### OPTION_DATERANGE
An input date for a date range.
```
"sample-date-range-input": {
	"type": UserInput.OPTION_DATERANGE,
	"default": None,
	"help": "A sample date range input",
	"tooltip": "This text will show when hovering over the question mark."
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input6.png"></p>
</kbd>

### OPTION_DIVIDER
Not an input, but can be used for a horizontal dividing line.
```
"divider": {
	"type": UserInput.OPTION_DIVIDER
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input8.png"></p>
</kbd>

### OPTION_FILE
A file input field.
```
"data_upload": {
	"type": UserInput.OPTION_FILE,
	"help": "File"
}
```

<kbd>
<p><img src = "https://raw.githubusercontent.com/digitalmethodsinitiative/4cat/master/common/assets/github-screenshots/screenshot-input9.png"></p>
</kbd>
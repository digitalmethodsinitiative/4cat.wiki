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




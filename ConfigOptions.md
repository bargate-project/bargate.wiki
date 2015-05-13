# Bargate Config Options

## DEBUG
* **Required**: No
* **Expected value**: True or False
* **Type**: Flask config option

Set to True to enable verbose debug logging 

## DEBUG_TOOLBAR
* **Required**: No
* **Expected value**: True or False
* **Type**: Flask config option

Set to True to enable the Flask Debug Toolbar. **DO NOT USE THIS IN PRODUCTION.** This exposes SECRET_KEY and ENCRYPT_KEY which nobody but the system administrator should know (and not even then really). The Flask debug toolbar is documented here: https://flask-debugtoolbar.readthedocs.org/en/latest/
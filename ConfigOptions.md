# Bargate Config Options

## DEBUG
* **Required**: No
* **Expected value**: True or False
* **Type**: Flask config option
* **Default**: False

Set to True to enable verbose debug logging 

## DEBUG_TOOLBAR
* **Required**: No
* **Expected value**: True or False
* **Type**: Flask config option
* **Default**: False

Set to True to enable the Flask Debug Toolbar. **DO NOT USE THIS IN PRODUCTION.** This exposes SECRET_KEY and ENCRYPT_KEY which nobody but the system administrator should know (and not even then really). The Flask debug toolbar is documented here: https://flask-debugtoolbar.readthedocs.org/en/latest/

## DEBUG_FULL_ERRORS
* **Required**: No
* **Expected value**: True or False
* **Type**: Flask config option
* **Default**: False

When errors are generated from the SMB server most of the time Bargate redirects the user to the parent folder and shows a simplified error message, but this can hide the real error. To prevent this behaviour set DEBUG_FULL_ERRORS to True and all errors will print a full error stack trace. 
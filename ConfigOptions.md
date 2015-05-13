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
* **Type**: Bargate specific config option
* **Default**: False

Set to True to enable the Flask Debug Toolbar. **DO NOT USE THIS IN PRODUCTION.** This exposes SECRET_KEY and ENCRYPT_KEY which nobody but the system administrator should know (and not even then really). The Flask debug toolbar is documented here: https://flask-debugtoolbar.readthedocs.org/en/latest/

## DEBUG_FULL_ERRORS
* **Required**: No
* **Expected value**: True or False
* **Type**: Bargate specific config option
* **Default**: False

When errors are generated from the SMB server most of the time Bargate redirects the user to the parent folder and shows a simplified error message, but this can hide the real error. To prevent this behaviour set DEBUG_FULL_ERRORS to True and all errors will print a full error stack trace. 

## SECRET_KEY
* **Required**: Yes
* **Expected value**: Variable length quoted String
* **Type**: Flask config option
* **Default**: Empty string

This is the key used to sign client-side cookies. This key must never be revealed to anybody. If you are using multiple Bargate instances behind a round-robin load balancer than this key must match on all instances so that either server will accept the client side cookie.

The longer the key the better (like any password).

## ENCRYPT_KEY
* **Required**: Yes
* **Expected value**: 32-character quoted String
* **Type**: Bargate specific config option
* **Default**: Empty string

This is the key used to encrypt the user's password. This key is even more important than SECRET_KEY and must never be revealed to anybody. If you are using multiple Bargate instances behind a round-robin load balancer than this key must match on all instances so that either server will be able to decrypt the user's password for use on the SMB server. 

## KRB5_DOMAIN
* **Required**: No (Yes if using Kerberos authentication)
* **Expected value**: Quoted string
* **Type**: Bargate specific config option
* **Default**: 'localhost.localdomain'

The Kerberos domain name. If you use Active Directory this is the "domain name" of Active Directory. 

## KRB5_SERVICE
* **Required**: No (Yes if using Kerberos authentication)
* **Expected value**: Quoted string
* **Type**: Bargate specific config option
* **Default**: 'krbtgt/localdomain'

When using Kerberos authentication you need to set the "service principal" which usually is 'krbtgt/domain-name'. For example for soton.ac.uk the krb5 service is 'krbtgt/soton.ac.uk'. Future versions of Bargate will attempt to build this for you if KRB5_SERVICE is not set but KRB5_DOMAIN is.

## SMB_WORKGROUP
* **Required**: No
* **Expected value**: Quoted string
* **Type**: Bargate specific config option
* **Default**: 'MSHOME'

The legacy domain name or workgroup to use when authenticating to an SMB server.

When connecting to a SMB/CIFS server you send the username, password and "workgroup" (which is today called the 'legacy domain name' when joined to Active Directory). This is often called the "NetBIOS domain name" as well. Set this parameter to your domain's "legacy" domain name. 

## MAX_CONTENT_LENGTH
* **Required**: No
* **Expected value**: Integer
* **Type**: Bargate specific config option
* **Default**: 268435456 (256MB)

This parameter sets the maximum file upload size in bytes. Since the config file is a Python file you can write "256 * 1024 * 1024" to set it to 256MB to make future changes easier. 
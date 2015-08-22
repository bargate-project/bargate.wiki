# Shares configuration

Bargate should be configured with a series of server and share combinations to present to the users, otherwise only the 'custom' (i.e. enter manually) share system is available. These shares are configured in the shares config file, usually /etc/bargate/shares.conf (this path is configured via the [SHARES_CONFIG](./ConfigOptions#shares_config) parameter). 

The shares config file uses the INI format (specifically, Python's [ConfigParser format](https://docs.python.org/2/library/configparser.html)). The file is broken up into sections, each section representing an SMB share. The syntax for each section is as follows:

```ini
[personal]
url = /personal
path = smb://filestore.soton.ac.uk/Users/%USERNAME%/
menu = home
display = Home
```
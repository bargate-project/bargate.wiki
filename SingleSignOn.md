# Single Sign On (SSO) with Bargate

The most asked question for Bargate is "Does it support SSO?". By this it is meant can you logon to bargate with an existing SAML token or CAS token or similar. The short answer is no. This page serves to explain why, and how bargate uses the password given to it.

Bargate is essentially a CIFS to HTTP/HTML gateway. It authenticates to CIFS servers as the user who is logged in and with their password. It does this by encrypting the user's password upon logon and storing it in the user's session (which is itself encrypted and signed) in the browser (via a cookie). 
# Secure communication (HTTPS)

HTTPS can be configured in Tomcat/Jetty.
If webSpoon is deployed to Tomcat, please refer to [here](https://help.pentaho.com/Documentation/6.1/0P0/150/030/000).

# User authentication

webSpoon itself does not have a user authentication function.
Instead of implementing the function to webSpoon, it looks more reasonable to deploy webSpoon to the BI server's Tomcat and let the PUC do the user authentication for webSpoon users.
It is still needed to investigate exactly how to integrate the Pentaho's authentication with webSpoon.

# File access control

## Restrict access to the file system of the server

As some users have already noticed, webSpoon users can browse the file system of the server and can access files/directories that can be accessible by the user who runs webSpoon.
For example, if the root user runs webSpoon, webSpoon users can read/write all files of the server.

Immediate solutions for this issue are

* Containerize webSpoon (e.g., Docker) and isolate from the outside
* Run webSpoon in a chrooted Tomcat

## Access control to Kettle files

Pentaho Enterprise Repository offer a user authentication and a fine-grained access control to Kettle files.
For this reason, the author (@HiromuHota) recommends using Pentaho Enterprise Repository in webSpoon.
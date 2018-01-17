![Secure webSpoon](images/Secure_webSpoon.png)
*Reference architecture of secure webSpoon*

# Secure communication (HTTPS)

HTTPS can be configured in Tomcat/Jetty.
If webSpoon is deployed to Tomcat, please refer to [here](https://help.pentaho.com/Documentation/6.1/0P0/150/030/000).

# User authentication

webSpoon itself does not have a user authentication function.
Instead of implementing the function to webSpoon, it looks more reasonable to deploy webSpoon to the BI server's Tomcat and let the PUC do the user authentication for webSpoon users.
It is still needed to investigate exactly how to integrate the Pentaho's authentication with webSpoon.

# User authorization

## File access control

### Restrict access to the local files, and use files in a file server instead

As some users have already noticed, webSpoon users can browse the file system of the server and can access files/directories that are accessible by the user who runs webSpoon.
For example, if the root user runs webSpoon, webSpoon users can read/write all files of the server.
This also means that all webSpoon users gain the same access privileges.

An immediate solution for this issue is to restrict access to the local files by

* Containerize webSpoon (e.g., Docker) and isolate from the outside
* Run webSpoon in a chrooted Tomcat

In addition, it is recommended to use files in a file server such as SFTP for data inputs/outputs.
You can use [VFS](https://help.pentaho.com/Documentation/6.1/0L0/0Y0/030/050/010/000) to access those files.
There are many supported file systems: SFTP, HTTPS, WebDAV; and some of them have a user authentication mechanism.

### Access control to Kettle files

Pentaho Enterprise Repository offer a user authentication and a fine-grained access control to Kettle files.
For this reason, the author (@HiromuHota) recommends using Pentaho Enterprise Repository in webSpoon.

## Steps and job entries restriction

Download [kettle-steps.xml](https://raw.githubusercontent.com/pentaho/pentaho-kettle/8.0.0.0-R/engine/src/main/resources/kettle-steps.xml) and [kettle-job-entries.xml](https://raw.githubusercontent.com/pentaho/pentaho-kettle/8.0.0.0-R/engine/src/main/resources/kettle-job-entries.xml) to under `$CATALINA_HOME`.
If you restart Tomcat with the following environment variables, Kettle Engine loads only steps and job entries listed in these XML files.
If end-users should be restricted from using SHELL for example, remove SHELL element from kettle-job-entries.xml.

```
export JAVA_OPTS="-DKETTLE_CORE_STEPS_FILE=kettle-steps-alternative.xml -DKETTLE_CORE_JOBENTRIES_FILE=kettle-job-entries-alternative.xml"
```

Note that these XML files can only list internal steps and job entries.
If you want to restrict plugins, simply remove them from `./plugins`.
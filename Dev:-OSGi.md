# Background

As described [here](http://wiki.pentaho.com/display/PEOpen/6.0+OSGI+documentation) by Pentaho, most of the new features will be developed within the OSGi environment.
Also some existing features such as marketplace have been converted to OSGi bundles.
Meanwhile, webSpoon currently cannot use these features provided as OSGi bundles.

# Purpose

I'd like to make these features available to webSpoon.

# Approaches

According to the [RAP Deverper's Guide](https://eclipse.org/rap/developers-guide/devguide.php?topic=application-setup.html&version=3.1), RAP can be deployed in different setups, including RWT standalone, and RAP with OSGi.
The current setup of webSpoon is RWT standalone.

|  | Spoon | webSpoon (RWT standalone) | webSpoon (RAP with OSGi) |
|---|---|---|---|
| Implemented? | Yes | Yes | Not yet |
| OSGi-compliant? | No | No | Yes |
| Plugin registry thru | PDI-OSGI-Bridge | [PDI-OSGI-Bridge](http://wiki.pentaho.com/display/PEOpen/OSGI+in+Kettle) | ? |

# Current status

<del>I am able to launch Apache Karaf by adding PDI-OSGI-Bridge and related dependencies.
As a result, the Marketplace plugin can now be used in webSpoon.
However, Apache Tomcat won't stop gracefully maybe because of the daemon threads related to Apache Karaf.
This known bug is the reason why the development branch (webspoon-6.1_karaf) cannot be merged to the branch webspoon-6.1.</del>

Update [2/12/18]: webSpoon can launch Apache Karaf and use PDI Plugin OSGi bundles.
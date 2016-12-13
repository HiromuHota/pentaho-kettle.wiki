# Background

As described [here](http://wiki.pentaho.com/display/PEOpen/6.0+OSGI+documentation) by Pentaho, most of the new features will be developed within the OSGi environment.
Also some existing features such as marketplace have been converted to OSGi bundles.
Meanwhile, webSpoon currently cannot use these features provided as OSGi bundles.

# Purpose

I'd like to make these features available to webSpoon.

# Approaches

According to the [RAP Deverper's Guide](https://eclipse.org/rap/developers-guide/devguide.php?topic=application-setup.html&version=3.1), RAP can be deployed in different setups, including RWT standalone, and RAP with OSGi.
The current setup of webSpoon is RAP standalone.

|  | Spoon | webSpoon (RWT standalone) | webSpoon (RAP with OSGi) |
|---|---|---|---|
| Implemented? | Yes | Yes | Not yet |
| OSGi-compliant? | No | No | Yes |
| Plugin registry thru | PDI-OSGI-Bridge | PDI-OSGI-Bridge? | ? |

The low-hanging fruit would be webSpoon (RWT standalone) with [PDI-OSGI-Bridge](http://wiki.pentaho.com/display/PEOpen/OSGI+in+Kettle).

# Current status

I am able to launch Karaf by adding PDI-OSGI-Bridge and related dependencies, but errors happen within Karaf during the bundle dependency resolution.
The work-in-progress branch is webspoon-6.1\_karaf.
The point is that `system/karaf` folder should be the in \`the current directory\`, which depends on where and how webSpoon is running.
Please copy the `system` folder from `data-integration/system` to `biserver-ce/tomcat/bin` when the war file is deployed to the BI server of CE or to `pentaho-kettle/ui` when running on the Eclipse IDE.

Any contribution is very welcome.
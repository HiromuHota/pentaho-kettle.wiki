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

# Reverse proxy for OSGi HTTP services

Some of the plugins are provided as OSGi bundles [1] [2], and some of  which serve HTTP service [3].
As of v0.9.0.21, they are

- Connections Plugin UI (connections-ui)
- PDI File Open and Save New Plugin (file-open-save-new)
- PDI File Open and Save Plugin (file-open-save)
- Get Fields Plugin (get-fields)
- PDI Repositories Plugin (repositories-plugin)
- Pentaho Marketplace (pentaho-marketplace-di)
- Hadoop Cluster Plugin UI (hadoop-cluster-ui)

[1]: https://wiki.pentaho.com/display/PEOpen/6.0+OSGI+documentation
[2]: https://blog.oncase.com.br/pentaho-6-osgi-what/
[3]: https://felix.apache.org/documentation/subprojects/apache-felix-http-service.html

The HTTP service is served at `:9051/osgi` (the port may change), which is different from where webSpoon is served: `:8080/spoon`.
Due to the security restriction by RAP/RWT [4], the domain and port of OSGi should be the same as webSpoon.
To comply with this restriction, a reverse proxy is being used so that a request `:8080/spoon/osgi/*` is forwarded to `:9051/osgi/*`.

[4]: https://www.eclipse.org/rap/developers-guide/devguide.php?topic=web-embedding.html&version=3.7#security

![Reverse Proxy](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/wiki/HiromuHota/pentaho-kettle/images/reverse_proxy.puml)

# Allow encoded slash

Encoded slash (e.g., %2F for / and %5C for \\) should be allowed at two places: Tomcat and Spring Security for some of the OSGi plugins work as expected.
For example, get-fields uses `http://localhost:8080/spoon/osgi/cxf/get-fields/sample/file%3A%2F%2F%2Fhome%2Ftomcat%2F.kettle%2Fdata%2Fsamples%2Ftransformations%2Ffiles%2Fjsonfile.js/json/`.

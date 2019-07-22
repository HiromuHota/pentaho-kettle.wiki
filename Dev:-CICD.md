The build dependency tree is as follows:

```
webspoon-docker
├── big-data-plugin
├── marketplace
├── pdi-platform-utils-plugin
├── pentaho-karaf-assembly
├── pentaho-osgi-bundles
└── pdi-dataservice-server-plugin
    └── pentaho-kettle
        ├── pentaho-commons-xul
        └── apache-vfs-browser
            └── rap
```

The repositories that do not depend on other repositories are CI/CD by Travis CI, but some by Jenkins due to their dependencies on others.

Repositories CI/CD by Jenkins:

- [webspoon-docker](https://github.com/HiromuHota/webspoon-docker) (due to its dependency on many other repositories)
- [pdi-dataservice-server-plugin](https://github.com/HiromuHota/pdi-dataservice-server-plugin) (due to its depedency on pentaho-kettle)
- [pentaho-kettle](https://github.com/HiromuHota/pentaho-kettle) (due to its dependency on pentaho-commons-xul, rap, and apache-vfs-browser)

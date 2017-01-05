Welcome to the webSpoon wiki!

More detailed how-to will be written here.

Anyone can edit this wiki, so contributions are very welcome!

# How to use (end-user perspective)

The RAP (the underlying technology for webSpoon) supports most of the latest web browsers, but please note that Internet Explorer 8 is not supported.
webSpoon can also be used from smartphone/tablet.
The detailed compatibility is described [here](http://www.eclipse.org/rap/noteworthy/3.0/).

## Working with Kettle files

As of ver. 0.0.0.3, the menu items regarding Kettle files behave as follows:

| Item | When connected to Repository | When disconnected from Repository |
|---|---|---|
| Open... | **Open file in Repository** | Upload file to a random file path |
| Open URL | **Open file in VFS** | **Open file in VFS** |
| Save | **Save file in Repository** | Overwrite file when exists, otherwise save file to a random file path |
| Save as... | **Save file in Repository** | Save file to another random file path |
| Save as (VFS)... | **Save file in VFS** | **Save file in VFS** |
| Export Repository... | Export files to a random file path (of remote server) | N/A |
| Import Repository... | **Import file to Repository** | N/A |

Those in bold fonts work as expected, but those in normal do not.
Thus, it is strongly recommended to use webSpoon with a Repository (can be Pentaho Repository, Kettle Database Repository, or Kettle File Repository), otherwise opening/saving files does not function as you would expect.
The steps to connect to a Repository is described [here](https://help.pentaho.com/Documentation/6.1/0J0/0C0/015) and [here](https://help.pentaho.com/Documentation/6.1/0L0/0Y0/040).


# Common problems, known bugs, pitfalls and workarounds

This section is devoted to common issues, and their known workaround, during a transition period we all hope will be as short as possible. This is the first section to look at whenever something does not happen the way you are used to. It is also the section in which you should contribute the most. Especially for the workaround.

- [Making Hops](https://github.com/HiromuHota/pentaho-kettle/wiki/Making-Hops)
- [Savs As.. File not found](https://github.com/HiromuHota/pentaho-kettle/wiki/Savs-As..-----No-file-found)

# webSpoon as a web service
This is a **discussion** section in how to use webSpoon as a web service. 

Currently, the author's wish is to maintain the difference between the original Spoon and webSpoon as small as possible so that merging into Spoon is easy. This means that webSpoon is currently inherently intended to be used by a single user as Spoon.

Therefore, for the time being (at least until merged to the main stream of Spoon), some stuff must be managed outside, like:

- [JDBC drivers]
- [Personalized own work space (individual or company level)]

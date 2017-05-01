Welcome to the webSpoon wiki!

More detailed how-to will be written here.

Anyone can edit this wiki, so contributions are very welcome!

# How to use (end-user perspective)

## Working with Kettle files

As of ver. 0.7.0.9 (not released as of writing), the menu items regarding Kettle files behave as follows:

| Item | When connected to a Repository | When disconnected from a Repository |
|---|---|---|
| File > Open... | Open a trans/job from a Repository | Upload a trans/job |
| File > Open URL | Open a trans/job from VFS | Open a trans/job file from VFS |
| File > Save | Save a trans/job to a Repository | Overwrite a trans/job when exists, otherwise download it |
| File > Save as... | Save a trans/job to a Repository | Download a trans/job |
| File > Save as (VFS)... | Save a trans/job to VFS | Save a trans/job to VFS |
| File > Import from an XML file | Upload a trans/job | Upload a trans/job |
| File > Export > To XML... | Download a trans/job | Download a trans/job |
| File > Export > Linked Resources to XML... | Download a trans/job(s) as a zip file | Download a trans/job(s) as a zip file |
| Tools > Repository > Export Repository... | Export content from a Repository | N/A |
| Tools > Repository > Import Repository... | Import an exported (XML) file to a Repository | N/A |

# Common problems, known bugs, pitfalls and workarounds

This section is devoted to common issues, and their known workaround, during a transition period we all hope will be as short as possible. This is the first section to look at whenever something does not happen the way you are used to. It is also the section in which you should contribute the most. Especially for the workaround.

- [Making Hops](Making-Hops)
- [Savs As.. File not found](Savs-As..-----No-file-found)
- [Page Not Loading](Page-Not-Loading)

# webSpoon as a web service
This is a **discussion** section in how to use webSpoon as a web service. 

Currently, the author's wish is to maintain the difference between the original Spoon and webSpoon as small as possible so that merging into Spoon is easy. This means that webSpoon is currently inherently intended to be used by a single user as Spoon.

Therefore, for the time being (at least until merged to the main stream of Spoon), some stuff must be managed outside, like:

- [JDBC drivers]
- [Personalized own work space (individual or company level)]

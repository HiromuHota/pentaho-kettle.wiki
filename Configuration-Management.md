# Background

All the configuration files, e.g., `repository.xml`, `.spoonrc`, etc., are in the server side, specifically, in `$HOME/.kettle` folder.
This home folder is owned by the user who runs the Tomcat; thus, every end-user accessing the same server shares the same configuration.
To make webSpoon truly multi-user ready, these configuration files have to be managed separately for each user.

# Scope

There are other things that have to be considered in terms of configuration management; namely, third-party JDBC drivers, plugins downloaded from marketplace, etc.
These things would require some architectural changes; hence, I'd like to put them aside and focus on `$HOME/.kettle` here.
I don't know if `$HOME/.pentaho` is application-wide configuration or user-specific.

# What is currenly managed?

According to the [official help](https://help.pentaho.com/Documentation/7.1/0P0/Managing_the_Pentaho_Server/Change_the_PDI_Home_Directory_Location) and observations, the following files in `$HOME/.kettle` manage user-specific configuration.

| Item  | Description  |
|---|---|
| kettle.properties  | Main PDI properties file; contains global variables for low-level PDI settings  |
| shared.xml  | Shared objects file  |
| db.cache  | The database cache for metadata  |
| repositories.xml  | Connection details for PDI database or solution repositories  |
| .spoonrc  | User interface settings, including the last opened transformation/job  |
| .languageChoice  | Default language for the PDI client tool |
| xulSettings.properties | Not documented |

# How should they be managed?

The most straight-forward way is just assigning different directories to different users as Spoon.
Alternatively, user settings can be stored in a database like many other webapps.
Whether files or a database, it is desirable that they are not locked-in to a single webSpoon instance, but shared by multiple instances when scaling-out.
The other option is a browser cookie: 
[The RAP Deverlopers' Guide](https://eclipse.org/rap/developers-guide/devguide.php?topic=data-stores.html&version=3.1) says user settings can be stored in a browser cookie, which expires in 3 months though
(hard-coded in [here](https://github.com/eclipse/rap/blob/master/bundles/org.eclipse.rap.rwt/src/org/eclipse/rap/rwt/internal/service/SettingStoreManager.java)).

The table below shows what each role is required to do.

| Method  | Developer  | Admin-user  | End-user  |
|---|---|---|---|
| Files  | Implement user authentication  | Manage users and directories  | N/A  |
| Database  | Implement user authentication, Change how to save/load configs  | Manage users and database  | N/A  |
| Cookie  | Change how to save/load configs  | N/A  | Configure per browser |

# Current status

<del>
I will choose the cookie method because of no management task for admin-user and fair amount of developments.
It will be developed in a separate branch `webspoon-6.1_cookie` for a while.
</del>
Any feedback will be welcomed!
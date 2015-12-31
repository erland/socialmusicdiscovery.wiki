### List changes
To list latest changes in the svn repository, you just need to go to:
https://code.google.com/p/socialmusicdiscovery/source/list

### Browsing
Browsing the svn repository via a web browse can either be done by going to
https://code.google.com/p/socialmusicdiscovery/source/browse

Or by browsing the svn repository directly
http://socialmusicdiscovery.googlecode.com/svn

### Command-Line Access
#### Project members
Project members authenticate over HTTPS to allow committing changes.
If you plan to make changes, use this command to check out the code as yourself using HTTPS:

**`Wiki/Documentation`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/wiki))
> `svn checkout https://socialmusicdiscovery.googlecode.com/svn/wiki wiki --username yourgooglecodeid`


**`Plugin`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/plugin/trunk))
> `svn checkout https://socialmusicdiscovery.googlecode.com/svn/localserver/trunk localserver --username yourgooglecodeid`

**`Local Server`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/localserver/trunk))
> `svn checkout https://socialmusicdiscovery.googlecode.com/svn/localserver/trunk localserver --username yourgooglecodeid`

**`Prototypes`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/prototypes))
> `svn checkout https://socialmusicdiscovery.googlecode.com/svn/prototypes prototypes --username yourgooglecodeid`

When prompted, enter your generated [googlecode.com password](http://code.google.com/hosting/settings).

#### Anonymous access
Non-members may check out a read-only working copy anonymously over HTTP.
Use this command to anonymously check out the latest project source code:

**`Plugin`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/plugin/trunk))
> `svn checkout http://socialmusicdiscovery.googlecode.com/svn/localserver/trunk localserver`

**`Local Server`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/localserver/trunk))
> `svn checkout http://socialmusicdiscovery.googlecode.com/svn/localserver/trunk localserver`

**`Prototypes`** ([browse](https://code.google.com/p/socialmusicdiscovery/source/browse/prototypes))
> `svn checkout http://socialmusicdiscovery.googlecode.com/svn/prototypes prototypes`


### GUI and IDE Access

This project's Subversion repository may be accessed using many different [client programs and plug-ins](http://subversion.tigris.org/links.html#clients). See your client's documentation for more information.
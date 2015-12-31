# Introduction

This is a model that describes all use cases involved in SMD.

Note that this is just a first preliminary version, so we have something to discuss around.

Some definitions/indications that might be good to know about:
  * **red color** - Indicates that this use case probably won't be included in version 1
  * **music entity** - A generic name for a song, album, work, recording, contributor or some other definition that is used to identify music
  * **contributor** - A generic name for all kinds of contributors on a song, such as artist, band, composer, conductor, performer

The make the model easier to understand it's divided into a number of sub models.

# Actors
Note, the below list are not persons it's actors/roles that each does a specific kind of operations towards the system. In many homes one users is going to act as all actors while other family member might mostly focus on one or two of the roles.

  * **System Administrator**
    * Installs the system and configure it to work as desired in the specific setup. Also handles things like backing up important data and make sure any scheduled operations are executed correctly and at the right time.
  * **Library Maintainer**
    * Maintains the data in the system, this is about adding new music and ensure that it has all the necessary meta data and connections to identities in online sources to make music exploration effective.
  * **Music Listener**
    * Either knows what to listen to and just find it and start playing or tries to find interesting music with the local library but also music from other sources not yet managed by SMD. Review recommendations of new music from friends and post his/her own recommendations to friends.

For a better understanding of the different actors also feel free to look at "[personas](Personas.md)" or the "[user interface](UserInterface.md)" descriptions.

# Use Case Model
All models files and images can be found in svn here:
https://socialmusicdiscovery.googlecode.com/svn/wiki/UseCaseModel

## Administration
![http://socialmusicdiscovery.googlecode.com/svn/wiki/UseCaseModel/Administration.png](http://socialmusicdiscovery.googlecode.com/svn/wiki/UseCaseModel/Administration.png)

## Library maintenance
![http://socialmusicdiscovery.googlecode.com/svn/wiki/UseCaseModel/Maintenance.png](http://socialmusicdiscovery.googlecode.com/svn/wiki/UseCaseModel/Maintenance.png)

## Playlist management
As a guide to possible use cases in this area take a look at [MusicListenerFunctionality](MusicListenerFunctionality.md)

[![](http://yuml.me/b558358.png)](http://yuml.me/edit/b558358)

## Listening and exploring music
As a guide to possible use cases in this area take a look at [MusicListenerFunctionality](MusicListenerFunctionality.md)

[![](http://yuml.me/40f86e75.png)](http://yuml.me/edit/40f86e75)

# Use case descriptions
  * [Template to use for use case descriptions](UseCaseDescriptionTemplate.md)

  * [Install](UseCaseDescription001.md)
  * [Uninstall](UseCaseDescription002.md)
  * [Upgrade](UseCaseDescription003.md)
  * [Change configuration](UseCaseDescription004.md)
  * [Add music entity](UseCaseDescription005.md)
  * [Remove unused entities from the library](UseCaseDescription006.md)
  * [Modify music entity](UseCaseDescription007.md)
  * [Add songs from online source](UseCaseDescription008.md)
  * [Add SBS songs](UseCaseDescription009.md)
  * [Remove songs not in SBS](UseCaseDescription010.md)
  * [Remove relation to contributor](UseCaseDescription011.md)
  * [Remove link between SMD music entity and a metadata source](UseCaseDescription012.md)
  * [Add relation to contributor](UseCaseDescription013.md)
  * [Link SMD music entity with a metadata source](UseCaseDescription015.md)
  * [Update from SBS](UseCaseDescription016.md)
  * [Update from metadata source](UseCaseDescription017.md)
  * [Find music entity](UseCaseDescription018.md)
  * [Find data in metadata source](UseCaseDescription019.md)
  * [Add static playlist](UseCaseDescription020.md)
  * [Add songs to static playlist](UseCaseDescription021.md)
  * [Add smart playlist](UseCaseDescription022.md)
  * [Remove playlist](UseCaseDescription023.md)
  * [Update static playlist](UseCaseDescription024.md)
  * [Update smart playlist](UseCaseDescription025.md)
  * [Browse to music entity](UseCaseDescription026.md)
  * [Explore music entity](UseCaseDescription027.md)
  * [Play songs related to music entity](UseCaseDescription028.md)
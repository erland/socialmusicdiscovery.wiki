# Open tasks

This page contains lists of open tasks that needs to be investigated, documented, implemented or tested.

  * [All open tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2)
  * [Analysis/Investigation tasks which initially doesn't require any programming](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Type%3DAnalyze)
  * [Documentation tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DDocs)
  * [Visual Paradigm model tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DModels)
  * [Graphics related tasks (icons, buttons, user interface prototypes)](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DGraphics)
  * Java
    * [RCP Client related tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DUI-RCPClient)
    * [UPnP related tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DUPnP)
    * [API related tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DAPI)
    * [Database related tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DPersistence)
  * Perl
    * [Perl related tasks](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Component%3DPerl-Plugin)
  * [Finished tasks which requires testing](http://code.google.com/p/socialmusicdiscovery/issues/list?can=1&q=status%3AFixed)

If you are missing a task, you can register a new one:
  * [Register new implementation or documentation task](http://code.google.com/p/socialmusicdiscovery/issues/entry?template=Implementation%20or%20documentation%20task)
  * [Register new investigation task](http://code.google.com/p/socialmusicdiscovery/issues/entry?template=Investigation%20task)


# Subscribe on task changes
All task changes will be mailed to the following Google Group, so if you like to get mails whenever a new task is added or when a task changes state or gets a new comment, subscribe the the following Google Group mailing list
[socialmusicdiscovery-issues](http://groups.google.com/group/socialmusicdiscovery-issues)

If you like to subscribe to changes on an individual task, just check the "star" icon beside it.

# General process
  * **Registration of new tasks**
    * Any project member that think something should be done can register a new issue
      * [Implementation or documentation task](http://code.google.com/p/socialmusicdiscovery/issues/entry?template=Implementation%20or%20documentation%20task)
      * [Investigation task](http://code.google.com/p/socialmusicdiscovery/issues/entry?template=Investigation%20task)
    * If you already from the beginning knows that a specific project member needs to handle the issue you can assign it directly else leave it unassigned
    * If you aren't sure if an issue should be done, set its state to "New" instead of "Accepted"
  * **Working on tasks**
    * Anyone that wants to work on something can assign an unassigned issue to themselves and start working on it.
    * When the implementation has been committed to svn or the documentation has been registered on the wiki/model or the analysis documented to the mailing list or wiki, change the status of the task to "Fixed".
    * If you don't think any further testing is needed, you can change the status to "Verified" immediately.
  * **Abandoning a task**
    * If you have started to work on a task but realize that you don't have the time or knowledge to do it, just add any comments of what you have done so far empty the "owner" field to make it clear that anyone else can work on it instead.
  * **Testing tasks**
    * Anyone can pick tasks among [those that needs testing](http://code.google.com/p/socialmusicdiscovery/issues/list?can=1&q=status%3DFixed), verify it and change its state to "Verified" when verified that it works or "Reopened" if it doesn't work.
# Status usage
  * **[New](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=status%3ANew)**: A new issues which we haven't decided to do yet
  * **[Accepted](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=status%3AAccepted)**: Default initial state, indicates that anyone can start working on the issue
  * **[Fixed](http://code.google.com/p/socialmusicdiscovery/issues/list?can=1&q=status%3AFixed)**: Issues has been implemented and/or documented depending if it affects code or documentation
  * **[Verified](http://code.google.com/p/socialmusicdiscovery/issues/list?can=1&q=status%3AVerified)**: If you have verified that an issue someone else has implemented works in your environment
  * **[Reopened](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=status%3AReopened)**: An issue which has been fixed but failed verification

# Milestone usage
  * **[Release-Alpha](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Milestone%3DRelease-Alpha)** - Tasks which needs to be finished before we can introduce some alpha testers outside the project team
  * **[Release1.0](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Milestone%3DRelease1.0)** - Tasks which needs to be finished before we can make an initial official release
  * **[Future](http://code.google.com/p/socialmusicdiscovery/issues/list?can=2&q=Milestone%3DFuture)** - Tasks which doesn't have to be included in the initial release
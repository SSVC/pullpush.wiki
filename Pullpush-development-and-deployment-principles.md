Here we will list several key principles which are important to development and deployment strategies.

### User groups
 
In general we can think in terms of there being three main groups of people who access a Drupal website.

'''Site visitors'''

These users view websites as a source of information.  They may add to the content of a site by posting comments or adding other simple content such as messages etc.

'''Site editors'''

These users may not be technical but are responsible for updating website content.  Editors are generally responsible for more advanced content such as adding new articles or updating pages.

'''Site developers and sysadmins'''

These people are responsible for building, maintaining and enhancing the websites.

### Site continuity

Websites are normally expected to be available at all times so any website downtime needs to be kept to an absolute minimum.  This may be less stringent for access by site editors to update content.

Fallback plans should be in place in case there are problems with deployment to be able to get back to a known good working website.

### Beta sites

Once a website is live any further major development should be carried out on development/beta versions.  It may be possible to carry out small incremental changes directly on a live website - but any significant upgrades and updates need to be developed and tested on beta versions first.

### Development copies

It should be quick and easy for developers to be able to make copies of the website to work on.  This would normally be copies from the current live site or a beta version.  It makes it much easier for developers to try out different options if they know it is possible to run a script and quickly get back to a fresh development copy.

Also, it should be possible for developers to be able to easily create extra copies which can be used as branch copies.  These are useful if developers are working on different aspects of development at the same time and do not want the various changes to conflict with each other.

### Deployment of developer changes

It should be quick and easy for developers to be able to deploy changes they have made.

Ideally developers should deploy one site update at a time.  If it is easy to push up a set of changes then the developers would be able to deploy regularly.  This would help to keep the updates to the site atomic.

### Documentation of updates

All changes and development of a website should be properly documented.  The development and deployment strategy should make it easier for developers to document their changes.

If the changes are regular and atomic then it should be possible to maintain documentation which relates to these changes.  Revision numbers can be used to relate the documentation to the code changes.

Documentation is especially important when the changes are mainly implemented using the admin interface and involves minimal code changes.

Documentation could also be linked to the logs used by any code versioning tools used.

### Avoiding change conflicts

Strategies will have to work in a way to avoid code conflicts between changes made by different developers.  Even though developers may be working on very different aspects of a website it is still possible for the changes to conflict and to cause serious problems.

Proper testing should be used to test changes as much as possible.

### Deploying a new website version

It should be realtively easy and quick to upgrade a website to a new version.  If it is to be updated to a new beta version then the process should be properly tested and scripted as far as possible.

This helps to make it possible to deploy to newer versions regularly - and regular deployment should lead to less issues and problems.

### Incremental changes

The strategies used should encourage changes to be atomic and frequent.  If is is easy for a developer pull down a copy of the beta site and to then push changes up to beta then they are more likely to make smaller changes more often.  This would make documentation easier as the beta site change log would show each new feature/bugfix etc as a new revision.

Also, if it easy to update the live site regularly then tere is less likely to be changes which cause problems.  Also, features/enhancements requested would be more quickly incorporated to the live version of the site.

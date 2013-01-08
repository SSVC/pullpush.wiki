= Key aspects of web applications =

== Basic web application structure ==

The underlying structure of most web application websites are relatively straightforward.  It consists of usually an underlying database and a large number of files (PHP, templates, code, CSS etc).  By making an exact copy of the underlying database and all the files it is possible to create an exact copy of most web applications.

== Server platform ==

Obviously, the underlying LAMP platform needs to be considered when setting up development and deployment strategies.  This especially needs to be considered when migrating or deploying a site to a server which has different versions of the underlying services (Apache, MySql etc).

Also, when a site is copied to another server there may be some issues with a website's specific setup such as hard-coded paths etc.  For development and deployment to work well there should be a minimal number of site specific settings.

== Licensing ==

Since most LAMP based applications are licensed under open source licenses it is possible to make as many copies of the websites as required without any licensing issues.  This removes a whole area of concern when replicating websites as developers do not need to work within any licensing restrictions.

== Databases ==

The databases behind web applications can be dumped to files and then reloaded to be used again behind the same website or behind another website.  With most web applications the ability to copy and move databases is relatively easy and no changes are normally needed to the database itself.

== Data files ==

Very often sites store data files as part of the site content.  It is important that these data files are taken into consideration when moving content data between sites.

== Site settings ==

Very often web applications have site specific settings stored in a file.  This can sometimes just be the database connection settings but can also be other site specific settings.  When carrying out development and deployment it is important that these files are handled carefully.

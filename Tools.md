To implement the development and deployment strategies various tools are used.

### phpmyadmin

Using the default settings on phpmyadmin it is easy to export a whole database to a single dump file and to load these database dump files.  It is also easy to delete all of the tables in a database.

This makes it easy to revert a database to a previous state which can be useful during development or testing.  An initial database dump can be made and then the database can be reverted to this orginal state by deleting all of the tables and then importing the database dump file.  If the website files are also reverted to their initial state then the whole website will be back to its original state.

### mysql command line client

Using the mysqldump command and the mysql command line client it is possible to dump out an entire database to a file and to reload these database dump files.

Although it is not easy to delete all tables in a database it is relatively easy to run commands to drop an entire database and then to recreate it again as a new (empty) database.

Importantly, using these command line tools means that it is possible to script the commands required.  In fact, the more advanced strategies need to use command line tools as the procedures used will be scripted.

### Drush

Drush is a command line tool developed specifically for Drupal which can be used to carry out various tasks on Drupal websites.

There are a large number of tasks which can be carried out by Drush on the command line.  The tasks which are useful for development and deployment include being able to sychronise databases and files between websites and being able to clear out caches.  Drush can also be used to install/enable/disable modules and to switch websites in and out of maintenance mode.

### Subversion

The code versioning tool subversion can be used to hold a central code repository.  This can be used to synchronise the files on Drupal websites.  

Using Subversion it is possible to synchronise certain sections of the files in a Drupal site so that data files can be synchronised differently from code/module files.

Subversion can also provide a basis for versioning and the revision numbers can be used as the basis for documenting development of websites.

### Git

The code versioning tool git can also be used to version and synchronise files.

Git can also be used as a lightweight versioning system.  This means that a simple Drupal site being developed by a single developer can have its files easily added to a local git repository.  This avoids needing to set up a code repository server but still provides the developer with a full code versioning system.

### Diff

The command line tool diff can be used to see the differences between files or directories.  There are also various GUI implementations of diff available including Meld, Beyond Compare, DiffMerge etc.

These tools enable files to be compared.  This includes the ability to compare database dump files to see exact differences between databases.

### Data Export Import module

This module enables the core Drupal data to be exported to files and for these files to be imported into Drupal sites.  The data exported includes Users, Taxonomy Terms and Nodes.  Normally, this module is used in development and deployment strategies to extract data from a live site and to then import this data into updated version of the site.

It can also be used to dump out a known good set of data before development or testing is carried out.  This data can then be re-imported to revert the data back to its original state.

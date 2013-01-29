### Web applications are everywhere

Web applications are now widely used across the internet to provide users access to data and to enable data to be updated.  They also enable other systems to be able to update and consume data via the use of web technologies such as REST, SOAP, XML etc.

All websites can be thought of as web applications.  On very simple websites the users request pages and the website then serves up those pages to the user's web browser.

Many modern websites allow website visitors to add data in the form of comments, messages, etc.  They also use content management systems to enable non-technical website editors to be able to add and update content such as pages, articles etc.  Most of the time these content management systems are web based and in many cases are closely integrated with the framework of the website.

### Teamwork needed

Many large websites and web applications need to be maintained by teams of developers and designers.  This means that there needs to be a structure for how the members of the team work together to maintain and update the primary live website.

Modern web application frameworks such as Drupal, Symfony, Codeigniter, etc use patterns such as Presentation–abstraction–control (PAC) and Model–view–controller (MVC) to cleanly separate certain functions of a web application.  However, for large teams these patterns do no provide enough separation on their own to enable developers to work efficiently together.

A development structure is needed to enable developers to work efficiently and enable them to be able to collaborate easily and safely.

### Live data

Many websites contain a large amount of data which is supplied by website visitors or website editors and this data is being continuously updated.  For example, a news organisation could have reporters located worldwide who are adding articles to its website at all times of day and night.

Integrating large amounts of existing live data with substantial website changes needs to be managed properly to avoid data loss and site downtime.

### Using Pullpush for development and deployment

Pullpush is a system which can be used for web application development and deployment.

#### Development

Developers may be asked to provide changes to a site's functionality or design.  These could range from relatively minor tweaks to complete overhauls.  Also, security vulnerabilities and bug fixes are regularly released for the tools and frameworks used to build websites.  These need to be applied regularly to help prevent sites from being compromised.

The Pullpush system enables developers to carry out their work effectively by enabling them to:

* Make a copy of the current version of a website for development and testing work.
* Merge updates and enhancements to a beta version of the website for further testing.

#### Deployment

The approach used by Pullpush is to leave the existing live site untouched during the deployment process.

A beta copy of the site will have been worked on during the development phase.  Pullpush implements procedures which extract the live content data from the live site and then imports this data into a copy of the beta site.  Once the data export/import has been completed web server changes are made to start using this merged site as the new live site.

This approach has the advantage that large changes to the design and functionality can be implemented and tested on the beta site.  This beta site can be tested with the full amount of live data imported.  Another advantage is that if there is some unforeseen problem with the new merged version of the website then the existing live website can be reactivated.

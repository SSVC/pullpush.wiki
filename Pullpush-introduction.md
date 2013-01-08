### Web applications are everywhere

Web applications are now widely used across the internet to provide users access to data and to enable data to be updated.  They also enable other systems to be able to update and consume data via the use of web technologies such as REST, SOAP, XML etc.

All websites can be thought of as web applications.  On very simple websites the users request pages and the website then serves up those pages to the user's web browser.

Many modern websites allow website visitors to add data in the form of comments, messages, etc.  They also use content management systems to enable non-technical website editors to be able to add and update content such as pages, articles etc.  Most of the time these content management systems are web based and in many cases are closely integrated with the framework of the website.

### Teamwork needed

Many large websites and web applications need to be maintained by teams of developers and designers.  This means that there needs to be a structure for how the members of the team work together to maintain and update the primary live website.

Modern web application frameworks such as Drupal, Symfony, Code Igniter, etc use patterns such as Presentation–abstraction–control (PAC) and Model–view–controller (MVC) to cleanly separate certain functions of a web application.  However, for large teams these patterns do no provide enough separation on their own to enable developers to work efficiently together.

A development structure is needed to enable developers to work efficiently and enable them to be able to collaborate easily and safely.

### Live data

Many websites contain a large amount of data which is supplied by website visitors or website editors and this data is being continuously updated.  For example, a news organisation could have reporters located world-wide who are adding articles to its website at all times of day and night.

Integrating large amounts of existing live data with substantial website changes needs to be managed properly to avoid data loss and site downtime.

### Using Pullpush for development and deployment

Pullpush is a model and a set of tools which can be used for web application development and deployment.

#### Development

In some senses websites are never really 'finished'.  Usually the website stakeholders will want to keep the site content up-to-date and relevant.  Content management systems can be used to enable non-technical content editors to enhance and update website content.

In addition to updating the content other ongoing work will usually need to be carried out by developers.  Security vulnerabilities and bug fixes are regularly released for the tools and frameworks used to build a website.  These need to be applied regularly to help prevent sites from being compromised.

The underlying services stack and server itself will need to be patched and upgraded to be kept up-to-date.  Any changes to the services stack could affect the website and may involve making changes to any websites hosted on these services.

Developers may also be asked to provide changes to a site's functionality or design.  These could range from relatively minor tweaks to complete overhauls.

To enable developers to be able to carry out their work effectively it is important that developers should be able to relatively easily:

* Make a copy of the current version of a website to carry out development work and to carry out testing.
* Upload changes to either the live version of the website or any current beta version.

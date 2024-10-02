# Quick Start Guide for Domain Access.

This is a Quick Start Guide for using the Domain Access suite of modules.

For full documentation, see INSTALL.txt and README.txt

## Installation Instructions

1. First, you must install and configure Backdrop without installing this module.

    You do not need extra sites directory or files and only one `settings.php` or `settings.local.php` file.

2. Download and unpack the module into your modules directory.

    It may be like the default `/modules/domain` or a variation like `/modules/contrib/domain`.

3. Add the following lines to the settings.php file using the path to the module based on your site configuration. These lines must appear in the settings.php after the declaration for $databases and may be placed at the end of the settings.php file. 

```php
/**
 * Add the domain module setup routine.
 */
include BACKDROP_ROOT . '/modules/domain/settings.inc';
```

See INSTALL.txt for further help.

NOTE: If you perform a Backdrop core major version upgrade, you must remove these lines from settings.php.  See UPGRADE.txt for details.


## Enable the Domain Access module.

Only enable the Domain Access module to start.

### Rebuild content access permissions.

Go the Status Report to confirm need to rebuild permissions and to do it.


### Configure user permissions for the module, based on site roles.

Normally you will give your site administrators the following permissions:

    -- 'administer domains'
    -- 'set domain access'

NOTE: Some of the permissions may be pre-configured for the site's administrative role.

If you intend to use access control for editors, you may wish to set the following permissions:

    -- 'assign domain editors'
    -- 'edit domain content'

For more information see README.txt.

## Configure Domain module

Go to `Admin > Structure > Domain` to configure the module.

Now you are ready to explore the options available to you.

The Domain Access suite contains a number of optional helper modules. You do not need to use any of these modules, but they may add desirable features.

Each of the modules has its own INSTALL.txt and README.txt files. Please read them carefully before activating them.

## Using Bee to install domain module

When using bee to install the domain module include the URI for your site with the full path to the installation as below:

  `bee pm-enable domain --site=example.com/optional_subdirectory`

Then rebuild node access tables:

  `bee ev "node_access_rebuild();"`

Also clear all caches:

  `bee cache-clear`

When prompted, select option [0].

This plugin is an extension of the *LTI Tool* module and so this documentation merely supplements the existing [Administration guide](https://github.com/celtic-project/wordpress-lti/wiki/Administration).

## Settings

The default settings page is adapted by hiding the following options and setting their default values:

* *Delete LTI blogs on platform delete?* - disabled
* *Hide Add User menu?* - enabled
* *Hide My Sites menu?* - enabled
* *Default username format* - global (use ID value only)
* *Save email addresses?* - disabled

and by adding the following options:

* *Hide Pressbooks navigation?*
* *Default grading rule*

When enabled, the *Hide Pressbooks navigation* option will cause the Pressbooks navigation header to be hidden when a book section is opened.

The following grading rules are supported:

* *Send all attempts* - all submissions of H5P activities will be passed to the platform
* *Send first attempt only* - only the first submission of an H5P activity will be passed to the platform
* *Send best attempt* - the best submission of an H5P activity will be passed to the platform

## Platforms

The configuration of a platform includes the following additional options:

* *Available books* - select all the books which the platform is permitted to access
* *Interface for selecting content* - select how available content is displayed for selection (choices of *Tree structure* and *Filtered table*)
* *Hide Pressbooks navigation?* - determine whether to hide the Pressbooks navigation, or not
* *Grading rule* - select the grading rule to be applied to this platform

# Jenkins Configuration on the Overture Build Server

The version of Jenkins in use on the Overture build server as this is written is v1.544.

## User Authentication

The default Jenkins configuration is to allow everyone full access without needing to log in.  So, first job is to fix that.

We will use the GitHub OAuth mechanism to validate users: it means that we don't need to manage passwords, and it piggy-backs on the fact that Overture developers have GitHub accounts anyway.

So, first step is to install the GitHub OAuth plugin.  Go to *Manage Jenkins*, then *Manage Plugins*, and select the *Available* tab.  Find the *GitHub Authentication plugin* and install it.  Jenkins will need to (or, at least, should be) restarted after the plugin is installed.

While Jenkins reboots, go to https://github.com/organizations/overturetool/settings/applications and either setup a new "application" for the new build server, open the existing "application" called **Overture Build Server*.  The current *Homepage URL* is set to `https://overture.au.dk/jenkins`, and the *Authorization callback URL* is `https://overture.au.dk/jenkins/securityRealm/finishLogin` — if you're setting up a new server, the Jenkins plugin has documentation on how to figure out these urls.  Copy the *Client ID* and *Client Secret* from the top of the page, as you'll need them in the Jenkins configuration.

Once Jenkins is back up, go to *Manage Jenkins*, then *Configure Global Security*.  Select *Enable Security* and choose *GitHub Authentication Plugin* under the *Access Control*/*Security Realm* section.  Under the *Global GitHub OAuth Settings*, we have:

* *GitHub Web URI* : `https://github.com`
* *GitHub API URI* : `https://api.github.com`
* *Client ID*      : *Client ID from GitHub*
* *Client Secret*  : *Client Secret from GitHub*

Set the *Authorization* section to the *Github Commiter Authorization Strategy* setting, and set the following:

* *Admin User Names* : `joey-coleman, lausdahl`, and whomever else should have full admin rights
* *Participant in Organization* : `overturetool, symphonytool, crescendotool`
* *Grant READ permissions to all Authenticated Users* : on
* *Grant READ permissions for /github-webhook* : on 
* *Grant READ permissions for /cc.xml* : off
* *Grant READ permissions for Anonymous Users* : on

Note that anyone who wants to use the build server as more than just anonymous must make their membership in one of the organizations public, one of the organizations' members page (such as the [overturetool members page](https://github.com/overturetool?tab=members)).

Then save the configuration — that should suffice to use GitHub's OAuth mechanism to provide access to Jenkins.  Note that if GitHub goes down/becomes unavailable/&c, then you will not be able to access Jenkins.  Unfortunately there does not appear to be any way of configuring any alternate authenication mechanism.  So, if things do go pear-shaped, it may be necessary to SSH into the server to edit the Jenkins `config.xml` manually.

## Installed Plugins

We add the following plugins to the basic Jenkins install:

* *Git Client Plugin*
* *GitHub API Plugin*
* *Github Authentication plugin*
* *GitHub plugin*
* *Jenkins GIT plugin*
* *Publish Over SSH*
* *SCM API Plugin*

There will eventually be more: we haven't configured the various monitoring and reporting plugins as yet.


## Configure System Settings

Most of the settings in *Manage Jenkins* / *Configure System* are left unchanged, but a few need setting.

### Top section

It's useful to fill the *System Message* box with something like: 

```
<p style="text-align:center;font-size:large;font-weight:bold">
  <a href="http://overture.au.dk/">Overture Build Server main page</a>.
</p>
```

Also, set the *Default View* to the a view created to list the jobs most commonly used.  See [[Jenkins Jobs]] for more info on how we've set up the jobs and views on the buildserver.

### Git

I recommend clicking *Add Git* dropdown, choosing *Git*, and just setting the path to `/usr/bin/git` (and the name to "Default").  This ensure that there is a definite configuration for git present.

### Maven

Click the *Maven Installations...* button, and then click the *Add Maven* button.  Give the installation a name (like "Maven 3.1"), turn on *Install automatically*, and choose *Install from Apache* from the *Add Installer* dropdown.  We presently have version 3.1.1 selected.

### Maven Project Configuration

Set *Local Maven Repository* to be *Local to the workspace*

### Jenkins Location

The URL should be the base URL for the Jenkins installation (https://overture.au.dk/jenkins/ in our case), and the admin email should be straightforward to figure out.

### Publish over SSH

This is the base setup for publishing the final build products and the p2 repositories.  There is presently one "SSH Server" defined for each of Overture, Symphony, and Crescendo, and one more for the entire collection of p2 repositories that the various jobs produce.  All of them actually connect to overture.au.dk (so they may as well point to localhost), but they need not.  If we ever shift to using a different server for distribution, then only these entries need to be modified.

The publishing of local maven repositories is done within each job's configuration.

### GitHub Web Hook

This feature allows GitHub to notify Jenkins that there is a push to consider for a new build.  It's set to *Manually manage hook URLs*.  Unfortunately, as the point this document is written, a push to a repo causes all projects on that repo to rebuild, rather than just the affected branches.  So we're not actually using the webhook feature.

## Views, Jobs, and so forth...

See the [[Jenkins Jobs]] page for details on this.

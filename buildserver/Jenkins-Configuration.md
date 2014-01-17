# Jenkins Configuration on the Overture Build Server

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

If you haven't done so already, you should update the configuration of your local Git repository now.  If you haven't already sent your GitHub account name to @joey-coleman, you must first:

1. Get a GitHub account, if you don't have one already; and
2. Send your account name to Joey Coleman (jwc@iha.dk) so he can add you to the overturetool organisation on GitHub.

To update your repository configuration, open a command line in your repository folder and type:

~~~
git remote set-url origin https://github.com/overturetool/overture.git
git remote set-url --push origin https://github.com/overturetool/overture.git
~~~

(You can also use SSH urls, if you wish: they look like `git@github.com:overturetool/overture.git`)

In order to check that the change took effect, type:

~~~
git remote -v
~~~

and you should see an output that looks like:

~~~
origin  https://github.com/overturetool/overture.git (fetch)
origin  https://github.com/overturetool/overture.git (push)
~~~

And then you're done.  The next time you try to interact with the origin repository it will communicate with GitHub instead of SourceForge.  Of course, this is likely to require that you input your GitHub username and password.  If you have any issues, please get in touch with someone from the development board.

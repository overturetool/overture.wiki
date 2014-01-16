# Base Configuration for the Overture Build Server

### Basic System Info

* Virtual Machine on a Mac Mini
* OS X 10.8.5
* ~40GB main partition
* ~250GB NAS partition (but VMWare makes the VM think that partition is local)

### Installed software

* OS X Server (presently version 2.2.2, via the App Store)
* XCode (presently 5.0.2, via the App Store) --- be sure to open XCode, agree to the license, and install the command-line tools.
* The [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (presently 1.7.0_25, directly downloaded)
* The package manager [homebrew](http://brew.sh) --- this allows us to add everything else.  Installed with `brew install xxx` are:
  - `jenkins`
  - `makensis`

Note that OS X 10.8 includes maven (presently 3.0.4), but installation on a OS X 10.9 machine would have to install maven manually (using `brew install maven`, for example).  This is only necessary to use maven on the shell prompt; Jenkins will automatically manage a local installation (or multiples thereof) for its own purposes.


## Basic Configuration

### Network

Ask IT to open only ports 22, 80, and 443 to outside world.

Make sure "Screen Sharing" and "Remote Login" are turned on (in System Preferences, under "Sharing"), and plan to access Screen Sharing via a SSH tunnel.

### Users

Create admin users (`jwc`, for example), plus a *non-admin* `jenkins` to run the build server processes

### Jenkins as a Daemon

Use the `launchd` configuration `au.eng.jenkins.plist`.  As configured below, it's probably not as flexible as it should be.  The service just launches at boot, and launchd just keeps it running, relaunching as necessary, even if it should die.

The `.plist` file needs to configure the IP address and port number on which Jenkins will listen (we don't want it listening directly to the outside world, so `localhost:8080` is exactly correct here), the `JENKINS_HOME` variable, the `TMPDIR` environment variable and `java.io.tmpdir` property (OS X has an automatic temporary directory cleanup sweep that hit Jenkins in its use of the Jetty servlet server, and I can't figure out how to disable it), and the paths to the console log files.

### Apache configuration

Apache gets configured to be a proxy to Jenkins and the outside world; Apache will internally handle requests to `/jenkins` by passing them along to the Jenkins server on it's configured port.  Configuration of this is handled in the `au.eng.webapp.jenkins.plist` file.  The actual activation of the configuration is done in the `Server.app` GUI interface.

Presently the directly served files are stored in `/Volumes/BuildserverData/overture.au.dk/`.  There are subdirectories for various things:

* Standalone builds in `overture/`, `symphony/`, and `crescendo/`
* Development maven repositories in `maven/`
* P2 repositories for Eclipse are in `p2/`

The use of `.htaccess` files is turned on in the website configuration in `Server.app` so that the folder listing format can be configured.  The `.htaccess` file is currently:

```
Options +Indexes
IndexOptions FancyIndexing VersionSort SuppressDescription
IndexOptions NameWidth=*
```

At some point we should probably get a decent SSL certificate.

**More detail to come for the server config**


## External Configuration

Presently the primary public address of the server is `overture.au.dk`; we may later wish to have `build.overturetool.org`, `build.compassresearch.org`, `build.symphonytool.org`, `build.destecs.org`, and `build.crescendotool.org` point to this server, possibly with specialised pages.  This would involve a bit of configuration and slight of hand, and its utility is otherwise questionable.


## Config File Listings

### au.eng.jenkins.plist

Place this in `/Library/LaunchDaemons`, owned by root, permissions 600.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>au.eng.jenkins</string>
    <key>EnvironmentVariables</key>
    <dict>
      <key>JENKINS_HOME</key>
      <string>/Volumes/BuildserverData/jenkins</string>
      <key>TMPDIR</key>
      <string>/Volumes/BuildserverData/tmp</string>
    </dict>
    <key>ProgramArguments</key>
    <array>
      <string>/usr/bin/java</string>
      <string>-Djava.io.tmpdir=/Volumes/BuildserverData/tmp</string>
      <string>-jar</string>
      <string>/usr/local/opt/jenkins/libexec/jenkins.war</string>
      <string>--httpListenAddress=127.0.0.1</string>
      <string>--prefix=/jenkins</string>
    </array>
    <key>UserName</key>
    <string>jenkins</string>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Volumes/BuildserverData/tmp/jenkins-stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/Volumes/BuildserverData/tmp/jenkins-stderr.log</string>
  </dict>
</plist>
```

### au.eng.webapp.jenkins.plist

Place this in `/Library/Server/Web/Config/apache2/webapps/` owned by root, permissions 600.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<!-- See man pages for webapp.plist(5) and webappctl(8) for information about this example webapp.plist -->
<plist version="1.0">
  <dict> 
    <key>name</key>
    <string>au.eng.webapp.jenkins</string>
    <key>displayName</key>
    <string>Jenkins CI Server</string>
    <key>proxies</key>
    <dict>
      <key>/jenkins</key>
      <dict>
	<key>keysAndValues</key>
	<string></string>
	<key>path</key>
	<string>/jenkins</string>
	<key>urls</key>
	<array>
	  <string>http://localhost:8080/jenkins</string>
	</array>
      </dict>
    </dict>
    <key>installationIndicatorFilePath</key>
    <string>/usr/local/opt/jenkins/libexec/jenkins.war</string>
    <key>sslPolicy</key>
    <integer>0</integer>
  </dict>
</plist>
```

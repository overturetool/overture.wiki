# Release Process

## Prerequisites

_Before you do anything with relases,_ you will need a login to access oss.sonatype.org; get it by signing up to their [issues tracker][issues.sonatype].

*This needs update; links have moved: some of which is in [their requirements][sona-reqs]*
The reference guide for the whole process is in [the guide in Sonatype's documentation][guide].  Check section 5 in that document to make sure you can run this; check the root `pom.xml` to make sure it complies with section 6 (it should!); and make sure your local `settings.xml` conforms with the stuff in section 7a.1

Some of the skeleton settings are in `overture_settings.xml`, and should be copied into your local `~/.m2/settings.xml` file.

You will also need to have created a public key for use with `gpg`, per [Sonatype's guide][guide].

This guide assumes that the current version is `2.0.3-SNAPSHOT`, the next release is `2.0.4`, and the next development version is `2.0.5-SNAPSHOT`.  All commands are executed from the root of the working tree of the code repository.

## Ensuring that the codebase is ready

Start by creating the new release notes: move any open bugs that won't be fixed in the current version milestone to the next expected version milestone, and create the release notes in `documentation/releasenotes`.

Then do `mvn clean -PWith-IDE -Dtycho.mode=maven` --- this is not so much to actually clean the working directory, but rather to make sure that all of the `pom.xml` files are sound.  If that succeeds, follow it with a `git clean -dfx` to clean out everything; **beware: this will kill all of the Eclipse settings, too**.  As such, it may be wise to simply create a fresh clone of the repository to preserve your working environment.

Then do `mvn -Dmaven.repo.local=repository` to build the core libraries; setting the repo variable will use a new repository, and force a fresh download of everything.  Follow that with `mvn -Dmaven.repo.local=repository -Pall-platforms -f ide/pom.xml` to build the Eclipse plugins.

Do not go any further unless the previous build steps succeeded completely.

## Snapshot Deployment to Sonatype

1. Ensure that your settings.xml is correctly configured with your Sonatype login details (see the `overture_settings.xml` in the root of the overture repository.
2. Then do `mvn deploy`

Once the deploy has finished, that snapshot will be available via the Sonatype Maven repositories.

## Releasing to Maven Central

Before anything else, make sure you've created a `release` branch at the point you wish to base the release on, and that you currently have that branch checked out.

First, the procedure in [Sonatype's Guide][guide] is the primary source.  An actual release of the core libraries comes down to:

~~~
mvn -Dmaven.repo.local=repository release:clean
mvn -Dmaven.repo.local=repository release:prepare -DreleaseVersion=2.0.4 -DdevelopmentVersion=2.0.5-SNAPSHOT
mvn -Dmaven.repo.local=repository release:perform
~~~

1. The first command is a straightforward clean; no harm done.
2. The second preps for a release, which involves changing pom versions, tagging the git repo, and making a few commits.  Because of the way our build is split between the core, maven-managed portion and the tycho-managed `ide/` subtree, we will have to move some branches around afterwards.
3. The third actually does the release build of the core jars --- this includes checking out the whole repository fresh from GitHub in the `<repo>/target` directory, then building in there.

After the `release:perform` step has completed successfully, follow the [Guide][guide] to do what's necessary on Sonatype's servers to make the release public to the Maven world.

## Cleaning up after the Maven release process

Now we need to get the `ide/` subtree up to date.  Start by resetting some branches (from the repo root):

```
git branch -f development
git checkout -B release Release/2.0.4
```

This will move the main development branch pointer up to the `2.0.5-SNAPSHOT` commit that `release:prepare` created, and then shift the release branch back *down* to the 2.0.4 version that was deployed out to Sonatype.

Then open `ide/pom.xml` and manually correct the parent pom version to `2.0.4`, and add a `<version>2.0.3-SNAPSHOT</version>` tag (outside the `<parent>` tags), then run:

```
mvn -Dmaven.repo.local=repository -Dtycho.mode=maven tycho-versions:set-version -DnewVersion=2.0.4 -f ide/pom.xml
git add .
git commit -m "Bump ide/ to version 2.0.4"
```

That will toast the `<version>` tag that was just added to the `pom.xml` (which is fine), and update all of the relevant version numbers in the `ide/` subtree.  Also check `ide/product/overture.product` to make sure that the `osgi.instance.area.default` property is valid.  Commit this and note the commit id, as you will need it later to merge back into development.

```
git checkout master
git merge --no-ff release
git tag -f Release/2.0.4
```

The following git commands will then reset the Release tag and push the release branch and tag up to GitHub.

```
git push -f origin master Release/2.0.4
```

Then it's a matter of triggering the _overture-master_ job on the buildserver and uploading the results to various places (**still needs documenting**).

## Preparing the development branch for future development

Finally, we need to prepare the `development` branch for future development

```
git checkout development
git rebase release
git branch -D release
```

Next we need to correct the versions in `ide/` (again, but for development this time).  Open `ide/pom.xml` and manually correct the parent pom version to `2.0.5-SNAPSHOT`, and add a `<version>2.0.4</version>` tag (outside the `<parent>` tags), then run:

```
mvn -Dmaven.repo.local=repository -Dtycho.mode=maven tycho-versions:set-version -DnewVersion=2.0.5-SNAPSHOT -f ide/pom.xml
git add .
git commit -m "Bump ide/ to version 2.0.5-SNAPSHOT"
git tag Dev/2.0.5
```

The `development` branch should now be ready to go.  Push it and the corresponding tag up to GitHub, then delete the release branch.

```
git push origin development Dev/2.0.5
git push origin :release
```

[sona-reqs]: http://central.sonatype.org/pages/requirements.html "Maven Central Repository Requirements"
[guide]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide "Sonatype OSS Maven Repository Usage Guide"
[issues.sonatype]: https://issues.sonatype.org/ "Sonatype JIRA tracker"

## Other things that need to be done

* Regenerate examples for the overturetool.org website
* Create a GitHub Release for the binaries
* Update the Eclipse Update Site for the Overture Eclipse Jars
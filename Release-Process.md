# Release Process

## Ensuring that the codebase is ready

Start with a `mvn clean -PWith-IDE -Dtycho.mode=maven` --- this is not so much to actually clean the working directory, but rather to make sure that all of the `pom.xml` files are sound.  If that succeeds, follow it with a `git clean -dfx` to clean out everything; **beware: this will kill all of the Eclipse settings, too**.

Then do `mvn -Dmaven.repo.local=repository` to build the core libraries; setting the repo variable will use a new repository, and force a fresh download of everything.  Follow that with `mvn -Dmaven.repo.local=repository -Pall-platforms -f ide/pom.xml` to build the Eclipse plugins.

Assuming all that was fine, do a `mvn deploy` to push the final snapshot jars to Sonatype.

## Updating version numbers

This is actually done by the Maven `release:prepare` target.  Pick up from “Releasing to Maven Central” below.

— — — —

_Before you do anything with relases,_ you will need a login to access oss.sonatype.org; get it by signing up to their [issues tracker][issues.sonatype].

The reference guide for the whole process is in [the guide in Sonatype's documentation][guide].  Check section 5 in that document to make sure you can run this; check the root `pom.xml` to make sure it complies with section 6 (it should!); and make sure your local `settings.xml` conforms with the stuff in section 7a.1

Some of the skeleton settings are in `overture_settings.xml`, and should be copied into your local `~/.m2/settings.xml` file.

## Snapshot Deployment to Sonatype

1. Ensure that your settings.xml is correctly configured with your Sonatype login details (see the `overture_settings.xml` in the root of the overture repository.
2. Then do `mvn deploy`

Once the deploy has finished, that snapshot will be available via the sonatype maven repos.

## Releasing to Maven Central

Before anything else, make sure you've created a `release` branch at the point you wish to base the release on.

First, the procedure at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide is the primary source.  An actual release comes down to:

~~~
mvn release:clean
mvn release:prepare -DreleaseVersion=2.0.4 -DdevelopmentVersion=2.0.5-SNAPSHOT
mvn release:perform
~~~

The first is a straightforward clean; no harm done.

The second preps for a release, which involves changing pom versions, tagging the git repo, and making a few commits.  I'm not 100% happy with what it does, as I have to come along behind it and update branches because of the `ide/` subtree.

The third actually does the release build of the core jars --- this includes checking out the whole repository fresh from GitHub in the `<repo>/target` directory, then building in there.

*Stuff on dealing with Sonatype in here*

After all this has happened, some monkeying around with the branches, etc, needs to happen to get the `ide/` subtree up to date.  Start by resetting some branches (from the repo root):

```
git branch -f development
git checkout -B release Release/2.0.4
```

This will move the main development branch pointer up to the 2.0.5-SNAPSHOT commit that `release:prepare` created, and then shift the release branch back *down* to the 2.0.4 version that was deployed out to Sonatype.

Then, go into the `ide/` subtree and manually correct the paren pom version, add a `<version>2.0.3-SNAPSHOT</version>` to `ide/pom.xml`, then run:

```
mvn -Dtycho.mode=maven tycho-versions:set-version -DnewVersion=2.0.4
```

That will toast the `<version>` tag that was just added to the `pom.xml` (which is fine), and update all of the relevant version numbers in the `ide/` subtree.  Also check `ide/product/overture.product` to make sure that the `osgi.instance.area.default` property is valid.  Commit this.

_Actually, relative to the last sentence, just merge in the `master` branch._

The following git commands will then reset the Release tag and push the release branch and tag up to GitHub.

```
git tag -f Release/2.0.4
git push -f origin release Release/2.0.4
```

Then it's a matter of doing

```
mvn -Dtycho.mode=maven clean
mvn -Pall-platforms
```

## (nope!) Deploying the Eclipse P2 Artifacts (nope!)

**As much fun as this was to figure out, this isn't the right solution.  The `overturetool/p2` repository has been deleted.**

The last command will have built the standalone Overture/Eclipse RCP bundles, i.e. the IDE, and left the prompt in the `ide/` directory.  Next up is to deploy the freshly-built P2 repository to the `overturetool/p2` repository.

__This operation is destructive!__

GitHub has a "rule of thumb" limit of 1GB per repository, and the P2 repository that we build is about 128MB.  We'd blow that limit pretty quickly if we didn't restraint it.  So here's the layout we will use in `overture/p2`:

* `master` branch: just a `README.md` file
* `release` branch: the repository for the current release
* `release-<version>` branches: only two of these, of which the `release` branch is a synonym.  The two releases are either:
  * The current release and the previous release (most of the time)
  * The current release and the next release (while prepping a new release)
* `development` branch: the repository for whatever version development is at

As long as we keep the over repository size below 200MB, we should be okay (probably).

The procedure, assuming initally in the `ide/` directory, with three “variables” for the versions numbers, `old`, `cur`, and `new`, with the last being the one just built.

```
cd product/target/repository
git init
git remote add origin git@github.com:overturetool/p2.git
```

That will change into the repository directory, set up a fresh git repository, and add the GitHub `overturetool/p2` repository as a remote.

```
git checkout -b release-new
git add .
git commit -m "Overture P2 artifacts for version <new>"
```

This will get the new P2 repository committed into the local git repository.  Then we can delete the old release and push the new one up.

```
git push origin -f :release-<old>
git push origin release-<new>
```

At this point it's possible to point Eclipse (and whatever else) at `https://github.com/overturetool/p2/raw/release-new/` as an update site to see if it works.

Finally, this last pair of commands will make the `release` branch point to the same commit as `release-new`, and then the new P2 repository is deployed.

```
git branch release release-new
git push origin release -f
```

Point Eclipse (or whatever) to <https://github.com/overturetool/p2/raw/release/> and carry on.

For development deployments, it is sufficient to do

```
cd product/target/repository
git init
git remote add origin git@github.com:overturetool/p2.git
git checkout -b development
git add .
git commit -m "Overture P2 artifacts for version <new>"
git push origin -f development
```


## References

[guide]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide "Sonatype OSS Maven Repository Usage Guide"
[issues.sonatype]: https://issues.sonatype.org/ "Sonatype JIRA tracker"

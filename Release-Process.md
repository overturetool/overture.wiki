# Release Process

_Before you do anything with relases,_ you will need a login to access oss.sonatype.org; get it by signing up to their [issues tracker][issues.sonatype].

The reference guide for the whole process is in [the guide in Sonatype's documentation][guide].  Check section 5 in that document to make sure you can run this; check the root `pom.xml` to make sure it complies with section 6 (it should!); and make sure your local `settings.xml` conforms with the stuff in section 7a.1

Some of the skeleton settings are in `overture_settings.xml`, and should be coppied into your local `~/.m2/settings.xml` file.

## Snapshots deployment to sonatype

1. Ensure that your settings.xml is correctly configured with your Sonatype login details (see the `overture_settings.xml` in the root of the overture repository.
2. Then do `mvn deploy`

## Releasing to Maven Central

First, the procedure at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide is the primary source.  An actual release comes down to:

~~~
mvn release:clean
mvn release:prepare
mvn release:perform
~~~



## References

[guide]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide "Sonatype OSS Maven Repository Usage Guide"
[issues.sonatype]: https://issues.sonatype.org/ "Sonatype JIRA tracker"

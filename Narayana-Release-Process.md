This page provides instruction that must be done in order when doing a release of Narayana.

> **_NOTE:_** Older version of instructions for releasing Narayana can be found at the prior documentation page at [developer.jboss.org](https://developer.jboss.org/docs/DOC-17433).

## Release process

The Narayana release process is semi-automated. It's expected to be run "manually" on the local machine. The particular steps are automatized by shell script [narayana-release-process.sh](https://github.com/jbosstm/narayana/blob/master/narayana-release-process.sh).

For the release would be successful your environment has to satisfy several preconditions. As each Narayana branch has got a slightly different content of the release shell script then the preconditions may vary.

> **_WARN:_** For the success of the entire release process the access to Red Hat's internal systems (VPN connected, permissions for [jboss nexus](https://repository.jboss.org/nexus), ...) is necessary.

# Release Narayana *master* branch

## Preconditions before starting the shell script

* ensure you are using JDK8 (check `$JAVA_HOME` and `java -version`)
* ensure you have permissions to push to Narayana artifacts to [https://repository.jboss.org/nexus](https://repository.jboss.org/nexus)
* the maven setup has to have defined credentials to [jboss nexus](https://repository.jboss.org/nexus) access which are bound to server with id `jboss-releases-repository`. This can be setup in the `~/.m2/settings.xml` containing definition
```
<server>
  <id>jboss-releases-repository</id>
  <username>[username for jboss nexus connection]</username> <! e.g. ochaloup@redhat.com -->
  <password>[password for jboss nexus connection]</password> <!-- same to developers.redhat.com -->
</server>
```
This page provides instruction that must be done in order when doing a release of Narayana.

> **_NOTE:_** Older version of instructions for releasing Narayana can be found at the prior documentation page at [developer.jboss.org](https://developer.jboss.org/docs/DOC-17433).

# Release process

The Narayana release process is semi-automated. It's expected to be run "manually" on the local machine. The particular steps are automatized by shell script [narayana-release-process.sh](https://github.com/jbosstm/narayana/blob/master/narayana-release-process.sh).

For the release would be successful your environment has to satisfy several preconditions. As each Narayana branch has got a slightly different content of the release script the preconditions may vary.

> **_WARN:_** For the success of the entire release process the access to Red Hat's internal systems (VPN connected, permissions for [jboss nexus](https://repository.jboss.org/nexus), ...) is necessary.

## Release Narayana *master* branch

### Prerequisite before launching the release

* ensure the [Narayana CI job](http://narayanaci1.eng.hst.ams2.redhat.com/job/narayana/) runs without any issue 
* create a new [WildFly issue](https://issues.redhat.com) which contains Narayana component upgrade (example [WFLY-14701](https://issues.redhat.com/browse/WFLY-14701), [WFLY-14872](https://issues.redhat.com/browse/WFLY-14872)). Remember the number of the created issue.
  - Select a 'Fix Version/s' and Priority (if appropriate).
  - Link it as "blocks" to any open WFLY issues that are resolved/alleviated by the current Narayana release.
* inform the team at the mailing list `jbossts@jboss.org` in advance that you are going to create a new release

### Prerequisite before starting the shell script

* ensure you are using JDK8 (`java -version`)
* ensure you've set up the `$JAVA_HOME` (needed by idlj generation)
* ensure you have permissions to push to Narayana artifacts to [https://repository.jboss.org/nexus](https://repository.jboss.org/nexus)
* the maven setup has to have defined credentials to [jboss nexus](https://repository.jboss.org/nexus) access which are bound to server with id `jboss-releases-repository`. This can be setup in the `~/.m2/settings.xml` containing definition
```
<server>
  <id>jboss-releases-repository</id>
  <username>[username for jboss nexus connection]</username> <! e.g. ochaloup@redhat.com -->
  <password>[password for jboss nexus connection]</password> <!-- same to developers.redhat.com -->
</server>
```
* find out your `username` and `password` to login to [Red Hat JBoss jira at issues.redhat.com](https://issues.redhat.com),
  you will logged in http://sso.redhat.com
* the repository that you process with the release has to define `upstream` remote
  - when you doing brand new clone of the repository you can do with `git clone https://github.com/jbosstm/narayana.git -o upstream narayana-release`
  - when you use existing repository folder you can do with `git remote add upstream https://github.com/jbosstm/narayana.git; git fetch upstream; git reset --hard upstream/master`
* the script `narayana-release-process.sh` requires there is an existing directory `~/tmp` (use `mkdir -p $HOME/tmp` before running the script)

> **_WARN_:** don't use directory `~/tmp/narayana` as the release process uses that directory for own purposes (use `rm -rf ~/tmp/narayana` before running the script)

* as part of the release process there is publishing a new version of [https://narayana.io](https://narayana.io) web page. The page is built on the local machine. For this you have to get installed `awestruct` (see http://awestruct.org/getting_started/)

> **_NOTE_:** as a starting point you may try to use
>
> `yum groupinstall -y development-tools`
>
> `yum install -y rake ruby-devel libxslt-devel gcc-c++ gem nodejs`
>
> As non root user then install gems. The second list of them could be part of the awestruct dependencies (not sure though)
> 
> `gem install awestruct bundler compass htmlcompressor uglifier cssminify`
> 
> `gem install haml mime-types rest-client rack git guard guard-livereload logging oga parallel asciidoctor`

* be sure to know the password and username for `id.docker.com` as the release process will push the lra docker images to [https://hub.docker.com/u/jbosstm](https://hub.docker.com/u/jbosstm), ie. for https://id.docker.com
  - plus you need a permission to do the push to https://hub.docker.com/u/jbosstm (`docker login docker.io` is executed)
  - be sure to have a running docker daemon (you may use `systemctl start docker`) or have `docker` command being aliased from `podman`
* use Python 2 as the release scripts are written for version `2`. It's possible to [temporarily switch](https://stackoverflow.com/questions/7237415/python-2-instead-of-python-3-as-the-temporary-default-python) to version 2 with `virtualenv -p /usr/bin/python2.7 --distribute /tmp/temp-python; source /tmp/temp-python/bin/activate`

### Launch the release script

Go to the place where Narayana repository resides and run the script 

```
# cd $PWD/narayana-release
./narayana-release-process.sh 5.10.6.Final 5.10.7.Final WFLY-XXXX
```

* `5.10.6.Final` is the release to be done (aka. the most probably the `pom.xml` is currently at version `5.10.6.Final-SNAPSHOT`)
* there will be injected version `5.10.7.Final-SNAPSHOT` as a new version to all `pom.xml` files (as the version which will be used for the local builds from the `master` branch)
* `WFLY-XXXX` is the issue number of Narayana component upgrade for WildFly

### Post release actions

* Manage versions of the issues at https://issues.redhat.com
  - change the fixed version `5.next` to the released version. Then create a new version named `5.next` again. All can be managed at [https://issues.redhat.com/plugins/servlet/project-config/JBTM/versions](https://issues.redhat.com/plugins/servlet/project-config/JBTM/versions)
  - change `Resolved` issues which were part of the release to `Closed` (check the `Fixed Version` is one that you've just released)
  - this can be done by Jira bulk operation over some search (e.g. over filter _[JBTM 5.next Resolved](https://issues.redhat.com/issues/?filter=12347882)_ (go to top right corner to `Tools` and select `Bulk Change`)
  - check for jiras which could be in `5.next` and marked as `Duplicate` or `Won't Fix` or similar _strange_ resolutions. Fix state of such jiras appropriately.

#### Post release actions - from `master` branch

This does not apply for [maintenance branches](../wiki/Creating-a-maintenance-branch).

* Verify that all jobs in the view http://narayanaci1.eng.hst.ams2.redhat.com/view/Release/ passed (if they fail the release can be considered as finished just wisely decide)
* Email jbossts-announce@lists.jboss.org with the text from [https://docs.google.com/a/redhat.com/document/d/1ZdZcj7_o5Sz-UWEYCzhWCBNq7gAFvfOEnfzo0lkjBeQ/edit?usp=sharing](https://docs.google.com/a/redhat.com/document/d/1ZdZcj7_o5Sz-UWEYCzhWCBNq7gAFvfOEnfzo0lkjBeQ/edit?usp=sharing)
* Write a new message to Narayana google groups that Narayana was released. An example is at https://groups.google.com/g/narayana-users/c/3SMA1J-wsNo/m/CljPQW3hAAAJ
* Using Tweetdeck as the [narayana_io](https://twitter.com/narayana_io/) publish a tweet like: _Narayana on Twitter: "Narayana https://t.co/Bhl82qsE3g released - find out more at https://t.co/BTTOC7lrCR #narayanaio"_
* Release notes are deduced from Jira at page https://issues.redhat.com/projects/JBTM?selectedItem=com.atlassian.jira.jira-projects-plugin%3Arelease-page (_click on the desired version_ -> _at top of the page is a clickable link "Release Notes"_)

## Release Narayana *4.17* branch

There is only a small addition to what is said above regarding `4.17`. The non-`upstream` branches could not be released to maven central and they are tagged just on github. This is the process for `4.17`.
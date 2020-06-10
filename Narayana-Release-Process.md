This page provides instruction that must be done in order when doing a release of Narayana.

> **_NOTE:_** Older version of instructions for releasing Narayana can be found at the prior documentation page at [developer.jboss.org](https://developer.jboss.org/docs/DOC-17433).

# Release process

The Narayana release process is semi-automated. It's expected to be run "manually" on the local machine. The particular steps are automatized by shell script [narayana-release-process.sh](https://github.com/jbosstm/narayana/blob/master/narayana-release-process.sh).

For the release would be successful your environment has to satisfy several preconditions. As each Narayana branch has got a slightly different content of the release shell script then the preconditions may vary.

> **_WARN:_** For the success of the entire release process the access to Red Hat's internal systems (VPN connected, permissions for [jboss nexus](https://repository.jboss.org/nexus), ...) is necessary.

## Release Narayana *master* branch

### Preconditions before starting the shell script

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
* find out and make a note somewhere of your `username` and `password` to login to [Red Hat JBoss jira at issues.redhat.com](https://issues.redhat.com)
* the repository that you process with the release has to define `upstream` remote
  - when you doing brand new clone of the repository you can do with `git clone https://github.com/jbosstm/narayana.git -o upstream narayana-release`
  - when you use existing repository folder you can do with `git remote add upstream https://github.com/jbosstm/narayana.git; git fetch upstream; git reset --hard upstream/master`
* the script `narayana-release-process.sh` requires there is an existing directory `~/tmp` (use `mkdir -p $HOME/tmp` before running the script)

> **_WARN_:** don't use directory `~/tmp/narayana` as the release process uses that directory for own purposes (use `rm -rf ~/tmp/narayana` before running the script)

* part of the release process is publishing the web page [https://narayana.io](https://narayana.io). For this process the page build is processed on the local machine. You have to get installed `awestruct` (see http://awestruct.org/getting_started/)

> **_NOTE_:** as a starting point you may try to use
>
> `yum groupinstall -y development-tools; yum install -y rake ruby-devel libxslt-devel gcc-c++` 
> `gem install awestruct bundler compass htmlcompressor uglifier cssminify`
> 
> I experienced some failures and installing of these gems helped me:
>
> `gem install haml mime-types rest-client rack git guard guard-livereload logging oga parallel asciidoctor` (some of them could be just part of the awestruct dependencies)
>
> The following versions worked for me in particular:
>
> `gem install haml:4.0.5; gem install asciidoctor:1.5.2; gem install mime-types:2.1; gem install rest-client:1.7.2; gem install listen:2.7.1; gem install rack:1.5.2; gem install git:1.2.6; gem install guard:2.13.0; gem install guard-livereload:2.1.2; gem install logging:2.0; gem install oga:1.3; gem install parallel:1.1.2`

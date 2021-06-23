The new Narayana [releases](../wiki/Narayana-Release-Process) are issued from the [`master`](https://github.com/jbosstm/narayana/tree/master/) branch.

But Narayana provides some maintenance branches as well (e.g. [`5.9`](https://github.com/jbosstm/narayana/tree/5.9)). This wiki documents steps which are needed to be done for newly created maintenance branch.

## Changes in release scripts

* only `narayana` repository should be released. Remove all other repositories from the release plan (e.g. `quickstart`, `performance`, ...). See the PR at https://github.com/jbosstm/narayana/commit/bac79b25ec013f6d19e476323bdbe3ccf0ca5418
* change the `pre-release-vars.sh` script (https://github.com/jbosstm/narayana/blob/5.10.5.Final/scripts/pre-release-vars.sh#L1) for the `BRANCH` contains the name of the maintenance branch which is created
* remove generating of the web pages for the maintenance branch. The `ant` command should avoid the `web` target. See how the script may be adjusted here https://github.com/jbosstm/narayana/commit/a155fa429ab8db18f555048be65bd73b9dfca6fa
* change the https://github.com/jbosstm/narayana/blob/5.9/scripts/hudson/narayana-rebase.sh#L60[narayana-rebase.sh] script to define the environmental variable `BRANCHPOINT` with value of the branch
* change the https://github.com/jbosstm/narayana/blob/5.11/scripts/branch-names.sh[branch-names.sh] script to refer to WildFly maintenance branches in https://github.com/jbosstm/jboss-as/[jbossts/jboss-as] repository
* change the https://github.com/jbosstm/narayana/blob/5.11/scripts/hudson/narayana.sh[narayana.sh] script (function `build_as` or `clone_as`) which clones the WildFly https://github.com/jbosstm/jboss-as/[maintenance repository] to point to correct branch in context of the Narayana maintenance branch (e.g. `5_9_BRANCH` or `5_11_BRANCH`) and change the `git rebase` to work against appropriate WildFly branch (e.g. `18.x` or `23.x`)
